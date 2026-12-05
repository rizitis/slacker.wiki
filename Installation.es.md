[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Installation) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.fr) · **ES** · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.de)

# Instalación

## El paquete binario

El paquete binario para **Slackware64-current (x86_64)** está en el repositorio de **conraid**, con slacker y slacker-gui:

<https://slackers.it/repository/slackware64-current>

Instálalo desde allí con `installpkg`. Después activa la línea `conraid` en `/etc/slacker/repos` (ya está ahí, comentada), y cada nueva versión de slacker llegará con `slacker update` y `slacker upgrade-all`.

Para **aarch64**, las releases en <https://forge.slackware.nl/rizitis/slacker/releases> a veces incluyen paquetes binarios.

> NOTA: los paquetes aarch64 los construye y firma [@n4t3r](https://forge.slackware.nl/n4t3r), a quien agradecemos mucho.

Para **Slackware estable**, slacker tendrá un SlackBuild en [SlackBuilds.org](https://slackbuilds.org) a partir de Slackware 16.0. **Slackware 15.0 no está soportado.**

## O construye tu propio paquete

Para otra arquitectura, o si prefieres construirlo tú mismo, descarga un tarball de código fuente de la **última release** desde <https://forge.slackware.nl/rizitis/slacker/releases>, con su `.md5`:

| Tarball | Construye |
|---|---|
| `slacker-cli-VERSION-source.tar.gz` | solo slacker |
| `slacker-VERSION-source.tar.gz` | slacker y slacker-gui |
| `slacker-flatpak-VERSION-source.tar.gz` | slacker, slacker-gui y slacker-flatpak |

**Elige uno.** Los tres producen el mismo paquete `slacker`, así que se reemplazan entre sí; no se pueden instalar juntos. Luego, como root:

```sh
md5sum slacker-VERSION-source.tar.gz      # comparar con el archivo .md5
tar xf slacker-VERSION-source.tar.gz
cd slacker-VERSION-source
sh slacker.SlackBuild
installpkg /tmp/slacker-VERSION-*.txz
```

Cada tarball se descomprime en `slacker-VERSION-source/`. El SlackBuild pide confirmación antes de empezar, comprueba que tu Rust es lo bastante reciente, descarga los crates de Rust de la red y construye lo que contiene el tarball en un solo paquete en `/tmp`.

También se ofrece un tarball con los crates incluidos (vendored), para construir sin conexión. **Recomendamos la construcción en línea**: los crates vienen directamente de crates.io, comprobados con el `Cargo.lock` del código.

## Lo que instala el paquete

- el ejecutable `slacker` (`/usr/bin/slacker`),
- la página de manual (`man slacker`),
- los archivos de configuración en texto plano bajo `/etc/slacker/`,
- el autocompletado de shell para bash, zsh y fish,
- **slacker-gui** (`/usr/bin/slacker-gui`), con su entrada de escritorio, sus iconos y la política de polkit que usa para aplicar los cambios como root, cuando está incluido,
- **slacker-flatpak** (`/usr/bin/slacker-flatpak`), cuando está incluido.

**No copias nada.** Tras instalar el paquete, la única configuración es editar dos archivos (elegir un mirror en `mirrors` y definir las prioridades de repositorio en `repos`) y luego ejecutar `slacker status` (revisa la configuración y te dice qué sigue), `slacker update gpg` y `slacker update`. Véase [[Quick Start]].

> En las actualizaciones, Slackware entrega los archivos de configuración modificados como `*.new` para que tus cambios nunca se sobrescriban; `slacker new-config` te ayuda a reconciliarlos.

## Lo que slacker necesita del sistema

slacker delega en las herramientas que Slackware ya incluye:

- `installpkg` / `upgradepkg` / `removepkg` para las operaciones de paquetes,
- `gpg2` (o `gpg` si falta) para la verificación de firmas,
- `bzip2` para el MANIFEST,
- `sha256sum` para las sumas SHA,
- `diff` para `new-config`.

El TLS lo gestiona en el propio proceso **rustls**, y SQLite va compilado dentro, de modo que slacker **no enlaza ni OpenSSL ni SQLite del sistema**.

**slacker-gui** enlaza **GTK4** y **libadwaita (>= 1.5)**, y necesita **polkit** (`pkexec`) con un agente de autenticación en la sesión para las acciones que modifican el sistema. slacker en sí no depende de él.

**slacker-flatpak** enlaza **GTK4** y **libadwaita (>= 1.5)** y necesita **flatpak**, que no forma parte del paquete. Ejecuta flatpak como usuario, nunca como root; para los cambios en la instalación de todo el sistema (system-wide) es el propio flatpak quien pregunta mediante polkit, así que el agente de autenticación solo hace falta para esos cambios.

## Para desarrolladores

La compilación, las pruebas, la versión mínima de Rust y la congelación de dependencias para un paquete de distribución están en [[Contributing]] y [[Building and Releasing]].

## Verificar que funciona

```sh
slacker --version
slacker status        # chequeo de salud de toda la configuración
```

Siguiente: [[Quick Start]].
