# NetFolders : analyse, bugs et roadmap (version 0.3.0, décembre 2026)

## 1. Avis général

Le projet est sain et bien pensé pour son public (des non-techniciens) :

- architecture claire : `smb.rs` (exploration, utilisateur normal), `privileged.rs` (helper root via pkexec), `mounts.rs` (lecture fstab / mounts), `ui.rs` ;
- bonnes pratiques de sécurité : mot de passe transmis par stdin, jamais sur la ligne de commande, fichiers d'identifiants en 0600, liste fermée de paquets installables ;
- options fstab bien choisies au départ (`nofail`, `_netdev`, `x-systemd.automount`, `mount-timeout`) : le démarrage n'est pas bloqué ;
- traduction des erreurs Samba en messages compréhensibles, rollback lors des modifications, gestion des cas particuliers (Bazzite `/var/home`, SteamOS en lecture seule).

Points faibles : toute la logique fstab/systemd n'a aucun test, l'écriture de `/etc/fstab` n'est pas atomique, et surtout **la persistance repose sur des hypothèses qui ne tiennent qu'après un redémarrage**. C'est la cause la plus probable du problème constaté.

## 2. Pourquoi les dossiers « persistants » deviennent parfois inaccessibles

### B1 (critique) : l'automontage systemd n'est jamais activé avant le prochain redémarrage
`do_mount` (privileged.rs, l. 250 à 284) monte le partage **directement** avec `mount -t cifs`, écrit la ligne fstab, puis lance seulement `systemctl daemon-reload`. Cette commande génère l'unité `.automount`, mais **ne la démarre pas**. Elle ne démarre qu'au prochain boot, avec `remote-fs.target`.

Conséquence : entre la création et le premier redémarrage, le dossier est un montage CIFS « nu ». Si le NAS redémarre, si le Wi-Fi coupe, après une mise en veille ou après un clic sur « Déconnecter », plus rien ne le remonte. Le dossier local reste vide alors que l'interface affiche « Se connecte à l'ouverture ».

Le même problème touche **`do_modify`** : `do_unmount(old, forget=true)` fait un `systemctl stop` de l'automount, puis le remontage est de nouveau direct. Une modification casse donc l'automontage jusqu'au prochain boot. Le rollback (`mount old_dir`) ne relance pas l'automount non plus.

**Correctif** : en mode persistant, ne pas monter à la main. Écrire la configuration, faire `daemon-reload`, puis `systemctl start <unité>.automount`, et déclencher un premier accès (par exemple `ls` du dossier, ou `systemctl start <unité>.mount`) pour vérifier les identifiants. En cas d'échec, revenir en arrière.

### B2 (élevé) : les montages restent bloqués après une coupure (veille, NAS redémarré, changement de réseau)
Aucune option `x-systemd.idle-timeout` n'est définie : une fois déclenché, le montage CIFS reste en place indéfiniment. Si la session SMB se casse (veille ou reprise, NAS éteint puis rallumé, passage du Wi-Fi au filaire), le noyau tente de se reconnecter mais reste souvent bloqué (« Host is down », gestionnaire de fichiers figé).

**Correctif** : ajouter `x-systemd.idle-timeout=60` (ou 300). Le dossier est alors démonté quand il ne sert plus et remonté proprement au prochain accès. Ajouter aussi un hook de mise en veille, par exemple `/usr/lib/systemd/system-sleep/netfolders`, qui démonte en douceur (`umount -l`) les montages CIFS NetFolders avant la veille.

### B3 (élevé) : adresse du NAS fragile (DHCP, noms NetBIOS ou `.local`)
- Si l'utilisateur saisit une **IP** et que le NAS change d'adresse (DHCP), le montage est cassé définitivement, même après un redémarrage.
- Si l'utilisateur saisit un **nom** : `smbclient` (étape 1) sait résoudre les noms NetBIOS par broadcast, mais `mount.cifs` utilise seulement `getaddrinfo`. Les reconnexions du noyau passent par l'upcall `dns_resolver`, qui ne fait que du DNS. Un nom comme `NAS` ou `nas.local` peut donc fonctionner dans l'assistant, puis échouer au montage ou à la reconnexion.

**Correctif** : à l'étape 1, résoudre le nom comme le fera `mount.cifs`. S'il ne se résout qu'en NetBIOS ou en mDNS, avertir l'utilisateur et proposer l'IP, en recommandant une réservation DHCP sur la box. Plus tard : bouton « Le NAS a changé d'adresse » qui le retrouve (balayage NetBIOS ou mDNS) et met à jour la configuration.

