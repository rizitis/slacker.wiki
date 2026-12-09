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

Para outra arquitetura, ou se preferires construí-lo tu mesmo, descarrega os tarballs de código-fonte de que precisas da **última versão** em <https://forge.slackware.nl/rizitis/slacker/releases>, cada um com o seu `.md5`. Cada tarball constrói um pacote com o mesmo nome:

| Tarball | Pacote | O que é |
|---|---|---|
| `slacker-cli-VERSION-source.tar.gz` | `slacker-cli` | só a ferramenta de linha de comandos (servidores, terminais) |
| `slacker-gui-VERSION-source.tar.gz` | `slacker-gui` | só a interface GTK4; **requer `slacker-cli`** |
| `slacker-VERSION-source.tar.gz` | `slacker` | a ferramenta de linha de comandos e o slacker-gui num só pacote |
| `slacker-flatpak-VERSION-source.tar.gz` | `slacker-flatpak` | o programa para Flatpak; independente, **requer `flatpak`** |

Cada tarball traz a versão do seu próprio programa, por isso `VERSION` não é igual nos quatro (o slacker-gui e o slacker-flatpak têm numeração própria).

**Escolhe `slacker-cli` (com `slacker-gui` se quiseres a janela), ou `slacker`; nunca os dois.** O `slacker` tem os mesmos ficheiros que o `slacker-cli` e o `slacker-gui` juntos, e as pkgtools não verificam conflitos, por isso o `installpkg` não te vai impedir. O `slacker-flatpak` não entra em conflito com nenhum deles: instala-o ao lado de qualquer um, ou sozinho.

Depois, como root, para cada tarball (aqui `slacker-cli`; para outro, troca o nome):

```sh
md5sum slacker-cli-VERSION-source.tar.gz      # compara com o ficheiro .md5
tar xf slacker-cli-VERSION-source.tar.gz
cd slacker-cli-VERSION-source
sh slacker-cli.SlackBuild
installpkg /tmp/slacker-cli-VERSION-*.txz
```

Cada tarball descompacta-se em `NOME-VERSION-source/` e contém `NOME.SlackBuild`. O SlackBuild descarrega as crates do Rust da rede, constrói com `--locked` (as crates que o `Cargo.lock` do código indica), corre os testes e deixa o pacote em `/tmp`. É preciso Rust 1.89 ou mais recente para o slacker, 1.92 ou mais recente para o slacker-gui e o slacker-flatpak; com uma versão mais antiga a construção para com uma mensagem que indica a versão necessária. Com o tarball do `slacker`, `GUI=no sh slacker.SlackBuild` deixa o slacker-gui de fora.

Também é fornecido um tarball com as crates incluídas (vendored), para construir sem rede. **Recomendamos a construção com rede**: as crates vêm diretamente do crates.io, verificadas com o `Cargo.lock` do código.

### Verificar a assinatura (opcional)

A partir da 0.14.6, cada ficheiro da página de lançamento tem também uma assinatura minisign, `FICHEIRO.minisig2`, feita com a chave pós-quântica (SLH-DSA) do mantenedor. Verificá-la exige **minisign 2.0 ou posterior** (no SlackBuilds.org); o minisign 0.12 e anteriores não conseguem verificar estas assinaturas. Mantém o ficheiro `.minisig2` no mesmo diretório que o ficheiro e corre:

```sh
minisign -Vm slacker-cli-VERSION-source.tar.gz -P U0y84xSMkNdks+1lV7wi//V0p19KFUrDO++Fky4uUQP83e3aaRRVtNwP
```

Um ficheiro correto mostra `Signature and comment signature verified` e um trusted comment com a data da assinatura. Se mostrar outra coisa, ou terminar com um erro, não uses o ficheiro.

A chave pública também está publicada em:

- <https://f003.backblazeb2.com/file/sbo-src/minisign2.pub>
- <https://raw.githubusercontent.com/rizitis/my-SLH-DSA/refs/heads/main/README.md>
- <https://forge.slackware.nl/rizitis/Various-patches-scripts/raw/branch/main/minisign2.pub>
- <https://codeberg.org/rizitis/my_minisign2_pub_key/raw/branch/main/minisign2.pub>

### Mudar de um pacote para outro

As tuas definições em `/etc/slacker/` ficam como estão; o `upgradepkg` troca um pacote pelo outro.

De `slacker` para `slacker-cli` e `slacker-gui`:

```sh
upgradepkg slacker%slacker-cli-VERSION-ARCH-BUILD_FRG.txz
installpkg slacker-gui-VERSION-ARCH-BUILD_FRG.txz      # só se quiseres a janela
```

De `slacker-cli` (e `slacker-gui`) de volta para `slacker`:

```sh
removepkg slacker-gui                                  # se estiver instalado
upgradepkg slacker-cli%slacker-VERSION-ARCH-BUILD_FRG.txz
```

## O que os pacotes instalam

- **slacker-cli**: o executável `slacker` (`/usr/bin/slacker`), a página de manual (`man slacker`), os ficheiros de configuração em texto simples em `/etc/slacker/` e o autocompletar da shell para bash, zsh e fish.
- **slacker-gui**: `/usr/bin/slacker-gui`, a sua entrada de ambiente de trabalho, os ícones e a regra polkit que usa para aplicar as alterações como root.
- **slacker**: tudo o que têm o slacker-cli e o slacker-gui acima.
- **slacker-flatpak**: `/usr/bin/slacker-flatpak`, a sua entrada de ambiente de trabalho, os ícones e a sua página de manual (`man slacker-flatpak`).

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
