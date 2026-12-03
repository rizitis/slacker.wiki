[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Home) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Home.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Home.fr) · **ES** · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Home.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Home.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Home.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Home.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Home.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Home.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Home.de)

![slacker](https://forge.slackware.nl/rizitis/slacker/wiki/raw/slacker-banner.svg)

[![slackpkg + slackpkg+](https://img.shields.io/badge/slackpkg%20%2B%20slackpkg%2B-in%20one-1f6feb?style=flat-square)](https://forge.slackware.nl/rizitis/slacker)
[![Rust](https://img.shields.io/badge/Rust-1.92%2B-0d1117?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Slackware](https://img.shields.io/badge/Slackware-current-2ea043?style=flat-square)](https://www.slackware.com/)
[![License](https://img.shields.io/badge/license-Apache--2.0-6e7781?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)

# slacker

**`slackpkg` + `slackpkg+` en uno — un gestor de paquetes de Slackware escrito en
Rust.**

slacker ofrece paridad total de acciones con `slackpkg` y resolución de prioridad
multirrepositorio al estilo `slackpkg+`, en un único binario rápido y ligero en
dependencias. El mirror oficial es solo un repositorio más cuya prioridad eliges
*tú*, así que puede situarse en cualquier punto de tu pila — y una prioridad alta y
distinta **bloquea** los paquetes de un repositorio para que nada de menor
prioridad pueda nunca reemplazarlos ni degradarlos en silencio.

> **Estado: beta / en desarrollo.** slacker **aún no se ha publicado**. Hasta
> Slackware 16.0 solo se dirige a la **rama de desarrollo** — 64 bits (x86_64) y,
> desde la 0.9.0, 32 bits (i586/i686) — y se ofrece a quienes quieran probarlo; se
> publicará con 16.0. *No* está pensado para Slackware 15.0 y nunca lo estará.
> Véase [[Status and Roadmap]].

---

## Por qué slacker

- **Una herramienta, muchos repositorios.** El mirror oficial,
  `extra`/`testing`/`patches`, alienbob, conraid, ktown, el tuyo — todos en un
  único modelo ordenado por prioridad.
- **La prioridad por encima de todo.** Un paquete instalado nunca se migra en
  silencio a otro repositorio ni se degrada. Da prioridad alta a un repositorio y
  sus paquetes quedan protegidos — solo un `repo:name` explícito lo anula. Véase
  [[Repositories and Priority]].
- **Verificación honesta.** GPG en cada `update`, firmas por paquete al instalar,
  **fijación de clave en el primer uso** (trust on first use), y un modelo de
  **cuarentena** para repositorios con mal comportamiento. Véase [[Security]].
- **Un verdadero comando de historial.** Una línea temporal (de lo más reciente a
  lo más antiguo) de cada cambio de paquete en la máquina — instalado, actualizado,
  reinstalado, eliminado — incluso los cambios hechos por otras herramientas.
  Véase [[Package History]].
- **Ligero por diseño.** Nunca reimplementa
  `installpkg`/`upgradepkg`/`removepkg`, `gpg` ni `bzip2` — invoca las
  herramientas que Slackware ya incluye.
- **Texto plano, en todas partes.** Todo lo que editas es un archivo de texto
  plano bajo `/etc/slacker/`.

---

## Inicio rápido

Tras instalar el paquete, editas **dos archivos** y ejecutas **unos pocos
comandos**:

```sh
# 1) encuentra el mirror fresco más rápido, luego activa solo uno en /etc/slacker/mirrors
slacker find-mirror
$EDITOR /etc/slacker/mirrors

# 2) define las prioridades de tus repositorios
$EDITOR /etc/slacker/repos

# 3) revisa la configuración — funciona incluso antes de update, e indica qué sigue
slacker status

# 4) importa las claves una vez, luego refresca
slacker update gpg
slacker update
slacker install-new
slacker upgrade-all
```

Guía completa: [[Quick Start]].

---

## Documentación

En español: [Inicio rápido](https://forge.slackware.nl/rizitis/slacker/wiki/Quick-Start.es)
· [Instalación](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.es)
· [Repositorios y prioridad](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.es)
· [Lista negra](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.es)
· [FAQ](https://forge.slackware.nl/rizitis/slacker/wiki/FAQ.es)
· [El emblema](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.es)

Referencia completa (en inglés): [[Commands]] · [[Configuration]] ·
[[Common Workflows]] · [[Distribution Upgrade]] · [[Package History]] ·
[[Dependencies]] · [[Docker]] · [[Security]] · [[Templates]] · [[Comparison]] ·
[[Contributing]] · [[Building and Releasing]] · [[Status and Roadmap]].

---

## Chat

slacker tiene una sala en Matrix y un canal en Discord: preguntas, informes de errores, ideas.

**Matrix**
- Sala: `#slacker:slackware.nl`
- Web: https://element.slackware.nl/#/room/#slacker:slackware.nl
- Cualquier cliente de Matrix: https://matrix.to/#/#slacker:slackware.nl

La sala de Matrix es pública y el historial se puede leer sin unirse.

**Discord**
- Servidor: Slackware Linux Community
- Invitación: https://discord.gg/EbzzdxK9mG

---

slacker es software libre bajo la **Licencia Apache 2.0**, por
**Ioannis Anagnostakis (rizitis)**. Fuentes:
<https://forge.slackware.nl/rizitis/slacker>.
