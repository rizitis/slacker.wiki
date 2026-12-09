[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Installation) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.pt) · **DE**

# Installation

## Das Binärpaket

Das Binärpaket für **Slackware64-current (x86_64)** liegt im Repository von **conraid**, mit slacker und slacker-gui:

<https://slackers.it/repository/slackware64-current>

Installiere es von dort mit `installpkg`. Aktiviere danach die Zeile `conraid` in `/etc/slacker/repos` (sie steht schon dort, auskommentiert); jede neue Version von slacker kommt dann mit `slacker update` und `slacker upgrade-all`.

Für **aarch64** enthalten die Releases unter <https://forge.slackware.nl/rizitis/slacker/releases> manchmal Binärpakete.

> HINWEIS: Die aarch64-Pakete werden von [@n4t3r](https://forge.slackware.nl/n4t3r) gebaut und signiert, dem wir herzlich danken.

Für **Slackware stable** wird slacker ab Slackware 16.0 ein SlackBuild auf [SlackBuilds.org](https://slackbuilds.org) haben. **Slackware 15.0 wird nicht unterstützt.**

## Oder baue dein eigenes Paket

Für eine andere Architektur, oder wenn du es lieber selbst baust, lade die Quell-Tarballs, die du brauchst, aus dem **neuesten Release** unter <https://forge.slackware.nl/rizitis/slacker/releases> herunter, jeden mit seiner `.md5`. Jeder Tarball baut ein Paket mit demselben Namen:

| Tarball | Paket | Was es ist |
|---|---|---|
| `slacker-cli-VERSION-source.tar.gz` | `slacker-cli` | nur das Kommandozeilenwerkzeug (Server, Terminals) |
| `slacker-gui-VERSION-source.tar.gz` | `slacker-gui` | nur die GTK4-Oberfläche; **benötigt `slacker-cli`** |
| `slacker-VERSION-source.tar.gz` | `slacker` | das Kommandozeilenwerkzeug und slacker-gui in einem Paket |
| `slacker-flatpak-VERSION-source.tar.gz` | `slacker-flatpak` | das Flatpak-Programm; steht für sich, **benötigt `flatpak`** |

Jeder Tarball trägt die Version seines eigenen Programms, daher ist `VERSION` nicht in allen vier gleich (slacker-gui und slacker-flatpak haben eigene Nummern).

**Wähle `slacker-cli` (dazu `slacker-gui`, wenn du das Fenster willst) oder `slacker`; nie beides.** `slacker` enthält dieselben Dateien wie `slacker-cli` und `slacker-gui` zusammen, und die pkgtools prüfen keine Konflikte, `installpkg` hält dich also nicht auf. `slacker-flatpak` kollidiert mit keinem davon: installiere es neben jedem davon oder allein.

Dann als root, für jeden Tarball (hier `slacker-cli`; für einen anderen den Namen ersetzen):

```sh
md5sum slacker-cli-VERSION-source.tar.gz      # mit der .md5-Datei vergleichen
tar xf slacker-cli-VERSION-source.tar.gz
cd slacker-cli-VERSION-source
sh slacker-cli.SlackBuild
installpkg /tmp/slacker-cli-VERSION-*.txz
```

Jeder Tarball entpackt sich nach `NAME-VERSION-source/` und enthält `NAME.SlackBuild`. Das SlackBuild lädt die Rust-Crates aus dem Netz, baut mit `--locked` (die Crates, die das `Cargo.lock` der Quellen nennt), führt die Tests aus und legt das Paket in `/tmp` ab. Für slacker braucht es Rust 1.89 oder neuer, für slacker-gui und slacker-flatpak 1.92 oder neuer; mit einer älteren Version bricht der Bau mit einer Meldung ab, die die benötigte Version nennt. Mit dem `slacker`-Tarball lässt `GUI=no sh slacker.SlackBuild` slacker-gui weg.

Ein Tarball mit vendorten Crates wird ebenfalls bereitgestellt, für Offline-Builds. **Wir empfehlen den Online-Build**: Die Crates kommen direkt von crates.io, geprüft gegen das `Cargo.lock` in den Quellen.

### Die Signatur prüfen (optional)

Ab 0.14.6 hat jede Datei auf der Release-Seite auch eine minisign-Signatur, `DATEI.minisig2`, erstellt mit dem Post-Quanten-Schlüssel (SLH-DSA) des Maintainers. Zum Prüfen braucht es **minisign 2.0 oder neuer** (auf SlackBuilds.org); minisign 0.12 und älter können diese Signaturen nicht prüfen. Lege die `.minisig2`-Datei in dasselbe Verzeichnis wie die Datei und führe aus:

```sh
minisign -Vm slacker-cli-VERSION-source.tar.gz -P U0y84xSMkNdks+1lV7wi//V0p19KFUrDO++Fky4uUQP83e3aaRRVtNwP
```

Eine korrekte Datei gibt `Signature and comment signature verified` und einen trusted comment mit dem Datum der Signatur aus. Gibt es etwas anderes aus oder endet es mit einem Fehler, verwende die Datei nicht.

Der öffentliche Schlüssel ist außerdem veröffentlicht unter:

- <https://f003.backblazeb2.com/file/sbo-src/minisign2.pub>
- <https://raw.githubusercontent.com/rizitis/my-SLH-DSA/refs/heads/main/README.md>
- <https://forge.slackware.nl/rizitis/Various-patches-scripts/raw/branch/main/minisign2.pub>
- <https://codeberg.org/rizitis/my_minisign2_pub_key/raw/branch/main/minisign2.pub>

### Zwischen den Paketen wechseln

Deine Einstellungen in `/etc/slacker/` bleiben, wie sie sind; `upgradepkg` tauscht das eine Paket gegen das andere.

Von `slacker` zu `slacker-cli` und `slacker-gui`:

```sh
upgradepkg slacker%slacker-cli-VERSION-ARCH-BUILD_FRG.txz
installpkg slacker-gui-VERSION-ARCH-BUILD_FRG.txz      # nur, wenn du das Fenster willst
```

Von `slacker-cli` (und `slacker-gui`) zurück zu `slacker`:

```sh
removepkg slacker-gui                                  # falls installiert
upgradepkg slacker-cli%slacker-VERSION-ARCH-BUILD_FRG.txz
```

## Was die Pakete installieren

- **slacker-cli**: die ausführbare Datei `slacker` (`/usr/bin/slacker`), die Handbuchseite (`man slacker`), die Klartext-Konfigurationsdateien unter `/etc/slacker/` und Shell-Vervollständigungen für bash, zsh und fish.
- **slacker-gui**: `/usr/bin/slacker-gui`, seinen Desktop-Eintrag, Icons und die polkit-Richtlinie, über die es Änderungen als root ausführt.
- **slacker**: alles von slacker-cli und slacker-gui oben.
- **slacker-flatpak**: `/usr/bin/slacker-flatpak`, seinen Desktop-Eintrag, Icons und seine Handbuchseite (`man slacker-flatpak`).

**Du kopierst nichts.** Nach der Installation des Pakets besteht die einzige Einrichtung darin, zwei Dateien zu bearbeiten (einen Spiegel in `mirrors` wählen und die Repository-Prioritäten in `repos` setzen) und dann `slacker status` (prüft die Einrichtung und sagt dir, was als Nächstes kommt), `slacker update gpg` und `slacker update` auszuführen. Siehe [[Quick Start]].

> Bei Upgrades liefert Slackware geänderte Konfigurationsdateien als `*.new`, damit deine Änderungen nie überschrieben werden; `slacker new-config` hilft dir, sie abzugleichen.

## Was slacker vom System braucht

slacker greift auf die Werkzeuge zurück, die Slackware bereits mitbringt:

- `installpkg` / `upgradepkg` / `removepkg` für die eigentlichen Paketoperationen,
- `gpg2` (sonst `gpg`) für die Signaturprüfung,
- `bzip2` für das MANIFEST,
- `sha256sum` für SHA-Prüfsummen,
- `diff` für `new-config`.

TLS wird prozessintern von **rustls** behandelt, und SQLite wird mit einkompiliert; slacker linkt daher **weder System-OpenSSL noch System-SQLite**.

**slacker-gui** linkt **GTK4** und **libadwaita (>= 1.5)** und benötigt **polkit** (`pkexec`) mit einem Authentifizierungsagenten in der Sitzung für die Aktionen, die das System verändern. slacker selbst hängt nicht davon ab.

**slacker-flatpak** linkt **GTK4** und **libadwaita (>= 1.5)** und benötigt **flatpak**, das nicht Teil des Pakets ist. Es führt flatpak als Benutzer aus, nie als root; bei Änderungen an der systemweiten Installation fragt flatpak selbst über polkit nach, daher ist ein Authentifizierungsagent nur dafür nötig.

## Für Entwickler

Bauen, Testen, die minimale Rust-Version und das Einfrieren der Abhängigkeiten für ein Distributionspaket stehen in [[Contributing]] und [[Building and Releasing]].

## Prüfen, ob es funktioniert

```sh
slacker --version
slacker status        # Gesundheitsprüfung der gesamten Einrichtung
```

Weiter: [[Quick Start]].
