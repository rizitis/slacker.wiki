[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Installation) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ar) · **HI** · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.de)

# स्थापना

## बाइनरी पैकेज

**Slackware64-current (x86_64)** के लिए बाइनरी पैकेज **conraid** के रिपॉज़िटरी में है, slacker और slacker-gui के साथ:

<https://slackers.it/repository/slackware64-current>

उसे वहाँ से `installpkg` से स्थापित करें। फिर `/etc/slacker/repos` में `conraid` वाली पंक्ति सक्रिय करें (वह पहले से वहाँ है, टिप्पणी के रूप में), और slacker का हर नया संस्करण `slacker update` और `slacker upgrade-all` के साथ आएगा।

**aarch64** के लिए, <https://forge.slackware.nl/rizitis/slacker/releases> पर रिलीज़ में कभी-कभी बाइनरी पैकेज भी होते हैं।

> नोट: aarch64 पैकेज [@n4t3r](https://forge.slackware.nl/n4t3r) बनाते और हस्ताक्षरित करते हैं, जिनका हम बहुत धन्यवाद करते हैं।

**Slackware stable** के लिए, Slackware 16.0 से slacker का SlackBuild [SlackBuilds.org](https://slackbuilds.org) पर होगा। **Slackware 15.0 समर्थित नहीं है।**

## या अपना पैकेज स्वयं बनाएँ

किसी अन्य आर्किटेक्चर के लिए, या यदि आप इसे स्वयं बनाना पसंद करते हैं, तो <https://forge.slackware.nl/rizitis/slacker/releases> से **नवीनतम रिलीज़** का एक स्रोत tarball उसकी `.md5` के साथ डाउनलोड करें:

| Tarball | बनाता है |
|---|---|
| `slacker-cli-VERSION-source.tar.gz` | केवल slacker |
| `slacker-VERSION-source.tar.gz` | slacker और slacker-gui |
| `slacker-flatpak-VERSION-source.tar.gz` | slacker, slacker-gui और slacker-flatpak |

**कोई एक चुनें।** तीनों एक ही `slacker` पैकेज बनाते हैं, इसलिए वे एक-दूसरे को बदल देते हैं; उन्हें साथ-साथ स्थापित नहीं किया जा सकता। फिर, root के रूप में:

```sh
md5sum slacker-VERSION-source.tar.gz      # .md5 फ़ाइल से मिलान करें
tar xf slacker-VERSION-source.tar.gz
cd slacker-VERSION-source
sh slacker.SlackBuild
installpkg /tmp/slacker-VERSION-*.txz
```

हर tarball `slacker-VERSION-source/` में खुलता है। SlackBuild शुरू करने से पहले पुष्टि माँगता है, जाँचता है कि आपका Rust पर्याप्त नया है, नेटवर्क से Rust crates लाता है, और tarball में जो है उसे `/tmp` में एक पैकेज में बनाता है।

ऑफ़लाइन बिल्ड के लिए crates सहित (vendored) एक tarball भी दिया जाता है। **हम ऑनलाइन बिल्ड की सलाह देते हैं**: crates सीधे crates.io से आते हैं और स्रोत की `Cargo.lock` से जाँचे जाते हैं।

## पैकेज क्या स्थापित करता है

- निष्पाद्य `slacker` (`/usr/bin/slacker`),
- man पृष्ठ (`man slacker`),
- `/etc/slacker/` के अंतर्गत सादा-पाठ विन्यास फ़ाइलें,
- bash, zsh और fish के लिए शेल कम्प्लीशन,
- **slacker-gui** (`/usr/bin/slacker-gui`), उसकी डेस्कटॉप प्रविष्टि, आइकन और वह polkit नीति जिसके ज़रिए वह परिवर्तन root के रूप में करता है, यदि शामिल हो,
- **slacker-flatpak** (`/usr/bin/slacker-flatpak`), यदि शामिल हो।

**आप कुछ भी प्रतिलिपि नहीं करते।** पैकेज स्थापित करने के बाद, एकमात्र विन्यास दो फ़ाइलें संपादित करना है (`mirrors` में एक मिरर चुनना और `repos` में रिपॉज़िटरी की प्राथमिकताएँ निर्धारित करना), और फिर `slacker status` (विन्यास जाँचता है और बताता है कि आगे क्या करना है), `slacker update gpg` तथा `slacker update` चलाना। देखें [[Quick Start]]।

> उन्नयन के समय, Slackware बदली हुई विन्यास फ़ाइलें `*.new` के रूप में देता है ताकि आपके संपादन कभी अधिलेखित न हों; `slacker new-config` आपको उनका मेल बैठाने में मदद करता है।

## slacker को तंत्र से क्या चाहिए

slacker उन्हीं उपकरणों का उपयोग करता है जो Slackware पहले से देता है:

- `installpkg` / `upgradepkg` / `removepkg` — असली पैकेज संक्रियाओं के लिए,
- `gpg2` (न हो तो `gpg`) — हस्ताक्षर सत्यापन के लिए,
- `bzip2` — MANIFEST के लिए,
- `sha256sum` — SHA चेकसम के लिए,
- `diff` — `new-config` के लिए।

TLS को प्रक्रिया के भीतर ही **rustls** संभालता है, और SQLite बाइनरी में ही कम्पाइल होता है, इसलिए slacker **न तंत्र के OpenSSL से लिंक होता है, न तंत्र के SQLite से**।

**slacker-gui** **GTK4** और **libadwaita (>= 1.5)** से लिंक होता है, और तंत्र बदलने वाली क्रियाओं के लिए सत्र में प्रमाणीकरण एजेंट के साथ **polkit** (`pkexec`) चाहिए। slacker स्वयं इस पर निर्भर नहीं है।

**slacker-flatpak** **GTK4** और **libadwaita (>= 1.5)** से लिंक होता है और उसे **flatpak** चाहिए, जो पैकेज का हिस्सा नहीं है। वह flatpak को उपयोगकर्ता के रूप में चलाता है, कभी root के रूप में नहीं; पूरे तंत्र की (system-wide) स्थापना में परिवर्तनों के लिए flatpak स्वयं polkit के ज़रिए पूछता है, इसलिए प्रमाणीकरण एजेंट केवल उन्हीं के लिए चाहिए।

## डेवलपर्स के लिए

बिल्ड, परीक्षण, न्यूनतम Rust संस्करण और वितरण पैकेज के लिए निर्भरताओं को स्थिर करना [[Contributing]] और [[Building and Releasing]] में है।

## जाँचें कि यह काम करता है

```sh
slacker --version
slacker status        # पूरे विन्यास की स्वास्थ्य-जाँच
```

आगे: [[Quick Start]]।
