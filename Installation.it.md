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

Per un'altra architettura, o se preferisci compilarlo da te, scarica i tarball sorgente che ti servono dall'**ultima release** su <https://forge.slackware.nl/rizitis/slacker/releases>, ciascuno con il suo `.md5`. Ogni tarball produce un pacchetto con lo stesso nome:

| Tarball | Pacchetto | Cos'è |
|---|---|---|
| `slacker-cli-VERSION-source.tar.gz` | `slacker-cli` | solo lo strumento da riga di comando (server, terminali) |
| `slacker-gui-VERSION-source.tar.gz` | `slacker-gui` | solo l'interfaccia GTK4; **richiede `slacker-cli`** |
| `slacker-VERSION-source.tar.gz` | `slacker` | lo strumento da riga di comando e slacker-gui in un unico pacchetto |
| `slacker-flatpak-VERSION-source.tar.gz` | `slacker-flatpak` | il programma per Flatpak; indipendente, **richiede `flatpak`** |

Ogni tarball porta la versione del proprio programma, quindi `VERSION` non è la stessa nei quattro (slacker-gui e slacker-flatpak hanno una numerazione propria).

**Scegli `slacker-cli` (con `slacker-gui` se vuoi la finestra), oppure `slacker`; mai entrambi.** `slacker` contiene gli stessi file di `slacker-cli` e `slacker-gui` insieme, e i pkgtools non controllano i conflitti, quindi `installpkg` non ti fermerà. `slacker-flatpak` non va in conflitto con nessuno: installalo accanto a uno qualsiasi, o da solo.

Poi, da root, per ogni tarball (qui `slacker-cli`; per un altro cambia il nome):

```sh
md5sum slacker-cli-VERSION-source.tar.gz      # confronta con il file .md5
tar xf slacker-cli-VERSION-source.tar.gz
cd slacker-cli-VERSION-source
sh slacker-cli.SlackBuild
installpkg /tmp/slacker-cli-VERSION-*.txz
```

Ogni tarball si scompatta in `NOME-VERSION-source/` e contiene `NOME.SlackBuild`. Lo SlackBuild scarica i crate di Rust dalla rete, compila con `--locked` (i crate indicati dal `Cargo.lock` dei sorgenti), esegue i test e lascia il pacchetto in `/tmp`. Serve Rust 1.89 o più recente per slacker, 1.92 o più recente per slacker-gui e slacker-flatpak; con una versione più vecchia la compilazione si ferma con un messaggio che indica la versione richiesta. Con il tarball di `slacker`, `GUI=no sh slacker.SlackBuild` lascia fuori slacker-gui.

È fornito anche un tarball con i crate inclusi (vendored), per compilare senza rete. **Consigliamo la compilazione con la rete**: i crate arrivano direttamente da crates.io, verificati con il `Cargo.lock` dei sorgenti.

### Verificare la firma (facoltativo)

Dalla 0.14.6 ogni file della pagina di release ha anche una firma minisign, `FILE.minisig2`, fatta con la chiave post-quantistica (SLH-DSA) del manutentore. Per verificarla serve **minisign 2.0 o successivo** (su SlackBuilds.org); minisign 0.12 e precedenti non possono verificare queste firme. Tieni il file `.minisig2` nella stessa directory del file ed esegui:

```sh
minisign -Vm slacker-cli-VERSION-source.tar.gz -P U0y84xSMkNdks+1lV7wi//V0p19KFUrDO++Fky4uUQP83e3aaRRVtNwP
```

Un file corretto stampa `Signature and comment signature verified` e un trusted comment con la data della firma. Se stampa altro, o termina con un errore, non usare il file.

La chiave pubblica è pubblicata anche qui:

- <https://f003.backblazeb2.com/file/sbo-src/minisign2.pub>
- <https://raw.githubusercontent.com/rizitis/my-SLH-DSA/refs/heads/main/README.md>
- <https://forge.slackware.nl/rizitis/Various-patches-scripts/raw/branch/main/minisign2.pub>
- <https://codeberg.org/rizitis/my_minisign2_pub_key/raw/branch/main/minisign2.pub>

### Passare da un pacchetto all'altro

Le tue impostazioni in `/etc/slacker/` restano come sono; `upgradepkg` scambia un pacchetto con l'altro.

Da `slacker` a `slacker-cli` e `slacker-gui`:

```sh
upgradepkg slacker%slacker-cli-VERSION-ARCH-BUILD_FRG.txz
installpkg slacker-gui-VERSION-ARCH-BUILD_FRG.txz      # solo se vuoi la finestra
```

Da `slacker-cli` (e `slacker-gui`) di nuovo a `slacker`:

```sh
removepkg slacker-gui                                  # se è installato
upgradepkg slacker-cli%slacker-VERSION-ARCH-BUILD_FRG.txz
```

## Cosa installano i pacchetti

- **slacker-cli**: l'eseguibile `slacker` (`/usr/bin/slacker`), la pagina man (`man slacker`), i file di configurazione in testo semplice sotto `/etc/slacker/` e il completamento della shell per bash, zsh e fish.
- **slacker-gui**: `/usr/bin/slacker-gui`, la sua voce del desktop, le icone e la regola polkit che usa per applicare le modifiche da root.
- **slacker**: tutto ciò che hanno slacker-cli e slacker-gui sopra.
- **slacker-flatpak**: `/usr/bin/slacker-flatpak`, la sua voce del desktop, le icone e la sua pagina man (`man slacker-flatpak`).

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
