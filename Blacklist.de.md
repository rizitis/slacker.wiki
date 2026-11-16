[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.pt) · **DE**

# Sperrliste (blacklist)

Die Sperrliste friert Pakete ein, die du nicht angerührt haben willst, und
verbirgt jene, die dir nicht angeboten werden sollen. Dieselbe Datei enthält auch
**Pins** und **Abhängigkeitsausschlüsse** (siehe unten). Die Regeln leben in
`/etc/slacker/blacklist` (eine pro Zeile, `#` für Kommentare) oder werden für dich
von den Befehlen `frozen`/`unfrozen`, `pin`/`unpin` und `nodep`/`undep` hinzugefügt
und entfernt.

> Die Sperrliste ist **verschieden** vom PATTERN-Abgleich auf der Kommandozeile.
> PATTERNs sind Teilzeichenkette + Serie + exakt; **Sperrlistenregeln sind Globs
> oder nicht verankerte reguläre Ausdrücke** (plus `series/`- und
> `@repo`-Eingrenzung), abgeglichen gegen die vollständige Kennung
> `name-version-arch-build`, wie bei `slackpkg`.

---

## Regelsyntax

```
[@repo] PATTERN
```

- **`PATTERN`** ist eine Slackware-**Serie**, wenn es auf `/` endet (z. B. `kde/`).
  Andernfalls ist es ein **Glob** *oder* ein **nicht verankerter Regex**,
  abgeglichen gegen die vollständige Kennung — slacker entscheidet anhand dessen,
  was du geschrieben hast:
  - **Keine Regex-Syntax → Glob.** `*` passt auf eine beliebige Folge von Zeichen,
    `?` auf ein einzelnes, und jedes andere Zeichen (einschließlich eines wörtlichen
    `.`, wie in `webkit2gtk6.0` oder `python3.11`) wird unverändert genommen. So
    funktionieren `vlc-*`, `webkit2gtk6.0*`, `*-l10n-*` wie erwartet.
  - **Regex-Syntax → Regex.** Ein Muster mit einem der Zeichen
    `[ ] ( ) { } | ^ $ \` oder dem `.*` / `.+`-Idiom („beliebige Zeichen“) wird
    unverändert als Regex genommen. So fängt `xf86-.*-202.*` einen 202x-Build,
    `^vlc-[0-9]` verankert am Paket `vlc`, und ein bloßes `vlc` passt auf
    **jede** Kennung, die `vlc` enthält. Verankere mit `^...$` für einen exakten
    Abgleich.
- Serien gibt es nur im offiziellen Baum. Eine `series/`-Regel trifft ein installiertes Paket nur, wenn es ein offizieller Build ist (ohne Build-Tag oder mit `_slackNN`), den das offizielle Repo in dieser Serie führt; ein gleichnamiger Build aus einem anderen Repo (etwa `which-..._SBo`) gehört nicht zur Serie und wird von ihr nicht eingefroren.
- Das optionale **`@repo`**-Präfix grenzt die Regel auf ein Repository ein — passend
  auf den Repo-**Namen** *oder* den Build-**Tag**: für ein verfügbares Paket dessen
  Kandidaten-Repository; für ein installiertes dessen Quelle. So grenzt `@testing
  xf86-.*` auf das Repo `testing` ein, während `@_SBo foo` auf Pakete mit dem
  Build-Tag `_SBo` eingrenzt.
  Die Quelle eines installierten Pakets ist das Repo, das genau diesen Build anbietet
  (sonst denselben Namen mit demselben Build-Tag), dieselbe Quelle, unter der
  `list-repos` es zählt.

### Eingefroren vs. verborgen

| Der Treffer ist… | Wirkung |
|---|---|
| **installiert** | dieser Kandidat ist **eingefroren** — wird behandelt, als böte sein Repo das Paket nicht an; das Paket selbst wird nie von `clean-system` gelistet |
| **nicht installiert** | **verborgen** vor `install-new`, Upgrades und `check-updates`, wird aber von `search`/`info` weiterhin mit `[blacklisted]` markiert angezeigt |

Die Sperrliste wird von **jedem das System verändernden Befehl** beachtet
(einschließlich `reinstall`).
Auch `remove` beachtet sie und überspringt ein eingefrorenes Paket. Für eine `series/`- oder `@repo`-Regel braucht slacker die zwischengespeicherten Paketlisten der Repos; `remove` gibt einen Hinweis für ein Repo aus, das noch keine hat (`slacker update` ausführen).

Ein eingefrorenes Paket wird auch nie als Abhängigkeit hereingezogen. Ein
Einfrieren gilt aber für jedes Paket, das es benötigt; um eine Abhängigkeit nur für
**ein** Paket draußen zu lassen, verwende stattdessen einen Abhängigkeitsausschluss
(unten). In beiden Fällen gibt der Plan eine `note:`-Zeile für die ausgelassene
Abhängigkeit aus.

#### Einfrieren ist ein Fallback, kein Pin

Ein Einfrieren pinnt nicht einfach die installierte Version fest. Ein
eingefrorener Kandidat wird behandelt, als böte sein Repository das Paket
überhaupt nicht an, und die Auflösung läuft dann normal nach Priorität über die
verbleibenden (nicht eingefrorenen) Kandidaten weiter. Ein installiertes Paket
wird nur dann unverändert **gehalten**, wenn *jeder* Kandidat, den es sonst in
Betracht zöge, eingefroren ist.

- Ein `frozen xf86-.*` ohne `@repo` friert diesen Namen in **jedem** Repo ein → es
  wird überall gehalten.
- Ein eingegrenztes `@testing xf86-.*` friert nur den *testing*-Kandidaten ein →
  die Auflösung fällt nach Priorität auf das nächste Repo durch (z. B.
  `slackware`), und dessen Aktualisierungen fließen weiter.

Der Fallback fällt nie unter die Priorität der Quelle, aus der das Paket derzeit
installiert ist, sodass ein Einfrieren nie zu einer Herabstufung wird; wäre der
einzige nicht eingefrorene Kandidat niedriger eingestuft, wird das Paket
stattdessen gehalten. Ein `pin` grenzt zuerst die Kandidatenmenge ein, und das
Einfrieren wird darin angewandt, sodass ein Paket, das zugleich gepinnt und
eingefroren ist, gehalten wird.

---

## Der Befehl `frozen`

`frozen` validiert Regeln und hängt sie für dich an die Sperrliste an.

```sh
slacker frozen "@alienbob vlc-[0-9]"     # nur alienbobs vlc einfrieren (Regex)
slacker frozen "vlc-*"                     # ein Glob: alles, was mit "vlc-" beginnt
slacker frozen "webkit2gtk6.0*"           # ein Glob; der Punkt ist wörtlich
slacker frozen kde/                       # die ganze kde-Serie einfrieren
slacker frozen "xf86-.*-202.*"            # eine Regex-Regel
slacker frozen "@conraid ^ffmpeg-"        # nahezu exakt, eingegrenzt auf conraid
```

- Jedes Argument ist **eine Regel**; setze jede Regel mit Leerzeichen in
  Anführungszeichen (etwa eine `@repo`-Regel).
- slacker meldet einen wahrscheinlichen Fehler — ein `@repo`, das kein aktives
  Repository benennt, oder ein Regex mit Leerzeichen (keine Paketkennung hat
  Leerzeichen, also ist das meist ein vergessenes `@` oder ein Anführungszeichen-
  Patzer) — und fragt, ob es trotzdem deklariert werden soll.
- Es gibt aus, was jede Regel einfrieren wird, und bittet um Bestätigung. `--yes`
  überspringt die Rückfragen. Bereits vorhandene Regeln werden übersprungen.

---

## Der Befehl `unfrozen`

`unfrozen` ist das Gegenstück zu `frozen`: er entfernt Regeln aus der Sperrliste.

```sh
slacker unfrozen                          # die aktuellen Regeln auflisten (zum Lesen kein root nötig)
slacker unfrozen emacs                     # die Regel "emacs" entfernen
slacker unfrozen "@alienbob vlc-[0-9]"     # eine eingegrenzte Regel entfernen (in Anführungszeichen)
slacker unfrozen "xf86-.*-202.*"           # Sonderzeichen werden wörtlich abgeglichen
```

Der Abgleich ist **exakt und wörtlich** — nie ein Muster. Jedes Argument muss einer
bestehenden Regel Zeichen für Zeichen gleichen; die Regex-Metazeichen in einer Regel
(`.*`, `*`, `-`, `[`, `]`, `/`) werden unverändert verglichen, **nicht**
interpretiert. So entfernt `unfrozen "fcitx5*"` nur die Regel `fcitx5*` und rührt
`fcitx5-qt` nie an, und `unfrozen fcitx5` (eine kürzere Zeichenkette) passt auf
nichts, statt `fcitx5*` versehentlich zu entfernen. Das ist Absicht: eine Sperrliste
ist voller Sonderzeichen, und der exakte Abgleich ist der einzige sichere Weg, die
*richtige* Zeile zu entfernen.

- Führe ihn **ohne Argument** aus, um die aktuellen Regeln auszugeben und so den
  exakten zu entfernenden Text zu kopieren.
- Kommentarzeilen, Leerzeilen und jede nicht von dir benannte Regel werden
  unverändert bewahrt; eine nicht gefundene Regel wird gemeldet, und nichts wird
  geschrieben, sofern nicht mindestens eine Regel tatsächlich getroffen hat.
- Setze jede Regel mit Leerzeichen oder Shell-Sonderzeichen in Anführungszeichen
  (eine `@repo`-Regel, ein abschließendes `*`), genau wie bei `frozen`.

> Eine Regel von Hand aus der Datei zu entfernen funktioniert auch — `unfrozen` tut
> es nur sicher, mit der Exakt-Abgleich-Garantie und der Auflistung der aktuellen
> Regeln.

---

## Ein durchgespieltes Beispiel: nur das vlc eines Repositorys einfrieren

Angenommen, du behältst `vlc` von `alienbob` und willst nie, dass es ersetzt oder
entfernt wird:

```sh
slacker frozen "@alienbob vlc-[0-9]"
```

Warum `vlc-[0-9]` und nicht nur `vlc`? Die Regel wird **ohne Verankerung** über die
vollständige Kennung abgeglichen. `vlc` allein würde auch `vlc-plugin-foo` oder
alles treffen, was diese Buchstaben enthält; `vlc-[0-9]` verankert an der
Versionsgrenze, um das Paket `vlc` selbst zu treffen. Für einen strengen Abgleich
könntest du `^vlc-[0-9]` schreiben. (Der Glob `vlc-*` wird ebenfalls akzeptiert — er
kompiliert zu `vlc-.*` und friert die ganze `vlc-`-Familie ein, Plugins
eingeschlossen; verwende den Regex `^vlc-[0-9]`, wenn du *nur* das Paket `vlc`
willst.)

---

## Pins: ein Paket nur aus einem Repository nehmen

Dieselbe `blacklist`-Datei speichert auch **Pins** — das positive Gegenstück zu
einem Einfrieren. Ein Einfrieren sagt *nimm dieses Paket nie* (oder *nicht aus
diesem Repository*); ein Pin sagt *nimm dieses Paket **nur** aus diesem
Repository*, unter Missachtung der Priorität.

Verwalte Pins mit zwei Befehlen:

```
slacker pin alienbob:vlc     # vlc kommt nun nur von alienbob, selbst wenn ein Repo
                             # höherer Priorität einen anderen Build anbietet
