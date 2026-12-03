[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Home) · **EL** · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Home.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Home.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Home.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Home.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Home.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Home.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Home.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Home.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Home.de)

![slacker](https://forge.slackware.nl/rizitis/slacker/wiki/raw/slacker-banner.svg)

[![slackpkg + slackpkg+](https://img.shields.io/badge/slackpkg%20%2B%20slackpkg%2B-in%20one-1f6feb?style=flat-square)](https://forge.slackware.nl/rizitis/slacker)
[![Rust](https://img.shields.io/badge/Rust-1.92%2B-0d1117?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Slackware](https://img.shields.io/badge/Slackware-current-2ea043?style=flat-square)](https://www.slackware.com/)
[![License](https://img.shields.io/badge/license-Apache--2.0-6e7781?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)

# slacker

**`slackpkg` + `slackpkg+` σε ένα — ένας package manager του Slackware γραμμένος
σε Rust.**

Ο slacker σου δίνει πλήρη αντιστοιχία ενεργειών με το `slackpkg` και ανάλυση
προτεραιοτήτων πολλαπλών repo σε στιλ `slackpkg+`, μέσα σ' ένα ενιαίο, γρήγορο
binary με ελάχιστες εξαρτήσεις. Ο επίσημος mirror είναι απλώς ένα repository του
οποίου την προτεραιότητα διαλέγεις *εσύ* — μπορεί να σταθεί οπουδήποτε στη στοίβα
σου, κι μια ξεχωριστή, υψηλή προτεραιότητα *κλειδώνει* τα πακέτα ενός repo ώστε
τίποτα χαμηλότερης προτεραιότητας να μην μπορεί ποτέ σιωπηλά να τα αντικαταστήσει
ή να τα υποβαθμίσει.

> **Κατάσταση: beta / υπό εξέλιξη.** Ο slacker **δεν έχει βγει ακόμα σε release**.
> Μέχρι το Slackware 16.0 αφορά μόνο το **development branch** — 64-bit (x86_64)
> και, από την 0.9.0, 32-bit (i586/i686) — και προσφέρεται για testers· θα βγει σε
> release μαζί με το 16.0. *Δεν* χτίζεται για Slackware 15.0 και δε θα χτιστεί ποτέ.
> Δες [[Status and Roadmap]].

---

## Γιατί slacker

- **Ένα εργαλείο, πολλά repositories.** Επίσημος mirror,
  `extra`/`testing`/`patches`, alienbob, conraid, ktown, το δικό σου — όλα σ' ένα
  μοντέλο ταξινομημένο κατά προτεραιότητα.
- **Προτεραιότητα πάνω απ' όλα.** Ένα εγκατεστημένο πακέτο δε μεταναστεύει ποτέ
  σιωπηλά σ' άλλο repository, ούτε υποβαθμίζεται. Δώσε σ' ένα repo υψηλή
  προτεραιότητα και τα πακέτα του προστατεύονται — μόνο ένα ρητό `repo:name` pin
  το παρακάμπτει. Δες [[Repositories and Priority]].
- **Τίμια επαλήθευση.** GPG σε κάθε `update`, υπογραφές ανά πακέτο κατά την
  εγκατάσταση, **trust-on-first-use key pinning**, και μοντέλο **quarantine** για
  repos που δε συμπεριφέρονται σωστά. Δες [[Security]].
- **Πραγματική εντολή history.** Χρονολόγιο (νεότερα πρώτα) κάθε αλλαγής πακέτου
  στο μηχάνημα — εγκατάσταση, αναβάθμιση, επανεγκατάσταση, αφαίρεση — ακόμη κι
  αλλαγές από άλλα εργαλεία. Δες [[Package History]].
- **Λεπτό εκ σχεδιασμού.** Δεν ξαναϋλοποιεί ποτέ τα
  `installpkg`/`upgradepkg`/`removepkg`, το `gpg` ή το `bzip2` — καλεί τα εργαλεία
  που ήδη έρχονται με το Slackware.
- **Παντού απλό κείμενο.** Ό,τι επεξεργάζεσαι είναι αρχείο απλού κειμένου κάτω από
  το `/etc/slacker/`.

---

## Γρήγορη εκκίνηση

Αφού εγκαταστήσεις το πακέτο, επεξεργάζεσαι **δύο αρχεία** και τρέχεις **λίγες
εντολές**:

```sh
# 1) βρες τον πιο γρήγορο φρέσκο mirror, μετά ενεργοποίησε έναν στο /etc/slacker/mirrors
slacker find-mirror
$EDITOR /etc/slacker/mirrors

# 2) όρισε τις προτεραιότητες των repo
$EDITOR /etc/slacker/repos

# 3) έλεγξε το setup — δουλεύει ακόμη και πριν το update, και λέει τι ν' ακολουθήσει
slacker status

# 4) εισήγαγε τα κλειδιά μία φορά, μετά ανανέωσε
slacker update gpg
slacker update
slacker install-new
slacker upgrade-all
```

Πλήρης οδηγός: [[Quick Start]].

---

## Τεκμηρίωση

Στα ελληνικά: [Γρήγορη εκκίνηση](https://forge.slackware.nl/rizitis/slacker/wiki/Quick-Start.el)
· [Εγκατάσταση](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.el)
· [Repositories και προτεραιότητα](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.el)
· [Blacklist](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.el)
· [FAQ](https://forge.slackware.nl/rizitis/slacker/wiki/FAQ.el)
· [Το Έμβλημα](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.el)

Πλήρης τεκμηρίωση (στα αγγλικά): [[Commands]] · [[Configuration]] ·
[[Common Workflows]] · [[Distribution Upgrade]] · [[Package History]] ·
[[Dependencies]] · [[Docker]] · [[Security]] · [[Templates]] · [[Comparison]] ·
[[Contributing]] · [[Building and Releasing]] · [[Status and Roadmap]].

---

## Συζήτηση

Ο slacker έχει ένα δωμάτιο στο Matrix και ένα κανάλι στο Discord: ερωτήσεις, αναφορές σφαλμάτων, ιδέες.

**Matrix**
- Δωμάτιο: `#slacker:slackware.nl`
- Web: https://element.slackware.nl/#/room/#slacker:slackware.nl
- Οποιοσδήποτε Matrix client: https://matrix.to/#/#slacker:slackware.nl

Το δωμάτιο στο Matrix είναι δημόσιο και το ιστορικό διαβάζεται χωρίς να μπεις.

**Discord**
- Server: Slackware Linux Community
- Πρόσκληση: https://discord.gg/EbzzdxK9mG

---

Ο slacker είναι ελεύθερο λογισμικό υπό την **Apache License 2.0**, από τον
**Ιωάννη Αναγνωστάκη (rizitis)**. Πηγές:
<https://forge.slackware.nl/rizitis/slacker>.
