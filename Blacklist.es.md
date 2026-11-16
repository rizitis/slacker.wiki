[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.fr) · **ES** · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.de)

# Lista negra (blacklist)

La lista negra congela los paquetes que no quieres que se toquen, y oculta los que
no quieres que se ofrezcan. El mismo archivo guarda también **pins** y
**exclusiones de dependencias** (ver más abajo). Las reglas viven en
`/etc/slacker/blacklist` (una por línea, `#` para comentarios), o las añaden y
quitan por ti los comandos `frozen`/`unfrozen`, `pin`/`unpin` y `nodep`/`undep`.

> La lista negra es **diferente** de la coincidencia de PATTERN en la línea de
> comandos. Los PATTERN son subcadena + serie + exacto; **las reglas de lista negra
> son globs o expresiones regulares no ancladas** (más el ámbito `series/` y
> `@repo`) aplicadas al identificador completo `name-version-arch-build`, como
> `slackpkg`.

---

## Sintaxis de las reglas

```
[@repo] PATTERN
```

- El **`PATTERN`** es una **serie** de Slackware cuando termina en `/` (p. ej.
  `kde/`). En caso contrario es un **glob** *o* una **regex no anclada** aplicada
  al identificador completo — slacker decide según lo que escribiste:
  - **Sin sintaxis regex → glob.** `*` coincide con cualquier secuencia de
    caracteres, `?` con uno, y cualquier otro carácter (incluido un `.` literal,
    como en `webkit2gtk6.0` o `python3.11`) se toma tal cual. Así `vlc-*`,
    `webkit2gtk6.0*`, `*-l10n-*` funcionan como esperarías.
  - **Sintaxis regex → regex.** Un patrón que contiene un carácter
    `[ ] ( ) { } | ^ $ \` , o el idioma `.*` / `.+` («cualquier carácter»), se toma
    como regex tal cual. Así `xf86-.*-202.*` captura un build 202x, `^vlc-[0-9]` se
    ancla al paquete `vlc`, y un simple `vlc` coincide con **cualquier**
    identificador que contenga `vlc`. Ancla con `^...$` para una coincidencia
    exacta.
- Solo el árbol oficial tiene series. Una regla `series/` afecta a un paquete instalado solo cuando es un build oficial (sin etiqueta de build, o `_slackNN`) que el repo oficial incluye en esa serie; un build con el mismo nombre de otro repo (por ejemplo `which-..._SBo`) no está en la serie y no queda congelado por ella.
- El prefijo opcional **`@repo`** acota la regla a un repositorio — por
  coincidencia con el **nombre** del repo *o* el **tag** de build: para un paquete
  disponible, su repositorio candidato; para uno instalado, su fuente. Así
  `@testing xf86-.*` se acota al repo `testing`, mientras que `@_SBo foo` se acota
  a los paquetes que llevan el tag de build `_SBo`.
  La fuente de un paquete instalado es el repo que ofrece exactamente ese build (si
  no, el mismo nombre con el mismo tag de build), la misma fuente bajo la que lo
  cuenta `list-repos`.

### Congelado vs oculto

| La coincidencia está… | Efecto |
|---|---|
| **instalada** | ese candidato está **congelado** — se trata como si su repo no ofreciera el paquete; el paquete en sí nunca lo lista `clean-system` |
| **no instalada** | **oculta** de `install-new`, las actualizaciones y `check-updates`, pero aún la muestran `search`/`info` marcada como `[blacklisted]` |

La lista negra la respeta **todo comando que modifica el sistema** (incluido
`reinstall`).
`remove` también la respeta y omite un paquete congelado. Para una regla `series/` o `@repo`, slacker necesita las listas de paquetes de los repos en caché; `remove` muestra una nota para un repo que aún no la tiene (ejecuta `slacker update`).

Un paquete congelado tampoco se trae nunca como dependencia. Pero un congelado se
aplica a todo paquete que lo requiera; para dejar fuera una dependencia de **un solo**
paquete, usa en su lugar una exclusión de dependencia (abajo). En ambos casos el plan
imprime una línea `note:` para la dependencia que queda fuera.

#### El congelado es un repliegue, no un pin

Un congelado no se limita a fijar la versión instalada. Un candidato congelado se
trata como si su repositorio no ofreciera el paquete en absoluto, y la resolución
prosigue entonces normalmente por prioridad sobre los candidatos restantes (no
congelados). Un paquete instalado se **mantiene** sin cambios solo cuando *todos*
los candidatos que consideraría están congelados.

- Un `frozen xf86-.*` sin `@repo` congela ese nombre en **cada** repo → se mantiene
  en todas partes.
- Un `@testing xf86-.*` acotado congela solo el candidato de *testing* → la
  resolución recae en el siguiente repo por prioridad (p. ej. `slackware`), y las
  actualizaciones de ese repo siguen fluyendo.

El repliegue nunca baja de la prioridad de la fuente desde la que el paquete está
instalado actualmente, así que un congelado nunca puede convertirse en una
degradación; si el único candidato no congelado quedara por debajo, el paquete se
mantiene en su lugar. Un `pin` restringe primero el conjunto de candidatos, y el
congelado se aplica dentro de él, así que un paquete a la vez fijado y congelado se
mantiene.

---

## El comando `frozen`

`frozen` valida reglas y las añade a la lista negra por ti.

```sh
slacker frozen "@alienbob vlc-[0-9]"     # congelar solo el vlc de alienbob (regex)
slacker frozen "vlc-*"                     # un glob: todo lo que empiece por "vlc-"
slacker frozen "webkit2gtk6.0*"           # un glob; el punto es literal
slacker frozen kde/                       # congelar toda la serie kde
slacker frozen "xf86-.*-202.*"            # una regla regex
slacker frozen "@conraid ^ffmpeg-"        # casi exacto, acotado a conraid
```

- Cada argumento es **una regla**; pon entre comillas cualquier regla que contenga
  espacios (una regla `@repo`, por ejemplo).
- slacker señala un probable error — un `@repo` que no nombra ningún repositorio
  activo, o una regex que contiene un espacio (ningún identificador de paquete
  tiene espacios, así que suele ser un `@` olvidado o un desliz de comillas) — y
  pregunta si declararla de todos modos.
- Imprime lo que congelará cada regla y pide confirmación. `--yes` se salta las
  preguntas. Las reglas ya presentes se omiten.

---

## El comando `unfrozen`

`unfrozen` es la contraparte de `frozen`: quita reglas de la lista negra.

```sh
slacker unfrozen                          # listar las reglas actuales (no hace falta root para leer)
slacker unfrozen emacs                     # quitar la regla "emacs"
slacker unfrozen "@alienbob vlc-[0-9]"     # quitar una regla acotada (entre comillas)
slacker unfrozen "xf86-.*-202.*"           # los caracteres especiales se comparan literalmente
```

La coincidencia es **exacta y literal** — nunca un patrón. Cada argumento debe
igualar una regla existente carácter por carácter; los metacaracteres regex de una
regla (`.*`, `*`, `-`, `[`, `]`, `/`) se comparan tal cual, **no** se interpretan.
Así `unfrozen "fcitx5*"` quita solo la regla `fcitx5*` y nunca toca `fcitx5-qt`, y
`unfrozen fcitx5` (una cadena más corta) no coincide con nada en lugar de quitar
`fcitx5*` por accidente. Es deliberado: una lista negra está llena de caracteres
especiales, y la coincidencia exacta es la única forma segura de quitar la línea
*correcta*.

- Ejecútalo **sin argumento** para imprimir las reglas actuales, y así copiar el
  texto exacto a quitar.
- Las líneas de comentario, las líneas vacías y cualquier regla que no nombraste se
  conservan tal cual; una regla no encontrada se informa, y no se escribe nada
  salvo que al menos una regla haya coincidido.
- Pon entre comillas cualquier regla con espacios o caracteres especiales del shell
  (una regla `@repo`, un `*` final), exactamente igual que para `frozen`.

> Quitar una regla del archivo a mano también funciona — `unfrozen` simplemente lo
> hace de forma segura, con la garantía de coincidencia exacta y el listado de
> reglas actuales.

---

## Un ejemplo trabajado: congelar el vlc de un solo repositorio

Digamos que mantienes `vlc` de `alienbob` y nunca quieres que se reemplace ni se
elimine:

```sh
slacker frozen "@alienbob vlc-[0-9]"
```

¿Por qué `vlc-[0-9]` y no solo `vlc`? La regla se aplica **sin anclar** sobre el
identificador completo. `vlc` por sí solo coincidiría también con `vlc-plugin-foo`
o con cualquier cosa que contenga esas letras; `vlc-[0-9]` se ancla al límite de
versión para coincidir con el paquete `vlc` en sí. Para una coincidencia estricta
podrías escribir `^vlc-[0-9]`. (El glob `vlc-*` también se acepta — se compila a
`vlc-.*` y congela toda la familia `vlc-`, plugins incluidos; usa la regex
`^vlc-[0-9]` cuando quieras *solo* el paquete `vlc`.)

---

## Pins: tomar un paquete solo de un repositorio

El mismo archivo `blacklist` almacena también **pins** — el opuesto positivo de un
congelado. Un congelado dice *nunca tomes este paquete* (o *no de este
repositorio*); un pin dice *toma este paquete **solo** de este repositorio*,
ignorando la prioridad.

Gestiona los pins con dos comandos:

```
slacker pin alienbob:vlc     # vlc ahora viene solo de alienbob, aunque un repo de
                             # mayor prioridad ofrezca otro build