### B4 (moyen) : un montage raté peut supprimer le mot de passe d'un dossier persistant existant
Dans `do_mount`, si une ligne fstab existe déjà pour ce dossier (« elle n'a pas été modifiée »), le fichier `cred_file_for(dir)` est quand même **réécrit**. En cas d'échec du montage, il est **supprimé** (l. 256-258). Or ce fichier est justement celui de la ligne fstab existante.

Scénario : un dossier persistant est déconnecté, puis l'utilisateur relance l'assistant avec le même nom de dossier et se trompe de mot de passe. Le fichier d'identifiants de l'entrée existante disparaît, et le montage échouera à chaque démarrage (erreur 13).

**Correctif** : refuser (ou proposer « Modifier ») dès qu'une entrée existe pour ce dossier, avant de toucher au fichier d'identifiants.

### B5 (moyen) : l'état affiché est parfois faux
`mounts::list()` ne regarde que les montages `cifs`. Il ne distingue pas « automount armé (autofs présent) » de « rien du tout ». La ligne « Se connecte à l'ouverture » s'affiche donc même quand l'automount n'est pas actif (voir B1).

**Correctif** : détecter la ligne `autofs` dans `/proc/self/mounts` (ou `systemctl is-active <unité>.automount`). Afficher « Inactif : cliquer pour réactiver » quand elle manque, avec une action « Reconnecter » qui lance l'automount.

### Autres bugs ou risques
- **B6 (moyen) : écriture non atomique de `/etc/fstab`** (`fs::write`, puis `append`). Une coupure de courant ou un disque plein pendant l'écriture peut tronquer fstab et empêcher le démarrage. Il faut écrire un fichier temporaire, faire `fsync`, puis `rename`, et garder plusieurs sauvegardes horodatées (aujourd'hui `fstab.netfolders.bak` est écrasé à chaque fois).
- **B7 (sécurité) : le helper accepte n'importe quel `mount_dir`.** Avec `auth_admin_keep`, n'importe quel programme de la session peut, pendant environ 5 minutes après une authentification, lancer `pkexec netfolders --helper` sans nouveau mot de passe et monter un partage contrôlé par un attaquant sur `/etc` ou `/usr/bin`, ce qui donne les droits root. Il faut imposer que `mount_dir` soit dans le dossier personnel de `PKEXEC_UID`, appartienne à cet utilisateur, et rendre la vérification de `PKEXEC_UID` obligatoire. Envisager aussi `auth_admin` au lieu de `auth_admin_keep`.
- **B8 (faible) : `Unmount { forget }` sans vérification du propriétaire**, même remarque que B7.
- **B9 (packaging) : liens vers `loganxwolverine/NetFolders`** dans les README, le PKGBUILD et le `.deb`. Ce dépôt n'est pas accessible publiquement (le dépôt réel est `Dossiers-Reseau`). De plus, le PKGBUILD fait `cd NetFolders-$pkgver` alors qu'une archive de `Dossiers-Reseau` s'extrait en `Dossiers-Reseau-x.y.z`. Enfin, il n'existe aucun tag `v0.3.0` (seulement `NetFolders`, `nas_folder`, `nas_folder0.1.1`), donc la CI de release ne se déclenche pas et le PKGBUILD ne trouve pas sa source.
- **B10 (faible) : `apt-get install` sans `apt-get update`** dans l'installation intégrée (`install_packages`) : l'installation peut échouer si le cache est trop ancien.
- **B11 (faible) : aucune version SMB imposée.** Les NAS anciens qui ne gèrent que SMB2.0 négocient en général correctement, mais il n'existe aucun réglage avancé (`vers=`, `seal`, `noserverino`) pour les cas difficiles.

## 3. Roadmap proposée

### v0.3.1 : fiabilité (prioritaire)
1. B1 : démarrer l'unité `.automount` après création ou modification, au lieu d'un montage direct.
2. B2 : `x-systemd.idle-timeout`, plus un hook de mise en veille.
3. B4, B6 : entrée existante protégée, écriture atomique de fstab, sauvegardes horodatées.
4. B7, B8 : restreindre les chemins acceptés par le helper.
5. B9 : corriger les URL, créer le tag `v0.3.1`, réparer le PKGBUILD.
6. Bouton **« Réparer »** sur chaque dossier : `daemon-reload`, restart de l'automount, test de connexion, diagnostic lisible (NAS injoignable, mot de passe refusé, IP changée…).

