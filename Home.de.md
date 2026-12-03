[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Home) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Home.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Home.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Home.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Home.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Home.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Home.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Home.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Home.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Home.pt) · **DE**

![slacker](https://forge.slackware.nl/rizitis/slacker/wiki/raw/slacker-banner.svg)

[![slackpkg + slackpkg+](https://img.shields.io/badge/slackpkg%20%2B%20slackpkg%2B-in%20one-1f6feb?style=flat-square)](https://forge.slackware.nl/rizitis/slacker)
[![Rust](https://img.shields.io/badge/Rust-1.92%2B-0d1117?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Slackware](https://img.shields.io/badge/Slackware-current-2ea043?style=flat-square)](https://www.slackware.com/)
[![License](https://img.shields.io/badge/license-Apache--2.0-6e7781?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)

# slacker

**`slackpkg` + `slackpkg+` in einem — ein in Rust geschriebener Paketmanager für
Slackware.**

slacker bietet volle Aktionsparität mit `slackpkg` sowie eine
Multi-Repository-Prioritätsauflösung im Stil von `slackpkg+`, in einer einzigen,
schnellen und abhängigkeitsarmen Binärdatei. Der offizielle Spiegelserver ist nur
eines von vielen Repositorys, dessen Priorität *du* wählst — er kann also an
beliebiger Stelle deines Stapels stehen, und eine eigene, hohe Priorität
**sperrt** die Pakete eines Repositorys, sodass nichts von niedrigerer Priorität
sie jemals stillschweigend ersetzen oder herabstufen kann.

> **Status: Beta / in Entwicklung.** slacker ist **noch nicht veröffentlicht**. Bis
> Slackware 16.0 richtet es sich nur an den **Entwicklungszweig** — 64-Bit (x86_64)
> und, seit 0.9.0, 32-Bit (i586/i686) — und wird Testern angeboten; veröffentlicht
> wird es mit 16.0. Es ist *nicht* für Slackware 15.0 gedacht und wird es nie sein.
> Siehe [[Status and Roadmap]].

---

## Warum slacker

- **Ein Werkzeug, viele Repositorys.** Der offizielle Spiegel,
  `extra`/`testing`/`patches`, alienbob, conraid, ktown, dein eigenes — alle in
  einem einzigen, nach Priorität geordneten Modell.
- **Priorität über allem.** Ein installiertes Paket wird nie stillschweigend in
  ein anderes Repository migriert oder herabgestuft. Gib einem Repository hohe
  Priorität, und seine Pakete sind geschützt — nur ein ausdrückliches `repo:name`
  setzt sich darüber hinweg. Siehe [[Repositories and Priority]].
- **Ehrliche Prüfung.** GPG bei jedem `update`, Signaturen je Paket bei der
  Installation, **Schlüssel-Pinning bei der ersten Nutzung** (trust on first use)
  und ein **Quarantäne**-Modell für sich auffällig verhaltende Repositorys. Siehe
  [[Security]].
- **Ein echter Verlaufsbefehl.** Eine Zeitleiste (neueste zuerst) jeder
  Paketänderung auf dem Rechner — installiert, aktualisiert, neu installiert,
  entfernt — sogar Änderungen anderer Werkzeuge. Siehe [[Package History]].
- **Schlank von Grund auf.** Es implementiert niemals
  `installpkg`/`upgradepkg`/`removepkg`, `gpg` oder `bzip2` neu — es ruft die
  Werkzeuge auf, die Slackware bereits mitbringt.
- **Überall Klartext.** Alles, was du bearbeitest, ist eine Klartextdatei unter
  `/etc/slacker/`.

---

## Schnellstart

Nach der Installation des Pakets bearbeitest du **zwei Dateien** und führst
**einige Befehle** aus:

```sh
# 1) den schnellsten frischen Spiegel finden, dann genau einen in /etc/slacker/mirrors aktivieren
slacker find-mirror
$EDITOR /etc/slacker/mirrors

# 2) die Prioritäten deiner Repositorys festlegen
$EDITOR /etc/slacker/repos

# 3) die Einrichtung prüfen — funktioniert sogar vor update und zeigt die nächsten Schritte
slacker status

# 4) Schlüssel einmal importieren, dann aktualisieren
slacker update gpg
slacker update
slacker install-new
slacker upgrade-all
```

Vollständige Anleitung: [[Quick Start]].

---

## Dokumentation

Auf Deutsch: [Schnellstart](https://forge.slackware.nl/rizitis/slacker/wiki/Quick-Start.de)
· [Installation](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.de)
· [Repositorys und Priorität](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.de)
· [Sperrliste](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.de)
· [FAQ](https://forge.slackware.nl/rizitis/slacker/wiki/FAQ.de)
· [Das Emblem](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.de)

Vollständige Referenz (auf Englisch): [[Commands]] · [[Configuration]] ·
[[Common Workflows]] · [[Distribution Upgrade]] · [[Package History]] ·
[[Dependencies]] · [[Docker]] · [[Security]] · [[Templates]] · [[Comparison]] ·
[[Contributing]] · [[Building and Releasing]] · [[Status and Roadmap]].

---

## Chat

slacker hat einen Matrix-Raum und einen Discord-Kanal: Fragen, Fehlerberichte, Ideen.

**Matrix**
- Raum: `#slacker:slackware.nl`
- Web: https://element.slackware.nl/#/room/#slacker:slackware.nl
- Jeder Matrix-Client: https://matrix.to/#/#slacker:slackware.nl

Der Matrix-Raum ist öffentlich, der Verlauf ist ohne Beitritt lesbar.

**Discord**
- Server: Slackware Linux Community
- Einladung: https://discord.gg/EbzzdxK9mG

---

slacker ist freie Software unter der **Apache-Lizenz 2.0**, von
**Ioannis Anagnostakis (rizitis)**. Quellen:
<https://forge.slackware.nl/rizitis/slacker>.
