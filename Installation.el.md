[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Installation) · **EL** · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.de)

# Εγκατάσταση

## Το δυαδικό πακέτο

Το δυαδικό πακέτο για το **Slackware64-current (x86_64)** βρίσκεται στο repo του **conraid**, μαζί με το slacker και το slacker-gui:

<https://slackers.it/repository/slackware64-current>

Εγκατάστησέ το από εκεί με `installpkg`. Μετά ενεργοποίησε τη γραμμή `conraid` στο `/etc/slacker/repos` (υπάρχει ήδη, σχολιασμένη), και κάθε νέα έκδοση του slacker θα έρχεται με `slacker update` και `slacker upgrade-all`.

Για **aarch64**, τα releases στο <https://forge.slackware.nl/rizitis/slacker/releases> έχουν μερικές φορές και δυαδικά πακέτα.

> ΣΗΜΕΙΩΣΗ: τα πακέτα για aarch64 τα χτίζει και τα υπογράφει ο [@n4t3r](https://forge.slackware.nl/n4t3r), τον οποίο ευχαριστούμε πολύ.

Για το **σταθερό Slackware**, ο slacker θα έχει SlackBuild στο [SlackBuilds.org](https://slackbuilds.org) από το Slackware 16.0 και μετά. **Το Slackware 15.0 δεν υποστηρίζεται.**

## Ή χτίσε το δικό σου πακέτο

Για άλλη αρχιτεκτονική, ή αν προτιμάς να το χτίσεις μόνος σου, κατέβασε τα source tarballs που χρειάζεσαι από το **τελευταίο release** στο <https://forge.slackware.nl/rizitis/slacker/releases>, το καθένα με το `.md5` του. Κάθε tarball φτιάχνει ένα πακέτο με το ίδιο όνομα:

| Tarball | Πακέτο | Τι είναι |
|---|---|---|
| `slacker-cli-VERSION-source.tar.gz` | `slacker-cli` | μόνο το εργαλείο γραμμής εντολών (servers, τερματικά) |
| `slacker-gui-VERSION-source.tar.gz` | `slacker-gui` | μόνο το GTK4 παράθυρο· **χρειάζεται το `slacker-cli`** |
| `slacker-VERSION-source.tar.gz` | `slacker` | το εργαλείο γραμμής εντολών και το slacker-gui σε ένα πακέτο |
| `slacker-flatpak-VERSION-source.tar.gz` | `slacker-flatpak` | το πρόγραμμα για Flatpak· στέκεται μόνο του, **χρειάζεται το `flatpak`** |

Κάθε tarball έχει την έκδοση του δικού του προγράμματος, οπότε το `VERSION` δεν είναι ίδιο και στα τέσσερα (τα slacker-gui και slacker-flatpak έχουν δική τους αρίθμηση).

**Διάλεξε `slacker-cli` (και `slacker-gui` αν θέλεις το παράθυρο), ή `slacker`· ποτέ και τα δύο.** Το `slacker` έχει τα ίδια αρχεία με τα `slacker-cli` και `slacker-gui` μαζί, και τα pkgtools δεν ελέγχουν συγκρούσεις, οπότε το `installpkg` δεν θα σε σταματήσει. Το `slacker-flatpak` δεν συγκρούεται με κανένα: βάλ' το δίπλα σε οποιοδήποτε, ή μόνο του.

Μετά, ως root, για κάθε tarball (εδώ το `slacker-cli`· για άλλο άλλαξε το όνομα):

```sh
md5sum slacker-cli-VERSION-source.tar.gz      # σύγκρινε με το αρχείο .md5
tar xf slacker-cli-VERSION-source.tar.gz
cd slacker-cli-VERSION-source
sh slacker-cli.SlackBuild
installpkg /tmp/slacker-cli-VERSION-*.txz
```

Κάθε tarball αποσυμπιέζεται στο `ΟΝΟΜΑ-VERSION-source/` και έχει μέσα το `ΟΝΟΜΑ.SlackBuild`. Το SlackBuild κατεβάζει τα crates της Rust από το δίκτυο, χτίζει με `--locked` (τα crates που ορίζει το `Cargo.lock` του κώδικα), τρέχει τα tests και αφήνει το πακέτο στο `/tmp`. Χρειάζεται Rust 1.89 ή νεότερη για τον slacker, 1.92 ή νεότερη για τα slacker-gui και slacker-flatpak· με παλιότερη το χτίσιμο σταματά με μήνυμα που λέει ποια έκδοση θέλει. Με το tarball του `slacker`, το `GUI=no sh slacker.SlackBuild` αφήνει έξω το slacker-gui.

Υπάρχει και tarball με τα crates (vendored), για χτίσιμο χωρίς δίκτυο. **Συστήνουμε το χτίσιμο με δίκτυο**: τα crates έρχονται κατευθείαν από το crates.io, ελεγμένα με το `Cargo.lock` του κώδικα.

### Έλεγχος υπογραφής (προαιρετικός)

Από το 0.14.6 κάθε αρχείο της σελίδας release έχει και υπογραφή minisign, `ΑΡΧΕΙΟ.minisig2`, με το post-quantum (SLH-DSA) κλειδί του συντηρητή. Για τον έλεγχο χρειάζεται **minisign 2.0 ή νεότερο** (υπάρχει στο SlackBuilds.org)· το minisign 0.12 και τα παλιότερα δεν ελέγχουν αυτές τις υπογραφές. Κράτα το `.minisig2` στον ίδιο φάκελο με το αρχείο και τρέξε:

```sh
minisign -Vm slacker-cli-VERSION-source.tar.gz -P U0y84xSMkNdks+1lV7wi//V0p19KFUrDO++Fky4uUQP83e3aaRRVtNwP
```

Ένα σωστό αρχείο τυπώνει `Signature and comment signature verified` και ένα trusted comment με την ημερομηνία που υπογράφηκε. Αν τυπώσει οτιδήποτε άλλο ή βγει με σφάλμα, μη χρησιμοποιήσεις το αρχείο.

Το δημόσιο κλειδί δημοσιεύεται επίσης στα:

- <https://f003.backblazeb2.com/file/sbo-src/minisign2.pub>
- <https://raw.githubusercontent.com/rizitis/my-SLH-DSA/refs/heads/main/README.md>
- <https://forge.slackware.nl/rizitis/Various-patches-scripts/raw/branch/main/minisign2.pub>
- <https://codeberg.org/rizitis/my_minisign2_pub_key/raw/branch/main/minisign2.pub>

### Αλλαγή από το ένα πακέτο στο άλλο

Οι ρυθμίσεις σου στο `/etc/slacker/` μένουν ως έχουν· το `upgradepkg` αλλάζει το ένα πακέτο με το άλλο.

Από το `slacker` στα `slacker-cli` και `slacker-gui`:

```sh
upgradepkg slacker%slacker-cli-VERSION-ARCH-BUILD_FRG.txz
installpkg slacker-gui-VERSION-ARCH-BUILD_FRG.txz      # μόνο αν θέλεις το παράθυρο
```

Από το `slacker-cli` (και το `slacker-gui`) πίσω στο `slacker`:

```sh
removepkg slacker-gui                                  # αν είναι εγκατεστημένο
upgradepkg slacker-cli%slacker-VERSION-ARCH-BUILD_FRG.txz
```

## Τι εγκαθιστούν τα πακέτα

- **slacker-cli**: το εκτελέσιμο `slacker` (`/usr/bin/slacker`), τη σελίδα man (`man slacker`), τα αρχεία ρυθμίσεων απλού κειμένου κάτω από το `/etc/slacker/` και τα shell completions για bash, zsh και fish.
- **slacker-gui**: το `/usr/bin/slacker-gui`, το desktop entry του, τα εικονίδια και το polkit policy που χρησιμοποιεί για να κάνει τις αλλαγές ως root.
- **slacker**: όλα όσα έχουν τα slacker-cli και slacker-gui παραπάνω.
- **slacker-flatpak**: το `/usr/bin/slacker-flatpak`, το desktop entry του, τα εικονίδια και τη σελίδα man του (`man slacker-flatpak`).

**Δεν αντιγράφεις τίποτα.** Μετά την εγκατάσταση του πακέτου, το μόνο στήσιμο είναι να επεξεργαστείς δύο αρχεία (να διαλέξεις mirror στο `mirrors` και να ορίσεις τις προτεραιότητες των repo στο `repos`) και μετά να τρέξεις `slacker status` (ελέγχει το setup και σου λέει τι ακολουθεί), `slacker update gpg` και `slacker update`. Δες [[Quick Start]].

> Στις αναβαθμίσεις, το Slackware παραδίδει τα αλλαγμένα αρχεία ρυθμίσεων ως `*.new`, ώστε οι αλλαγές σου να μη χάνονται ποτέ· το `slacker new-config` σε βοηθά να τα συμβιβάσεις.

## Τι χρειάζεται ο slacker από το σύστημα

Ο slacker καλεί τα εργαλεία που ήδη έρχονται με το Slackware:

- `installpkg` / `upgradepkg` / `removepkg` για τις πραγματικές ενέργειες στα πακέτα,
- `gpg2` (ή `gpg` αν λείπει) για την επαλήθευση υπογραφών,
- `bzip2` για το MANIFEST,
- `sha256sum` για τα SHA checksums,
- `diff` για το `new-config`.

Το TLS το χειρίζεται μέσα στη διεργασία το **rustls**, και η SQLite μπαίνει μέσα στο binary, οπότε ο slacker **δεν κάνει link ούτε σε system-OpenSSL ούτε σε system-SQLite**.

Το **slacker-gui** κάνει link σε **GTK4** και **libadwaita (>= 1.5)**, και χρειάζεται **polkit** (`pkexec`) με authentication agent στη συνεδρία για τις ενέργειες που αλλάζουν το σύστημα. Ο ίδιος ο slacker δεν εξαρτάται από αυτό.

Το **slacker-flatpak** κάνει link σε **GTK4** και **libadwaita (>= 1.5)** και χρειάζεται το **flatpak**, που δεν είναι μέρος του πακέτου. Τρέχει το flatpak ως χρήστης, ποτέ ως root· για αλλαγές στην εγκατάσταση όλου του συστήματος (system-wide) ρωτά το ίδιο το flatpak μέσω polkit, οπότε authentication agent χρειάζεται μόνο για αυτές.

## Για developers

Το χτίσιμο, τα tests, η ελάχιστη έκδοση Rust και το πάγωμα των εξαρτήσεων για πακέτο διανομής περιγράφονται στα [[Contributing]] και [[Building and Releasing]].

## Επιβεβαίωσε ότι δουλεύει

```sh
slacker --version
slacker status        # έλεγχος όλου του setup
```

Μετά: [[Quick Start]].
