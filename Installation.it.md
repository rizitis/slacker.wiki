[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Installation) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.es) · **IT** · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.de)

# Installazione

## Il pacchetto binario

Il pacchetto binario per **Slackware64-current (x86_64)** si trova nel repository di **conraid**, con slacker e slacker-gui:

<https://slackers.it/repository/slackware64-current>

Installalo da lì con `installpkg`. Poi attiva la riga `conraid` in `/etc/slacker/repos` (c'è già, commentata), e ogni nuova versione di slacker arriverà con `slacker update` e `slacker upgrade-all`.

Per **aarch64**, le release su <https://forge.slackware.nl/rizitis/slacker/releases> a volte includono pacchetti binari.

> NOTA: i pacchetti aarch64 sono compilati e firmati da [@n4t3r](https://forge.slackware.nl/n4t3r), che ringraziamo molto.

Per **Slackware stable**, slacker avrà uno SlackBuild su [SlackBuilds.org](https://slackbuilds.org) a partire da Slackware 16.0. **Slackware 15.0 non è supportata.**

## Oppure compila il tuo pacchetto

Per un'altra architettura, o se preferisci compilarlo da te, scarica un tarball sorgente dell'**ultima release** da <https://forge.slackware.nl/rizitis/slacker/releases>, con il suo `.md5`:

| Tarball | Compila |
|---|---|
| `slacker-cli-VERSION-source.tar.gz` | solo slacker |
| `slacker-VERSION-source.tar.gz` | slacker e slacker-gui |
| `slacker-flatpak-VERSION-source.tar.gz` | slacker, slacker-gui e slacker-flatpak |

**Scegline uno.** Tutti e tre producono lo stesso pacchetto `slacker`, quindi si sostituiscono a vicenda; non si possono installare insieme. Poi, come root:

```sh
md5sum slacker-VERSION-source.tar.gz      # confronta con il file .md5
tar xf slacker-VERSION-source.tar.gz
cd slacker-VERSION-source
sh slacker.SlackBuild
installpkg /tmp/slacker-VERSION-*.txz
```

Ogni tarball si scompatta in `slacker-VERSION-source/`. Lo SlackBuild chiede conferma prima di partire, controlla che il tuo Rust sia abbastanza recente, scarica i crate di Rust dalla rete e compila ciò che il tarball contiene in un unico pacchetto in `/tmp`.

È disponibile anche un tarball con i crate inclusi (vendored), per compilare offline. **Consigliamo la compilazione online**: i crate arrivano direttamente da crates.io, verificati rispetto al `Cargo.lock` del sorgente.

## Cosa installa il pacchetto

- l'eseguibile `slacker` (`/usr/bin/slacker`),
- la pagina di manuale (`man slacker`),
- i file di configurazione in testo semplice sotto `/etc/slacker/`,
- il completamento automatico della shell per bash, zsh e fish,
- **slacker-gui** (`/usr/bin/slacker-gui`), con la voce del desktop, le icone e la policy polkit che usa per eseguire le modifiche come root, se incluso,
- **slacker-flatpak** (`/usr/bin/slacker-flatpak`), se incluso.

**Non copi nulla.** Dopo aver installato il pacchetto, l'unica configurazione è modificare due file (scegliere un mirror in `mirrors` e impostare le priorità dei repository in `repos`), poi eseguire `slacker status` (controlla la configurazione e ti dice il seguito), `slacker update gpg` e `slacker update`. Vedi [[Quick Start]].

> Negli aggiornamenti, Slackware consegna i file di configurazione modificati come `*.new`, così le tue modifiche non vengono mai sovrascritte; `slacker new-config` ti aiuta a riconciliarli.

## Cosa serve a slacker dal sistema

slacker delega agli strumenti che Slackware già fornisce:

- `installpkg` / `upgradepkg` / `removepkg` per le operazioni sui pacchetti,
- `gpg2` (o `gpg` se manca) per la verifica delle firme,
- `bzip2` per il MANIFEST,
- `sha256sum` per le somme SHA,
- `diff` per `new-config`.

Il TLS è gestito nel processo stesso da **rustls**, e SQLite è compilato all'interno, perciò slacker **non collega né OpenSSL né SQLite di sistema**.

**slacker-gui** collega **GTK4** e **libadwaita (>= 1.5)**, e richiede **polkit** (`pkexec`) con un agente di autenticazione nella sessione per le azioni che modificano il sistema. slacker stesso non dipende da esso.

**slacker-flatpak** collega **GTK4** e **libadwaita (>= 1.5)** e richiede **flatpak**, che non fa parte del pacchetto. Esegue flatpak come utente, mai come root; per le modifiche all'installazione di sistema (system-wide) è flatpak stesso a chiedere tramite polkit, quindi un agente di autenticazione serve solo per quelle.

## Per sviluppatori

Compilazione, test, versione minima di Rust e congelamento delle dipendenze per un pacchetto di distribuzione sono in [[Contributing]] e [[Building and Releasing]].

## Verificare che funzioni

```sh
slacker --version
slacker status        # controllo di salute dell'intera configurazione
```

Avanti: [[Quick Start]].
