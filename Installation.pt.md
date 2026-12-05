[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Installation) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.hi) · **PT** · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.de)

# Instalação

## O pacote binário

O pacote binário para o **Slackware64-current (x86_64)** está no repositório do **conraid**, com o slacker e o slacker-gui:

<https://slackers.it/repository/slackware64-current>

Instala-o a partir daí com `installpkg`. Depois ativa a linha `conraid` em `/etc/slacker/repos` (já lá está, comentada), e cada nova versão do slacker chega com `slacker update` e `slacker upgrade-all`.

Para **aarch64**, as releases em <https://forge.slackware.nl/rizitis/slacker/releases> incluem por vezes pacotes binários.

> NOTA: os pacotes aarch64 são construídos e assinados por [@n4t3r](https://forge.slackware.nl/n4t3r), a quem agradecemos muito.

Para o **Slackware estável**, o slacker terá um SlackBuild no [SlackBuilds.org](https://slackbuilds.org) a partir do Slackware 16.0. **O Slackware 15.0 não é suportado.**

## Ou constrói o teu próprio pacote

Para outra arquitetura, ou se preferires construí-lo tu mesmo, descarrega um tarball de código-fonte da **última release** em <https://forge.slackware.nl/rizitis/slacker/releases>, com o seu `.md5`:

| Tarball | Constrói |
|---|---|
| `slacker-cli-VERSION-source.tar.gz` | só o slacker |
| `slacker-VERSION-source.tar.gz` | slacker e slacker-gui |
| `slacker-flatpak-VERSION-source.tar.gz` | slacker, slacker-gui e slacker-flatpak |

**Escolhe um.** Os três produzem o mesmo pacote `slacker`, por isso substituem-se uns aos outros; não podem ser instalados lado a lado. Depois, como root:

```sh
md5sum slacker-VERSION-source.tar.gz      # comparar com o ficheiro .md5
tar xf slacker-VERSION-source.tar.gz
cd slacker-VERSION-source
sh slacker.SlackBuild
installpkg /tmp/slacker-VERSION-*.txz
```

Cada tarball descompacta-se em `slacker-VERSION-source/`. O SlackBuild pede confirmação antes de começar, verifica se o teu Rust é suficientemente recente, descarrega as crates do Rust da rede e constrói o que o tarball contém num só pacote em `/tmp`.

Também é disponibilizado um tarball com as crates incluídas (vendored), para construir sem rede. **Recomendamos a construção com rede**: as crates vêm diretamente do crates.io, verificadas contra o `Cargo.lock` do código.

## O que o pacote instala

- o executável `slacker` (`/usr/bin/slacker`),
- a página de manual (`man slacker`),
- os ficheiros de configuração em texto simples sob `/etc/slacker/`,
- o completamento automático da shell para bash, zsh e fish,
- o **slacker-gui** (`/usr/bin/slacker-gui`), com a entrada de ambiente de trabalho, os ícones e a política polkit que usa para fazer as alterações como root, quando incluído,
- o **slacker-flatpak** (`/usr/bin/slacker-flatpak`), quando incluído.

**Não copias nada.** Depois de instalar o pacote, a única configuração é editar dois ficheiros (escolher um espelho em `mirrors` e definir as prioridades de repositório em `repos`) e depois executar `slacker status` (verifica a configuração e diz-te o que se segue), `slacker update gpg` e `slacker update`. Ver [[Quick Start]].

> Nas atualizações, o Slackware entrega os ficheiros de configuração alterados como `*.new` para que as tuas edições nunca sejam sobrescritas; o `slacker new-config` ajuda-te a reconciliá-los.

## O que o slacker precisa do sistema

O slacker delega nas ferramentas que o Slackware já inclui:

- `installpkg` / `upgradepkg` / `removepkg` para as operações de pacotes,
- `gpg2` (ou `gpg`, se faltar) para a verificação de assinaturas,
- `bzip2` para o MANIFEST,
- `sha256sum` para as somas SHA,
- `diff` para o `new-config`.

O TLS é tratado no próprio processo pelo **rustls**, e o SQLite é compilado dentro do binário, pelo que o slacker **não liga nem ao OpenSSL nem ao SQLite do sistema**.

O **slacker-gui** liga ao **GTK4** e à **libadwaita (>= 1.5)**, e precisa do **polkit** (`pkexec`) com um agente de autenticação na sessão para as ações que alteram o sistema. O próprio slacker não depende dele.

O **slacker-flatpak** liga ao **GTK4** e à **libadwaita (>= 1.5)** e precisa do **flatpak**, que não faz parte do pacote. Executa o flatpak como utilizador, nunca como root; para alterações à instalação de todo o sistema (system-wide) é o próprio flatpak que pergunta através do polkit, pelo que um agente de autenticação só é necessário para essas.

## Para programadores

A compilação, os testes, a versão mínima do Rust e o congelamento de dependências para um pacote de distribuição estão em [[Contributing]] e [[Building and Releasing]].

## Verificar que funciona

```sh
slacker --version
slacker status        # verificação de saúde de toda a configuração
```

A seguir: [[Quick Start]].
