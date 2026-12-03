[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Home) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Home.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Home.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Home.es) · **IT** · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Home.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Home.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Home.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Home.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Home.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Home.de)

![slacker](https://forge.slackware.nl/rizitis/slacker/wiki/raw/slacker-banner.svg)

[![slackpkg + slackpkg+](https://img.shields.io/badge/slackpkg%20%2B%20slackpkg%2B-in%20one-1f6feb?style=flat-square)](https://forge.slackware.nl/rizitis/slacker)
[![Rust](https://img.shields.io/badge/Rust-1.92%2B-0d1117?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Slackware](https://img.shields.io/badge/Slackware-current-2ea043?style=flat-square)](https://www.slackware.com/)
[![License](https://img.shields.io/badge/license-Apache--2.0-6e7781?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)

# slacker

**`slackpkg` + `slackpkg+` in uno — un gestore di pacchetti per Slackware scritto
in Rust.**

slacker offre piena parità di azioni con `slackpkg` e una risoluzione delle
priorità multi-repository in stile `slackpkg+`, in un unico binario veloce e
leggero in dipendenze. Il mirror ufficiale è solo uno dei repository, la cui
priorità scegli *tu*, quindi può collocarsi ovunque nella tua pila — e una priorità
alta e distinta **blocca** i pacchetti di un repository, così che nulla di priorità
inferiore possa mai sostituirli o retrocederli in silenzio.

> **Stato: beta / in sviluppo.** slacker **non è ancora stato rilasciato**. Fino a
> Slackware 16.0 si rivolge solo al **ramo di sviluppo** — 64 bit (x86_64) e, dalla
> 0.9.0, 32 bit (i586/i686) — ed è offerto a chi vuole provarlo; sarà rilasciato
> con la 16.0. *Non* è pensato per Slackware 15.0 e non lo sarà mai. Vedi
> [[Status and Roadmap]].

---

## Perché slacker

- **Uno strumento, molti repository.** Il mirror ufficiale,
  `extra`/`testing`/`patches`, alienbob, conraid, ktown, il tuo — tutti in un
  unico modello ordinato per priorità.
- **La priorità prima di tutto.** Un pacchetto installato non viene mai migrato in
  silenzio verso un altro repository né retrocesso. Dai a un repository una
  priorità alta e i suoi pacchetti sono protetti — solo un `repo:name` esplicito la
  scavalca. Vedi [[Repositories and Priority]].
- **Verifica onesta.** GPG a ogni `update`, firme per pacchetto all'installazione,
  **pinning della chiave al primo uso** (trust on first use), e un modello di
  **quarantena** per i repository che si comportano male. Vedi [[Security]].
- **Un vero comando di cronologia.** Una linea temporale (dal più recente al più
  vecchio) di ogni modifica dei pacchetti sulla macchina — installato, aggiornato,
  reinstallato, rimosso — incluse le modifiche fatte da altri strumenti. Vedi
  [[Package History]].
- **Leggero per scelta.** Non reimplementa mai
  `installpkg`/`upgradepkg`/`removepkg`, `gpg` né `bzip2` — invoca gli strumenti
  che Slackware già fornisce.
- **Testo semplice, ovunque.** Tutto ciò che modifichi è un file di testo semplice
  sotto `/etc/slacker/`.

---

## Avvio rapido

Dopo aver installato il pacchetto, modifichi **due file** ed esegui **pochi
comandi**:

```sh
# 1) trova il mirror fresco più veloce, poi attivane uno solo in /etc/slacker/mirrors
slacker find-mirror
$EDITOR /etc/slacker/mirrors

# 2) imposta le priorità dei tuoi repository
$EDITOR /etc/slacker/repos

# 3) controlla la configurazione — funziona anche prima di update, e indica il seguito
slacker status

# 4) importa le chiavi una volta, poi aggiorna
slacker update gpg
slacker update
slacker install-new
slacker upgrade-all
```

Guida completa: [[Quick Start]].

---

## Documentazione

In italiano: [Avvio rapido](https://forge.slackware.nl/rizitis/slacker/wiki/Quick-Start.it)
· [Installazione](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.it)
· [Repository e priorità](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.it)
· [Lista nera](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.it)
· [FAQ](https://forge.slackware.nl/rizitis/slacker/wiki/FAQ.it)
· [L'emblema](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.it)

Documentazione completa (in inglese): [[Commands]] · [[Configuration]] ·
[[Common Workflows]] · [[Distribution Upgrade]] · [[Package History]] ·
[[Dependencies]] · [[Docker]] · [[Security]] · [[Templates]] · [[Comparison]] ·
[[Contributing]] · [[Building and Releasing]] · [[Status and Roadmap]].

---

## Chat

slacker ha una stanza Matrix e un canale Discord: domande, segnalazioni di bug, idee.

**Matrix**
- Stanza: `#slacker:slackware.nl`
- Web: https://element.slackware.nl/#/room/#slacker:slackware.nl
- Qualsiasi client Matrix: https://matrix.to/#/#slacker:slackware.nl

La stanza Matrix è pubblica e la cronologia si legge senza entrare.

**Discord**
- Server: Slackware Linux Community
- Invito: https://discord.gg/EbzzdxK9mG

---

slacker è software libero sotto **Licenza Apache 2.0**, di
**Ioannis Anagnostakis (rizitis)**. Sorgenti:
<https://forge.slackware.nl/rizitis/slacker>.
