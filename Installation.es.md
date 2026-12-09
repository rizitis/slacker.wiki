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

Para otra arquitectura, o si prefieres construirlo tú mismo, descarga los tarballs de código fuente que necesites de la **última versión** en <https://forge.slackware.nl/rizitis/slacker/releases>, cada uno con su `.md5`. Cada tarball construye un paquete con el mismo nombre:

| Tarball | Paquete | Qué es |
|---|---|---|
| `slacker-cli-VERSION-source.tar.gz` | `slacker-cli` | solo la herramienta de línea de órdenes (servidores, terminales) |
| `slacker-gui-VERSION-source.tar.gz` | `slacker-gui` | solo la interfaz GTK4; **requiere `slacker-cli`** |
| `slacker-VERSION-source.tar.gz` | `slacker` | la herramienta de línea de órdenes y slacker-gui en un solo paquete |
| `slacker-flatpak-VERSION-source.tar.gz` | `slacker-flatpak` | el programa para Flatpak; independiente, **requiere `flatpak`** |

Cada tarball lleva la versión de su propio programa, así que `VERSION` no es la misma en los cuatro (slacker-gui y slacker-flatpak tienen su propia numeración).

**Elige `slacker-cli` (con `slacker-gui` si quieres la ventana), o `slacker`; nunca ambos.** `slacker` contiene los mismos archivos que `slacker-cli` y `slacker-gui` juntos, y las pkgtools no comprueban conflictos, así que `installpkg` no te detendrá. `slacker-flatpak` no entra en conflicto con ninguno: instálalo junto a cualquiera de ellos, o solo.

Después, como root, para cada tarball (aquí `slacker-cli`; para otro, cambia el nombre):

```sh
md5sum slacker-cli-VERSION-source.tar.gz      # compara con el archivo .md5
tar xf slacker-cli-VERSION-source.tar.gz
cd slacker-cli-VERSION-source
sh slacker-cli.SlackBuild
installpkg /tmp/slacker-cli-VERSION-*.txz
```

Cada tarball se descomprime en `NOMBRE-VERSION-source/` y contiene `NOMBRE.SlackBuild`. El SlackBuild descarga los crates de Rust de la red, construye con `--locked` (los crates que indica el `Cargo.lock` del código), ejecuta las pruebas y deja el paquete en `/tmp`. Hace falta Rust 1.89 o más reciente para slacker, 1.92 o más reciente para slacker-gui y slacker-flatpak; con una versión más antigua la construcción se detiene con un mensaje que indica la versión necesaria. Con el tarball de `slacker`, `GUI=no sh slacker.SlackBuild` deja fuera slacker-gui.

También se ofrece un tarball con los crates incluidos (vendored), para construir sin red. **Recomendamos la construcción con red**: los crates vienen directamente de crates.io, verificados con el `Cargo.lock` del código.

### Comprobar la firma (opcional)

Desde 0.14.6, cada archivo de la página de versiones tiene también una firma minisign, `ARCHIVO.minisig2`, hecha con la clave poscuántica (SLH-DSA) del mantenedor. Comprobarla requiere **minisign 2.0 o posterior** (en SlackBuilds.org); minisign 0.12 y anteriores no pueden verificar estas firmas. Deja el archivo `.minisig2` en el mismo directorio que el archivo y ejecuta:

```sh
minisign -Vm slacker-cli-VERSION-source.tar.gz -P U0y84xSMkNdks+1lV7wi//V0p19KFUrDO++Fky4uUQP83e3aaRRVtNwP
```

Un archivo correcto muestra `Signature and comment signature verified` y un trusted comment con la fecha de la firma. Si muestra cualquier otra cosa, o termina con un error, no uses el archivo.

La clave pública también está publicada en:

- <https://f003.backblazeb2.com/file/sbo-src/minisign2.pub>
- <https://raw.githubusercontent.com/rizitis/my-SLH-DSA/refs/heads/main/README.md>
- <https://forge.slackware.nl/rizitis/Various-patches-scripts/raw/branch/main/minisign2.pub>
- <https://codeberg.org/rizitis/my_minisign2_pub_key/raw/branch/main/minisign2.pub>

### Cambiar de un paquete a otro

Tu configuración en `/etc/slacker/` se queda como está; `upgradepkg` cambia un paquete por el otro.

De `slacker` a `slacker-cli` y `slacker-gui`:

```sh
upgradepkg slacker%slacker-cli-VERSION-ARCH-BUILD_FRG.txz
installpkg slacker-gui-VERSION-ARCH-BUILD_FRG.txz      # solo si quieres la ventana
```

De `slacker-cli` (y `slacker-gui`) de vuelta a `slacker`:

```sh
removepkg slacker-gui                                  # si está instalado
upgradepkg slacker-cli%slacker-VERSION-ARCH-BUILD_FRG.txz
```

## Lo que instalan los paquetes

- **slacker-cli**: el ejecutable `slacker` (`/usr/bin/slacker`), la página de manual (`man slacker`), los archivos de configuración en texto plano bajo `/etc/slacker/` y el autocompletado de shell para bash, zsh y fish.
- **slacker-gui**: `/usr/bin/slacker-gui`, su entrada de escritorio, iconos y la regla de polkit que usa para aplicar los cambios como root.
- **slacker**: todo lo de slacker-cli y slacker-gui de arriba.
- **slacker-flatpak**: `/usr/bin/slacker-flatpak`, su entrada de escritorio, iconos y su página de manual (`man slacker-flatpak`).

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
