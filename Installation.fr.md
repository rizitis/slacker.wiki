[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Installation) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.el) · **FR** · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.de)

# Installation

## Le paquet binaire

Le paquet binaire pour **Slackware64-current (x86_64)** se trouve dans le dépôt de **conraid**, avec slacker et slacker-gui :

<https://slackers.it/repository/slackware64-current>

Installez-le depuis ce dépôt avec `installpkg`. Activez ensuite la ligne `conraid` dans `/etc/slacker/repos` (elle y est déjà, en commentaire) : chaque nouvelle version de slacker arrivera alors avec `slacker update` et `slacker upgrade-all`.

Pour **aarch64**, les releases sur <https://forge.slackware.nl/rizitis/slacker/releases> contiennent parfois des paquets binaires.

> NOTE : les paquets aarch64 sont construits et signés par [@n4t3r](https://forge.slackware.nl/n4t3r), que nous remercions vivement.

Pour **Slackware stable**, slacker aura un SlackBuild sur [SlackBuilds.org](https://slackbuilds.org) à partir de Slackware 16.0. **Slackware 15.0 n'est pas pris en charge.**

## Ou construisez votre propre paquet

Pour une autre architecture, ou si vous préférez le construire vous-même, téléchargez les archives source dont vous avez besoin depuis la **dernière version** sur <https://forge.slackware.nl/rizitis/slacker/releases>, chacune avec son `.md5`. Chaque archive construit un paquet du même nom :

| Archive | Paquet | Ce que c'est |
|---|---|---|
| `slacker-cli-VERSION-source.tar.gz` | `slacker-cli` | l'outil en ligne de commande seul (serveurs, terminaux) |
| `slacker-gui-VERSION-source.tar.gz` | `slacker-gui` | l'interface GTK4 seule ; **nécessite `slacker-cli`** |
| `slacker-VERSION-source.tar.gz` | `slacker` | l'outil en ligne de commande et slacker-gui dans un seul paquet |
| `slacker-flatpak-VERSION-source.tar.gz` | `slacker-flatpak` | le programme Flatpak ; autonome, **nécessite `flatpak`** |

Chaque archive porte la version de son propre programme, donc `VERSION` n'est pas la même dans les quatre (slacker-gui et slacker-flatpak ont leur propre numérotation).

**Choisissez `slacker-cli` (avec `slacker-gui` si vous voulez la fenêtre), ou `slacker` ; jamais les deux.** `slacker` contient les mêmes fichiers que `slacker-cli` et `slacker-gui` réunis, et les pkgtools ne vérifient pas les conflits, donc `installpkg` ne vous arrêtera pas. `slacker-flatpak` n'entre en conflit avec aucun d'eux : installez-le à côté de n'importe lequel, ou seul.

Ensuite, en root, pour chaque archive (ici `slacker-cli` ; pour une autre, remplacez le nom) :

```sh
md5sum slacker-cli-VERSION-source.tar.gz      # comparez avec le fichier .md5
tar xf slacker-cli-VERSION-source.tar.gz
cd slacker-cli-VERSION-source
sh slacker-cli.SlackBuild
installpkg /tmp/slacker-cli-VERSION-*.txz
```

Chaque archive se décompresse dans `NOM-VERSION-source/` et contient `NOM.SlackBuild`. Le SlackBuild télécharge les crates Rust depuis le réseau, construit avec `--locked` (les crates que nomme le `Cargo.lock` des sources), lance les tests et laisse le paquet dans `/tmp`. Il faut Rust 1.89 ou plus récent pour slacker, 1.92 ou plus récent pour slacker-gui et slacker-flatpak ; avec une version plus ancienne, la construction s'arrête avec un message indiquant la version requise. Avec l'archive `slacker`, `GUI=no sh slacker.SlackBuild` laisse slacker-gui de côté.

Une archive avec les crates intégrées (vendored) est aussi fournie, pour les constructions hors ligne. **Nous recommandons la construction en ligne** : les crates viennent directement de crates.io, vérifiées par rapport au `Cargo.lock` des sources.

### Vérifier la signature (facultatif)

Depuis 0.14.6, chaque fichier de la page de version a aussi une signature minisign, `FICHIER.minisig2`, faite avec la clé post-quantique (SLH-DSA) du mainteneur. La vérifier demande **minisign 2.0 ou plus récent** (sur SlackBuilds.org) ; minisign 0.12 et antérieurs ne peuvent pas vérifier ces signatures. Gardez le fichier `.minisig2` dans le même répertoire que le fichier et lancez :

```sh
minisign -Vm slacker-cli-VERSION-source.tar.gz -P U0y84xSMkNdks+1lV7wi//V0p19KFUrDO++Fky4uUQP83e3aaRRVtNwP
```

Un fichier correct affiche `Signature and comment signature verified` et un trusted comment avec la date de la signature. S'il affiche autre chose, ou se termine par une erreur, n'utilisez pas le fichier.

La clé publique est aussi publiée ici :

- <https://f003.backblazeb2.com/file/sbo-src/minisign2.pub>
- <https://raw.githubusercontent.com/rizitis/my-SLH-DSA/refs/heads/main/README.md>
- <https://forge.slackware.nl/rizitis/Various-patches-scripts/raw/branch/main/minisign2.pub>
- <https://codeberg.org/rizitis/my_minisign2_pub_key/raw/branch/main/minisign2.pub>

### Passer d'un paquet à l'autre

Vos réglages dans `/etc/slacker/` restent tels quels ; `upgradepkg` remplace un paquet par l'autre.

De `slacker` vers `slacker-cli` et `slacker-gui` :

```sh
upgradepkg slacker%slacker-cli-VERSION-ARCH-BUILD_FRG.txz
installpkg slacker-gui-VERSION-ARCH-BUILD_FRG.txz      # seulement si vous voulez la fenêtre
```

De `slacker-cli` (et `slacker-gui`) vers `slacker` :

```sh
removepkg slacker-gui                                  # s'il est installé
upgradepkg slacker-cli%slacker-VERSION-ARCH-BUILD_FRG.txz
```

## Ce que les paquets installent

- **slacker-cli** : l'exécutable `slacker` (`/usr/bin/slacker`), la page de manuel (`man slacker`), les fichiers de configuration en texte brut sous `/etc/slacker/` et l'autocomplétion shell pour bash, zsh et fish.
- **slacker-gui** : `/usr/bin/slacker-gui`, son entrée de bureau, ses icônes et la règle polkit qu'il utilise pour appliquer les modifications en root.
- **slacker** : tout ce que contiennent slacker-cli et slacker-gui ci-dessus.
- **slacker-flatpak** : `/usr/bin/slacker-flatpak`, son entrée de bureau, ses icônes et sa page de manuel (`man slacker-flatpak`).

**Vous ne copiez rien.** Après l'installation du paquet, la seule configuration consiste à éditer deux fichiers (choisir un miroir dans `mirrors` et définir les priorités des dépôts dans `repos`), puis à lancer `slacker status` (il vérifie la configuration et vous indique la suite), `slacker update gpg` et `slacker update`. Voir [[Quick Start]].

> Lors des mises à niveau, Slackware livre les fichiers de configuration modifiés en `*.new` afin que vos modifications ne soient jamais écrasées ; `slacker new-config` vous aide à les réconcilier.

## Ce dont slacker a besoin sur le système

slacker délègue aux outils déjà fournis par Slackware :

- `installpkg` / `upgradepkg` / `removepkg` pour les opérations sur les paquets,
- `gpg2` (ou `gpg` à défaut) pour la vérification des signatures,
- `bzip2` pour le MANIFEST,
- `sha256sum` pour les sommes de contrôle SHA,
- `diff` pour `new-config`.

Le TLS est géré en interne par **rustls**, et SQLite est compilé dans le binaire : slacker ne lie **ni OpenSSL ni SQLite système**.

**slacker-gui** lie **GTK4** et **libadwaita (>= 1.5)**, et a besoin de **polkit** (`pkexec`) avec un agent d'authentification dans la session pour les actions qui modifient le système. slacker lui-même n'en dépend pas.

**slacker-flatpak** lie **GTK4** et **libadwaita (>= 1.5)** et a besoin de **flatpak**, qui ne fait pas partie du paquet. Il lance flatpak en tant qu'utilisateur, jamais en root ; pour les modifications de l'installation système (system-wide), c'est flatpak lui-même qui demande via polkit, donc un agent d'authentification n'est nécessaire que pour celles-ci.

## Pour les développeurs

La compilation, les tests, la version minimale de Rust et le gel des dépendances pour un paquet de distribution sont décrits dans [[Contributing]] et [[Building and Releasing]].

## Vérifier que ça marche

```sh
slacker --version
slacker status        # contrôle de santé de toute la configuration
```

Suite : [[Quick Start]]
