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

Pour une autre architecture, ou si vous préférez le construire vous-même, téléchargez une archive source de la **dernière release** depuis <https://forge.slackware.nl/rizitis/slacker/releases>, avec son `.md5` :

| Tarball | Construit |
|---|---|
| `slacker-cli-VERSION-source.tar.gz` | slacker seul |
| `slacker-VERSION-source.tar.gz` | slacker et slacker-gui |
| `slacker-flatpak-VERSION-source.tar.gz` | slacker, slacker-gui et slacker-flatpak |

**Choisissez-en une.** Les trois produisent le même paquet `slacker` : elles se remplacent l'une l'autre et ne peuvent pas être installées côte à côte. Puis, en root :

```sh
md5sum slacker-VERSION-source.tar.gz      # comparer avec le fichier .md5
tar xf slacker-VERSION-source.tar.gz
cd slacker-VERSION-source
sh slacker.SlackBuild
installpkg /tmp/slacker-VERSION-*.txz
```

Chaque archive se décompresse dans `slacker-VERSION-source/`. Le SlackBuild demande une confirmation avant de démarrer, vérifie que votre Rust est assez récent, télécharge les crates Rust depuis le réseau, et construit le contenu de l'archive en un seul paquet dans `/tmp`.

Une archive contenant les crates (vendored) est aussi fournie, pour construire hors ligne. **Nous recommandons la construction en ligne** : les crates viennent directement de crates.io, vérifiées par rapport au `Cargo.lock` des sources.

## Ce que le paquet installe

- l'exécutable `slacker` (`/usr/bin/slacker`),
- la page de manuel (`man slacker`),
- les fichiers de configuration en texte brut sous `/etc/slacker/`,
- l'autocomplétion shell pour bash, zsh et fish,
- **slacker-gui** (`/usr/bin/slacker-gui`), avec son entrée de bureau, ses icônes et la règle polkit qu'il utilise pour appliquer les modifications en root, s'il est inclus,
- **slacker-flatpak** (`/usr/bin/slacker-flatpak`), s'il est inclus.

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
