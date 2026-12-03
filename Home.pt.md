[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Home) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Home.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Home.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Home.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Home.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Home.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Home.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Home.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Home.hi) · **PT** · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Home.de)

![slacker](https://forge.slackware.nl/rizitis/slacker/wiki/raw/slacker-banner.svg)

[![slackpkg + slackpkg+](https://img.shields.io/badge/slackpkg%20%2B%20slackpkg%2B-in%20one-1f6feb?style=flat-square)](https://forge.slackware.nl/rizitis/slacker)
[![Rust](https://img.shields.io/badge/Rust-1.92%2B-0d1117?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Slackware](https://img.shields.io/badge/Slackware-current-2ea043?style=flat-square)](https://www.slackware.com/)
[![License](https://img.shields.io/badge/license-Apache--2.0-6e7781?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)

# slacker

**`slackpkg` + `slackpkg+` num só — um gestor de pacotes para Slackware escrito em
Rust.**

O slacker oferece paridade total de ações com o `slackpkg` e resolução de
prioridade multi-repositório ao estilo do `slackpkg+`, num único binário rápido e
leve em dependências. O espelho oficial é apenas um dos repositórios, cuja
prioridade *tu* escolhes — por isso pode ficar em qualquer ponto da tua pilha, e
uma prioridade alta e distinta **tranca** os pacotes de um repositório, de modo que
nada de prioridade inferior possa alguma vez substituí-los ou rebaixá-los em
silêncio.

> **Estado: beta / em desenvolvimento.** O slacker **ainda não foi lançado**. Até
> ao Slackware 16.0 destina-se apenas ao **ramo de desenvolvimento** — 64 bits
> (x86_64) e, desde a 0.9.0, 32 bits (i586/i686) — e é disponibilizado a quem
> quiser testar; será lançado com o 16.0. *Não* se destina ao Slackware 15.0 e
> nunca se destinará. Ver [[Status and Roadmap]].

---

## Porquê o slacker

- **Uma ferramenta, muitos repositórios.** O espelho oficial,
  `extra`/`testing`/`patches`, alienbob, conraid, ktown, o teu — todos num único
  modelo ordenado por prioridade.
- **A prioridade acima de tudo.** Um pacote instalado nunca é migrado em silêncio
  para outro repositório nem rebaixado. Dá prioridade alta a um repositório e os
  seus pacotes ficam protegidos — só um `repo:name` explícito o anula. Ver
  [[Repositories and Priority]].
- **Verificação honesta.** GPG em cada `update`, assinaturas por pacote na
  instalação, **fixação de chave na primeira utilização** (trust on first use), e
  um modelo de **quarentena** para repositórios de comportamento suspeito. Ver
  [[Security]].
- **Um verdadeiro comando de histórico.** Uma linha temporal (do mais recente ao
  mais antigo) de cada alteração de pacotes na máquina — instalado, atualizado,
  reinstalado, removido — incluindo alterações feitas por outras ferramentas. Ver
  [[Package History]].
- **Leve por conceção.** Nunca reimplementa
  `installpkg`/`upgradepkg`/`removepkg`, `gpg` nem `bzip2` — invoca as ferramentas
  que o Slackware já inclui.
- **Texto simples em todo o lado.** Tudo o que editas é um ficheiro de texto
  simples em `/etc/slacker/`.

---

## Início rápido

Depois de instalar o pacote, editas **dois ficheiros** e executas **alguns
comandos**:

```sh
# 1) encontrar o espelho fresco mais rápido, depois ativar apenas um em /etc/slacker/mirrors
slacker find-mirror
$EDITOR /etc/slacker/mirrors

# 2) definir as prioridades dos teus repositórios
$EDITOR /etc/slacker/repos

# 3) verificar a configuração — funciona mesmo antes de update e indica o que se segue
slacker status

# 4) importar as chaves uma vez, depois atualizar
slacker update gpg
slacker update
slacker install-new
slacker upgrade-all
```

Guia completo: [[Quick Start]].

---

## Documentação

Em português: [Início rápido](https://forge.slackware.nl/rizitis/slacker/wiki/Quick-Start.pt)
· [Instalação](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.pt)
· [Repositórios e prioridade](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.pt)
· [Lista negra](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.pt)
· [FAQ](https://forge.slackware.nl/rizitis/slacker/wiki/FAQ.pt)
· [O emblema](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.pt)

Referência completa (em inglês): [[Commands]] · [[Configuration]] ·
[[Common Workflows]] · [[Distribution Upgrade]] · [[Package History]] ·
[[Dependencies]] · [[Docker]] · [[Security]] · [[Templates]] · [[Comparison]] ·
[[Contributing]] · [[Building and Releasing]] · [[Status and Roadmap]].

---

## Chat

O slacker tem uma sala no Matrix e um canal no Discord: perguntas, relatórios de erros, ideias.

**Matrix**
- Sala: `#slacker:slackware.nl`
- Web: https://element.slackware.nl/#/room/#slacker:slackware.nl
- Qualquer cliente Matrix: https://matrix.to/#/#slacker:slackware.nl

A sala do Matrix é pública e o histórico pode ser lido sem entrar.

**Discord**
- Servidor: Slackware Linux Community
- Convite: https://discord.gg/EbzzdxK9mG

---

O slacker é software livre sob a **Licença Apache 2.0**, por
**Ioannis Anagnostakis (rizitis)**. Fontes:
<https://forge.slackware.nl/rizitis/slacker>.