slacker unpin vlc            # de vuelta a la resolución normal por prioridad
slacker unpin                # (sin argumento) listar los pins actuales
```

Un pin se escribe en el archivo `blacklist` con un marcador `100%`, así que también
puedes añadirlo o leerlo a mano:

```
@alienbob 100% vlc
```

Cómo se comporta:

- **Todo** comando lo respeta — `install`, `upgrade` y `upgrade-all` obtienen el
  paquete solo del repositorio fijado, sin importar la prioridad. Un plan que
  incluye un paquete fijado lo lista bajo *«pinned (taken only from their repo,
  ignoring priority)»*, igual que se destacan los paquetes congelados.
- Los pins usan un **nombre de paquete exacto**, nunca un patrón (`vlc`, no
  `vlc*`). Un punto literal está bien — `python3.11` y `webkit2gtk6.0` son nombres
  de pin válidos. Para congelar un *patrón*, usa `frozen` (acepta globs y regex).
- Un paquete tiene **como mucho un pin**. Fijarlo a otro repositorio reemplaza el
  anterior.
- Si el repositorio fijado no ofrece actualmente el paquete, este simplemente
  permanece como está (nunca se trae de ningún otro sitio) hasta que ese
  repositorio lo provea. `slacker status` señala un pin cuyo repositorio **no está
  activo**, y `del-repo` te avisa si hay paquetes fijados al repositorio que
  eliminas.
- En `clean-system`, un pin por sí solo **no** protege un paquete. Pero un paquete
  ajeno que está fijado *y* se instaló realmente desde el repo al que está fijado se
  ofrece en un paso aparte — **[R]emove all / [K]eep all / [P]rompt each**, con Keep
  por defecto (un pin es una elección explícita). Un nombre fijado cuya copia
  instalada provino de otra fuente es ignorado por ese paso y sigue la lógica normal
  de clean-system.
- Un **congelado siempre gana a un pin** sobre el mismo paquete: si `vlc` está a la
  vez congelado y fijado, prevalece el congelado y el pin no hace nada hasta que
  hagas `unfrozen`.

Pin vs el congelado acotado del ejemplo anterior: `@alienbob vlc` *congela* el vlc
de alienbob (y deja que otros repositorios lo actualicen por prioridad);
`@alienbob 100% vlc` *fija* vlc a alienbob (y no deja que ningún otro repositorio
lo provea). Son opuestos.

---

## Exclusiones de dependencias: dejar fuera una dependencia para un solo paquete

A veces un empaquetador declara una dependencia que no necesitas: una herramienta de
build, o el controlador de una base de datos que no usas. Una **exclusión de
dependencia** impide que una dependencia se traiga para un paquete, mientras que
cualquier otro paquete que la requiera la sigue obteniendo.

```
slacker nodep python-sqlalchemy:python-psycopg2   # sqlalchemy sin psycopg2
slacker nodep '*:cargo-auditable'                 # para todo paquete (pon el * entre comillas)
slacker nodep blueprint-compiler:xvfb-run python-sqlalchemy:python-mysqlclient
slacker nodep                                      # (sin argumento) listarlas
slacker undep python-sqlalchemy:python-psycopg2   # quitar una
```

Cada regla es una línea del archivo `blacklist`, con un `!` delante:

```
!python-sqlalchemy:python-psycopg2
!*:cargo-auditable
```

Cómo se comporta:

- Cuando se instala o actualiza `python-sqlalchemy`, `python-psycopg2` (y todo lo que
  solo él habría traído, como `postgresql`) queda fuera. Las demás dependencias de
  `python-sqlalchemy` siguen llegando, igual que las que gane más adelante.
- Cualquier **otro** paquete que requiera `python-psycopg2` (un `pgadmin`, por ejemplo)
  lo sigue trayendo, e `install python-psycopg2` sigue funcionando. Esa es la
  diferencia con congelar la dependencia: un congelado se aplica a todos los paquetes
  y bloquea también instalarla por su nombre.
- El plan dice qué quedó fuera:
  `note: not pulling in 'python-psycopg2' for 'python-sqlalchemy' (!python-sqlalchemy:python-psycopg2)`.
- `slacker info python-sqlalchemy` muestra las dependencias y marca las excluidas:
  `requires: python-psycopg2 (not pulled in: !python-sqlalchemy:python-psycopg2), python-greenlet`.
- Una regla solo actúa sobre lo que el paquete requiere **él mismo**. Nombra el paquete
  que de verdad pide la dependencia (lo muestra la columna `for ...` del plan).
  `ghostty` no requiere `xvfb-run`; lo requiere `blueprint-compiler` (una dependencia
  de `ghostty`), así que la regla es `blueprint-compiler:xvfb-run`. Si escribes
  `ghostty:xvfb-run`, `nodep` avisa de que la regla no hace nada y propone
  `blueprint-compiler:xvfb-run` (mira un nivel más abajo; el plan muestra todos los
  caminos). La regla se escribe de todos modos, porque un repo puede añadir la
  dependencia más adelante.
- **Solo nombres exactos**, una dependencia por regla, sin espacios: `!a:b,c`, `!a :b`
  o `!py*:b` se rechazan (en el archivo, `status` los señala y se ignoran). Para dos
  dependencias de un paquete, da dos argumentos; cada uno se convierte en su propia
  línea, de modo que `undep` quita exactamente una.
- `nodep` comprueba todos los argumentos antes de escribir nada e informa de todos los
  problemas juntos. Un nombre que ningún repo ofrece se escribe igualmente, con una
  sugerencia por si es una errata.
- `frozen` sin argumento no lista estas reglas; `nodep` sí.
- `upgrade-dist` vacía la lista negra (conservando `blacklist.bak`), lo que borra
  estas reglas junto con los congelados y los pins.
  Si se detiene antes de instalar ningún paquete, restaura la lista negra (ver [[Distribution Upgrade]]).

---

## Lista negra vs cuarentena de repositorio

Resuelven problemas distintos:

| | Lista negra (`frozen`) | Cuarentena (`distrust-repo`) |
|---|---|---|
| Alcance | **paquetes** concretos (por regex/serie) | un **repositorio** entero |
| Efecto | congelar / ocultar esos paquetes | el repositorio no provee **ningún** paquete |
| Úsala para | «nunca toques este paquete» | «no confíes en esta fuente ahora mismo» |

Véase [[Security]] para el modelo de cuarentena.