### v0.4 : une architecture plus robuste
1. **Unités systemd dédiées au lieu de fstab** : fichiers `/etc/systemd/system/home-paul-NAS.mount` et `.automount`, marqués NetFolders. Avantages : aucun risque de casser fstab, suppression propre, `systemctl status` pour le diagnostic, idle-timeout et dépendances réseau explicites. Garder la lecture de fstab pour les montages existants.
2. Rendre testable la logique fstab et unités (fonctions pures, testées sur des fichiers temporaires), et ajouter des tests d'intégration en CI avec un serveur Samba dans un conteneur.
3. Helper séparé et minimal (`/usr/libexec/netfolders-helper`) au lieu de relancer le binaire GTK complet en root.
4. Découverte automatique des NAS sur le réseau (mDNS `_smb._tcp`, WS-Discovery, NetBIOS).

### v0.5 : confort
1. Internationalisation (gettext) : interface française et anglaise au minimum.
2. Notification ou icône quand un dossier devient injoignable, avec reconnexion en un clic.
3. Options avancées repliées : version SMB, chiffrement (`seal`), lecture seule, cache.
4. Identifiants optionnellement dans le trousseau (libsecret) pour les montages non persistants.

## 4. Portabilité vers d'autres distributions

### État actuel
Sont gérés : Fedora (et Atomic), Debian/Ubuntu/Mint, Arch et dérivées, ainsi que SteamOS (expérimental). Tout le reste tombe dans `Unknown`, sans installation automatique.

### Étape 1 : élargir la détection (peu coûteux)
Remplacer l'`enum Distro` codée en dur par une **table de gestionnaires de paquets** (commande, arguments, nom des paquets smbclient / cifs-utils / pkexec) choisie selon `ID` / `ID_LIKE`, avec en secours la détection du binaire présent (`zypper`, `dnf`, `apt-get`, `pacman`, `xbps-install`, `apk`, `emerge`, `eopkg`).

| Famille | Gestionnaire | Paquets | Remarque |
|---|---|---|---|
| openSUSE Leap / Tumbleweed | zypper | `samba-client cifs-utils polkit` | Aucune autre difficulté |
| openSUSE Aeon / MicroOS | transactional-update | idem | Redémarrage requis, comme Bazzite |
| RHEL / Alma / Rocky 10 | dnf | `samba-client cifs-utils` | Déjà détecté comme « fedora » via ID_LIKE ; vérifier libadwaita ≥ 1.5 |
| Void | xbps | `samba cifs-utils polkit` | **Pas de systemd** (runit) |
| Alpine / postmarketOS | apk | `samba-client cifs-utils polkit` | **Pas de systemd** (OpenRC) |
| Gentoo | emerge | `net-fs/samba net-fs/cifs-utils` | systemd ou OpenRC |
| Solus | eopkg | `samba cifs-utils` | |
| **NixOS** | n/a | n/a | `/etc/fstab` est **généré** : toute modification est écrasée. Il faut refuser proprement, ou générer un extrait de `configuration.nix` à copier |

### Étape 2 : prendre en charge les systèmes sans systemd
Les options `x-systemd.*` y sont ignorées : pas d'automontage, donc échec si le réseau n'est pas prêt au démarrage. Il faut détecter systemd (`/run/systemd/system`), sinon :
- OpenRC : `_netdev` avec le service `netmount` activé ;
- ou un « backend autofs » (`/etc/auto.master.d/netfolders.autofs`), qui fonctionne partout.

D'où l'intérêt de la v0.4 : une couche **« backend de persistance »** (systemd-units, fstab, autofs) choisie automatiquement.

### Étape 3 : distribution des paquets
- **openSUSE Build Service (OBS)** : à partir d'un seul `.spec` et du `debian/`, il produit des paquets pour Fedora, openSUSE, Debian, Ubuntu et Arch, avec des dépôts à jour. C'est l'option qui couvre le plus de distributions.
- **COPR** pour Fedora (`dnf copr enable …`), **AUR** pour Arch (publier le PKGBUILD corrigé).
- Ajouter une cible **aarch64** en CI (Raspberry Pi, portables ARM).
- **Flatpak : pas adapté tel quel.** Le montage exige un helper root hors sandbox. C'est faisable seulement en séparant l'interface (Flatpak) d'un helper installé sur l'hôte : complexe, à garder pour plus tard.
- Compatibilité ancienne : libadwaita ≥ 1.5 exclut Debian 12 et Ubuntu 22.04. Il est possible de les couvrir en remplaçant `AlertDialog` (1.5) par `MessageDialog` derrière une option de compilation. Effort moyen, à décider selon le public visé.