slacker unpin vlc            # zurück zur normalen prioritätsbasierten Auflösung
slacker unpin                # (ohne Argument) die aktuellen Pins auflisten
```

Ein Pin wird mit einer `100%`-Markierung in die `blacklist`-Datei geschrieben,
sodass du ihn auch von Hand hinzufügen oder lesen kannst:

```
@alienbob 100% vlc
```

Wie er sich verhält:

- **Jeder** Befehl beachtet ihn — `install`, `upgrade` und `upgrade-all` beziehen
  das Paket nur aus dem gepinnten Repository, ungeachtet der Priorität. Ein Plan,
  der ein gepinntes Paket enthält, listet es unter *„pinned (taken only from their
  repo, ignoring priority)“*, so wie eingefrorene Pakete hervorgehoben werden.
- Pins verwenden einen **exakten Paketnamen**, nie ein Muster (`vlc`, nicht
  `vlc*`). Ein wörtlicher Punkt ist in Ordnung — `python3.11` und `webkit2gtk6.0`
  sind gültige Pin-Namen. Um ein *Muster* einzufrieren, verwende stattdessen
  `frozen` (es akzeptiert Globs und Regex).
- Ein Paket hat **höchstens einen Pin**. Es an ein anderes Repository zu pinnen
  ersetzt den alten.
- Bietet das gepinnte Repository das Paket derzeit nicht an, bleibt es einfach, wie
  es ist (es wird nie von anderswo geholt), bis dieses Repository es bereitstellt.
  `slacker status` meldet einen Pin, dessen Repository **nicht aktiv** ist, und
  `del-repo` warnt dich, wenn Pakete an das von dir entfernte Repository gepinnt
  sind.
- In `clean-system` schützt ein Pin allein ein Paket **nicht**. Doch ein fremdes
  Paket, das gepinnt ist *und* tatsächlich aus dem Repo installiert wurde, an das
  es gepinnt ist, wird in einem eigenen Schritt angeboten — **[R]emove all /
  [K]eep all / [P]rompt each**, standardmäßig Keep (ein Pin ist eine bewusste
  Wahl). Ein gepinnter Name, dessen installierte Kopie aus einer anderen Quelle
  stammt, wird von diesem Schritt ignoriert und folgt der normalen
  clean-system-Logik.
- Ein **Einfrieren gewinnt beim selben Paket stets gegen einen Pin**: ist `vlc`
  zugleich eingefroren und gepinnt, greift das Einfrieren, und der Pin tut nichts,
  bis du `unfrozen` darauf anwendest.

Pin vs. das eingegrenzte Einfrieren aus dem obigen Beispiel: `@alienbob vlc`
*friert* alienbobs vlc *ein* (und lässt andere Repositorys es nach Priorität
aktualisieren); `@alienbob 100% vlc` *pinnt* vlc an alienbob (und lässt kein anderes
Repository es bereitstellen). Sie sind Gegensätze.

---

## Abhängigkeitsausschlüsse: eine Abhängigkeit für ein einzelnes Paket auslassen

Manchmal deklariert ein Paketierer eine Abhängigkeit, die du nicht brauchst: ein
Build-Werkzeug oder den Treiber für eine Datenbank, die du nicht nutzt. Ein
**Abhängigkeitsausschluss** verhindert, dass eine Abhängigkeit für ein Paket
hereingezogen wird, während jedes andere Paket, das sie benötigt, sie weiterhin
bekommt.

```
slacker nodep python-sqlalchemy:python-psycopg2   # sqlalchemy ohne psycopg2
slacker nodep '*:cargo-auditable'                 # für jedes Paket (das * in Anführungszeichen)
slacker nodep blueprint-compiler:xvfb-run python-sqlalchemy:python-mysqlclient
slacker nodep                                      # (ohne Argument) auflisten
slacker undep python-sqlalchemy:python-psycopg2   # einen entfernen
```

Jede Regel ist eine Zeile in der `blacklist`-Datei, mit einem vorangestellten `!`:

```
!python-sqlalchemy:python-psycopg2
!*:cargo-auditable
```

Wie er sich verhält:

- Wenn `python-sqlalchemy` installiert oder aktualisiert wird, bleibt
  `python-psycopg2` draußen (und alles, was nur es hereingezogen hätte, etwa
  `postgresql`). Die übrigen Abhängigkeiten von `python-sqlalchemy` kommen weiterhin,
  ebenso solche, die später hinzukommen.
- Jedes **andere** Paket, das `python-psycopg2` benötigt (etwa ein `pgadmin`), zieht es
  weiterhin herein, und `install python-psycopg2` funktioniert weiterhin. Das ist der
  Unterschied zum Einfrieren der Abhängigkeit: Ein Einfrieren gilt für alle Pakete
  und blockiert auch die Installation per Namen.
- Der Plan sagt, was ausgelassen wurde:
  `note: not pulling in 'python-psycopg2' for 'python-sqlalchemy' (!python-sqlalchemy:python-psycopg2)`.
- `slacker info python-sqlalchemy` zeigt die Abhängigkeiten und markiert die
  ausgeschlossenen: `requires: python-psycopg2 (not pulled in: !python-sqlalchemy:python-psycopg2), python-greenlet`.
- Eine Regel wirkt nur auf das, was das Paket **selbst** benötigt. Nenne das Paket, das
  die Abhängigkeit tatsächlich verlangt (die Spalte `for ...` im Plan zeigt es).
  `ghostty` benötigt `xvfb-run` nicht; `blueprint-compiler` (eine Abhängigkeit von
  `ghostty`) benötigt es, also lautet die Regel `blueprint-compiler:xvfb-run`.
  Schreibst du `ghostty:xvfb-run`, warnt `nodep`, dass die Regel nichts bewirkt, und
  schlägt `blueprint-compiler:xvfb-run` vor (es schaut eine Ebene tiefer; der Plan
  zeigt alle Wege). Die Regel wird trotzdem geschrieben, da ein Repo die Abhängigkeit
  später hinzufügen kann.
- **Nur exakte Namen**, eine Abhängigkeit pro Regel, keine Leerzeichen: `!a:b,c`,
  `!a :b` oder `!py*:b` werden abgelehnt (in der Datei meldet `status` sie, und sie
  werden ignoriert). Für zwei Abhängigkeiten eines Pakets gib zwei Argumente an; jedes
  wird eine eigene Zeile, sodass `undep` genau eine entfernt.
- `nodep` prüft alle Argumente, bevor es etwas schreibt, und meldet alle Probleme
  gemeinsam. Ein Name, den kein Repo anbietet, wird trotzdem geschrieben, mit einem
  Hinweis auf einen möglichen Tippfehler.
- `frozen` ohne Argument listet diese Regeln nicht auf; `nodep` tut es.
- `upgrade-dist` leert die Sperrliste (und behält `blacklist.bak`), wodurch diese
  Regeln zusammen mit Einfrierungen und Pins gelöscht werden.
  Bricht es ab, bevor ein Paket installiert wurde, stellt es die Sperrliste wieder her (siehe [[Distribution Upgrade]]).

---

## Sperrliste vs. Repository-Quarantäne

Sie lösen verschiedene Probleme:

| | Sperrliste (`frozen`) | Quarantäne (`distrust-repo`) |
|---|---|---|
| Umfang | bestimmte **Pakete** (per Regex/Serie) | ein ganzes **Repository** |
| Wirkung | jene Pakete einfrieren / verbergen | das Repository stellt **kein** Paket bereit |
| Wofür | „dieses Paket nie anrühren“ | „dieser Quelle gerade nicht vertrauen“ |

Siehe [[Security]] für das Quarantäne-Modell.
