[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Home) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Home.el) · **FR** · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Home.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Home.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Home.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Home.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Home.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Home.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Home.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Home.de)

![slacker](https://forge.slackware.nl/rizitis/slacker/wiki/raw/slacker-banner.svg)

[![slackpkg + slackpkg+](https://img.shields.io/badge/slackpkg%20%2B%20slackpkg%2B-in%20one-1f6feb?style=flat-square)](https://forge.slackware.nl/rizitis/slacker)
[![Rust](https://img.shields.io/badge/Rust-1.92%2B-0d1117?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Slackware](https://img.shields.io/badge/Slackware-current-2ea043?style=flat-square)](https://www.slackware.com/)
[![License](https://img.shields.io/badge/license-Apache--2.0-6e7781?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)

# slacker

**`slackpkg` + `slackpkg+` réunis — un gestionnaire de paquets Slackware écrit en
Rust.**

slacker offre une parité d'actions complète avec `slackpkg` et une résolution de
priorité multi-dépôts façon `slackpkg+`, dans un binaire unique, rapide et léger
en dépendances. Le miroir officiel n'est qu'un dépôt parmi d'autres, dont *vous*
choisissez la priorité — il peut donc se placer n'importe où dans votre pile, et
une priorité élevée et distincte **verrouille** les paquets d'un dépôt pour que
rien de priorité inférieure ne puisse jamais les remplacer ou les rétrograder en
silence.

> **État : bêta / en cours de développement.** slacker **n'est pas encore
> publié**. Jusqu'à Slackware 16.0, il ne vise que la **branche de développement**
> — 64 bits (x86_64) et, depuis la 0.9.0, 32 bits (i586/i686) — et est proposé aux
> testeurs ; il sera publié avec la 16.0. Il n'est *pas* prévu pour Slackware 15.0
> et ne le sera jamais. Voir [[Status and Roadmap]].

---

## Pourquoi slacker

- **Un seul outil, plusieurs dépôts.** Le miroir officiel,
  `extra`/`testing`/`patches`, alienbob, conraid, ktown, le vôtre — tous dans un
  unique modèle ordonné par priorité.
- **La priorité avant tout.** Un paquet installé n'est jamais migré en silence
  vers un autre dépôt ni rétrogradé. Donnez une priorité élevée à un dépôt et ses
  paquets sont protégés — seul un `repo:name` explicite passe outre. Voir
  [[Repositories and Priority]].
- **Une vérification honnête.** GPG à chaque `update`, signatures par paquet à
  l'installation, **épinglage de clé à la première utilisation** (trust on first
  use), et un modèle de **quarantaine** pour les dépôts au comportement douteux.
  Voir [[Security]].
- **Une vraie commande d'historique.** Une chronologie (du plus récent au plus
  ancien) de chaque changement de paquet sur la machine — installé, mis à jour,
  réinstallé, supprimé — y compris les changements faits par d'autres outils.
  Voir [[Package History]].
- **Léger par conception.** Il ne réimplémente jamais
  `installpkg`/`upgradepkg`/`removepkg`, `gpg` ni `bzip2` — il appelle les outils
  déjà fournis par Slackware.
- **Du texte brut, partout.** Tout ce que vous éditez est un fichier texte sous
  `/etc/slacker/`.

---

## Démarrage rapide

Après l'installation du paquet, vous éditez **deux fichiers** et lancez
**quelques commandes** :

```sh
# 1) trouver le miroir frais le plus rapide, puis en activer un seul dans /etc/slacker/mirrors
slacker find-mirror
$EDITOR /etc/slacker/mirrors

# 2) définir les priorités des dépôts
$EDITOR /etc/slacker/repos

# 3) vérifier la configuration — fonctionne même avant update, et indique la suite
slacker status

# 4) importer les clés une fois, puis rafraîchir
slacker update gpg
slacker update
slacker install-new
slacker upgrade-all
```

Guide complet : [[Quick Start]].

---

## Documentation

En français : [Démarrage rapide](https://forge.slackware.nl/rizitis/slacker/wiki/Quick-Start.fr)
· [Installation](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.fr)
· [Dépôts et priorité](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.fr)
· [Liste noire](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.fr)
· [FAQ](https://forge.slackware.nl/rizitis/slacker/wiki/FAQ.fr)
· [L'emblème](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.fr)

Référence complète (en anglais) : [[Commands]] · [[Configuration]] ·
[[Common Workflows]] · [[Distribution Upgrade]] · [[Package History]] ·
[[Dependencies]] · [[Docker]] · [[Security]] · [[Templates]] · [[Comparison]] ·
[[Contributing]] · [[Building and Releasing]] · [[Status and Roadmap]].

---

## Discussion

slacker a un salon Matrix et un canal Discord : questions, rapports de bogues, idées.

**Matrix**
- Salon : `#slacker:slackware.nl`
- Web : https://element.slackware.nl/#/room/#slacker:slackware.nl
- N'importe quel client Matrix : https://matrix.to/#/#slacker:slackware.nl

Le salon Matrix est public et son historique se lit sans le rejoindre.

**Discord**
- Serveur : Slackware Linux Community
- Invitation : https://discord.gg/EbzzdxK9mG

---

slacker est un logiciel libre sous **licence Apache 2.0**, par
**Ioannis Anagnostakis (rizitis)**. Sources :
<https://forge.slackware.nl/rizitis/slacker>.
