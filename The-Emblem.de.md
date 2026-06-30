[EN](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.pt) · **DE**

# Das Emblem

*ein Faden, keine Sackgassen*

![slacker-Logo](https://forge.slackware.nl/rizitis/slacker/wiki/raw/slacker-logo.svg)

Das Zeichen von slacker ist ein **kretisches Labyrinth** mit einer **Labrys** —
der minoischen Doppelaxt — in seinem Herzen. Das Bild ist alt, und es wurde mit
Absicht gewählt.

---

## Der Faden der Ariadne

Im Mythos hielt König Minos von Kreta den Minotaurus in einem Labyrinth gefangen,
das der Handwerker Daidalos unter dem Palast von Knossos errichtet hatte — ein
Bauwerk von solcher Verschlungenheit, dass jeder, der es betrat, sich verlor. Als
Theseus kam, um dem Minotaurus entgegenzutreten, war es **Ariadne**, die Tochter
des Minos, die ihm den Ausweg gab: ein Knäuel Faden zum Abwickeln auf dem Hinweg
und zum Zurückverfolgen auf dem Rückweg. (Dieser Faden — ein *clew* im Englischen
— ist der wörtliche Vorfahre des englischen Wortes *clue*, „Hinweis“.)

Das Labyrinth des Mythos ist **einläufig** (unicursal): kein Irrgarten aus sich
verzweigenden Gängen und Sackgassen, sondern ein einziger langer, gewundener Pfad,
der unweigerlich zur Mitte und wieder hinaus führt. Es gibt nur einen Weg
hindurch, und der Faden ist sein Beweis.

Das Wort *labyrinthos* selbst gehört zu Kreta — zur **Labrys**, der
doppelschneidigen Axt des minoischen Knossos, dem „Haus der Doppelaxt“. Darum
steht die Axt im Zentrum des Emblems, dort, wo der Faden ankommt.

---

## Derselbe Pfad — durch die Abhängigkeiten

Ein Abhängigkeitsgraph kann jenem Labyrinth gleichen: leicht, sich darin zu
verirren, voller Verzweigungen, die ins Nichts führen. Die ganze Aufgabe von
slacker ist es, der Faden der Ariadne zu sein — den einen richtigen Pfad
hindurchzufinden und ihn dir klar in die Hand zu geben.

Dieses Prinzip reicht bis ganz nach unten:

- Abhängigkeiten stammen **nur** aus dem deklarierten `.dep` des Pakets selbst.
  slacker rät niemals einen Fork.
- **Die Priorität ist absolut.** Der Resolver schweift nie zu einer Quelle
  niedrigerer Priorität ab und stuft dich nie stillschweigend herab.
- Es gibt **keine Sackgassen.** Ein `-current`-Upgrade, das schiefgeht, lässt sich
  mit `revert-pkg` zurücknehmen; was auch geschieht, es gibt einen Weg zurück
  entlang des Fadens.

---

## Derselbe Faden — in der Entwicklung

Der Faden ist nicht nur der Pfad, den slacker *durch deine Abhängigkeiten* zieht —
er ist auch der Pfad, entlang dessen slacker selbst gebaut wird. Die beiden
Bedeutungen sind ein Bild.

Die Versionslinie von slacker **setzt sich nie zurück**. Die Entwicklung ist ein
einziger, ununterbrochener Faden: `0.x.x`, immer Vorabversion, immer hin zum
nächsten Slackware **-current** gespannt — ohne je neu zu beginnen, ohne je
umzukehren. Eine neue Arbeitslinie setzt denselben `0.x`-Faden fort, statt ihn zu
durchtrennen und einen neuen anzufangen; die Zahl bewegt sich nur vorwärts. Das
Labyrinth ist auch in der Geschichte des Projekts selbst einläufig: ein Pfad,
keine Sackgassen, keine Rückkehr zum Anfang.

So sagt das Emblem dasselbe über das Werkzeug und über die Arbeit, die es schafft.
Folge dem Faden nach innen, und er löst dein System auf; folge ihm in die andere
Richtung, und er ist die Linie jeder Veröffentlichung, ganz bewahrt seit dem
allerersten `0.1`.

Und die Doppelheit liegt nicht nur im Lesen — sie ist in das Emblem selbst
geschnitten. Die **Labrys** im Herzen ist eine *doppelte* Axt: zwei Klingen auf
einem Stiel, die sich am einen Punkt treffen, an dem der Faden ankommt. Zwei
Schneiden eines Werkzeugs, so wie der Faden zwei Pfade einer Linie ist — der Pfad
durch dein System und der Pfad des Projekts, das es baut. Der Mythos wählte das
Symbol, bevor slacker es tat; die zwei Klingen warteten von jeher auf die zwei
Bedeutungen.

---

## Ein Faden, der sich selbst zeichnet

Das Emblem ist kein gespeichertes Bild. Es wird **generiert**: dieselbe Art von
Pfadsuche, die der Resolver ausführt, dient dazu, den einen Korridor des
Labyrinths nachzuzeichnen, und dieser gezeichnete Faden *ist* das Logo. Das
Zeichen zeichnet sich selbst, so wie slacker arbeitet — ein Pfad, gefunden und
gegangen.

> **slacker** — ein Pfad durch das Labyrinth der Abhängigkeiten. Keine
> Sackgassen.
