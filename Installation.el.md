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

Για άλλη αρχιτεκτονική, ή αν προτιμάς να το χτίσεις μόνος σου, κατέβασε ένα source tarball του **τελευταίου release** από το <https://forge.slackware.nl/rizitis/slacker/releases>, μαζί με το `.md5` του:

| Tarball | Χτίζει |
|---|---|
| `slacker-cli-VERSION-source.tar.gz` | μόνο τον slacker |
| `slacker-VERSION-source.tar.gz` | slacker και slacker-gui |
| `slacker-flatpak-VERSION-source.tar.gz` | slacker, slacker-gui και slacker-flatpak |

**Διάλεξε ένα.** Και τα τρία φτιάχνουν το ίδιο πακέτο `slacker`, οπότε το ένα αντικαθιστά το άλλο· δεν εγκαθίστανται μαζί. Μετά, ως root:

```sh
md5sum slacker-VERSION-source.tar.gz      # σύγκρινε με το αρχείο .md5
tar xf slacker-VERSION-source.tar.gz
cd slacker-VERSION-source
sh slacker.SlackBuild
installpkg /tmp/slacker-VERSION-*.txz
```

Κάθε tarball αποσυμπιέζεται στο `slacker-VERSION-source/`. Το SlackBuild ζητά επιβεβαίωση πριν ξεκινήσει, ελέγχει ότι η Rust σου είναι αρκετά νέα, κατεβάζει τα crates της Rust από το δίκτυο, και χτίζει ό,τι περιέχει το tarball σε ένα πακέτο στο `/tmp`.

Υπάρχει και tarball με τα crates (vendored), για χτίσιμο χωρίς δίκτυο. **Συστήνουμε το χτίσιμο με δίκτυο**: τα crates έρχονται κατευθείαν από το crates.io, ελεγμένα με το `Cargo.lock` του κώδικα.

## Τι εγκαθιστά το πακέτο

- το εκτελέσιμο `slacker` (`/usr/bin/slacker`),
- τη σελίδα man (`man slacker`),
- τα αρχεία ρυθμίσεων απλού κειμένου κάτω από το `/etc/slacker/`,
- τα shell completions για bash, zsh και fish,
- το **slacker-gui** (`/usr/bin/slacker-gui`), με το desktop entry, τα εικονίδια και το polkit policy που χρησιμοποιεί για να κάνει τις αλλαγές ως root, όταν περιλαμβάνεται,
- το **slacker-flatpak** (`/usr/bin/slacker-flatpak`), όταν περιλαμβάνεται.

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
