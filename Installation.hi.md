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

किसी दूसरे आर्किटेक्चर के लिए, या अगर आप इसे स्वयं बनाना पसंद करते हैं, तो <https://forge.slackware.nl/rizitis/slacker/releases> पर **नवीनतम रिलीज़** से अपने ज़रूरत के source tarball डाउनलोड करें, हर एक अपनी `.md5` के साथ। हर tarball उसी नाम का एक पैकेज बनाता है:

| Tarball | पैकेज | यह क्या है |
|---|---|---|
| `slacker-cli-VERSION-source.tar.gz` | `slacker-cli` | केवल कमांड-लाइन टूल (सर्वर, टर्मिनल) |
| `slacker-gui-VERSION-source.tar.gz` | `slacker-gui` | केवल GTK4 इंटरफ़ेस; **`slacker-cli` आवश्यक है** |
| `slacker-VERSION-source.tar.gz` | `slacker` | कमांड-लाइन टूल और slacker-gui एक ही पैकेज में |
| `slacker-flatpak-VERSION-source.tar.gz` | `slacker-flatpak` | Flatpak प्रोग्राम; अपने आप में स्वतंत्र, **`flatpak` आवश्यक है** |

हर tarball अपने प्रोग्राम का संस्करण रखता है, इसलिए चारों में `VERSION` एक जैसा नहीं है (slacker-gui और slacker-flatpak की अपनी संख्याएँ हैं)।

**`slacker-cli` चुनें (विंडो चाहिए तो साथ में `slacker-gui`), या `slacker`; दोनों कभी नहीं।** `slacker` में वही फ़ाइलें हैं जो `slacker-cli` और `slacker-gui` में मिलाकर हैं, और pkgtools टकराव की जाँच नहीं करते, इसलिए `installpkg` आपको नहीं रोकेगा। `slacker-flatpak` इनमें से किसी से नहीं टकराता: इसे किसी के भी साथ, या अकेले स्थापित करें।

फिर, root के रूप में, हर tarball के लिए (यहाँ `slacker-cli`; दूसरे के लिए नाम बदलें):

```sh
md5sum slacker-cli-VERSION-source.tar.gz      # .md5 फ़ाइल से मिलाएँ
tar xf slacker-cli-VERSION-source.tar.gz
cd slacker-cli-VERSION-source
sh slacker-cli.SlackBuild
installpkg /tmp/slacker-cli-VERSION-*.txz
```

हर tarball `नाम-VERSION-source/` में खुलता है और उसमें `नाम.SlackBuild` होता है। SlackBuild नेटवर्क से Rust crates लाता है, `--locked` के साथ बनाता है (वही crates जो स्रोत का `Cargo.lock` बताता है), टेस्ट चलाता है और पैकेज `/tmp` में छोड़ता है। slacker के लिए Rust 1.89 या नया, और slacker-gui तथा slacker-flatpak के लिए 1.92 या नया चाहिए; पुराने संस्करण पर बिल्ड एक संदेश के साथ रुक जाता है जो आवश्यक संस्करण बताता है। `slacker` के tarball के साथ, `GUI=no sh slacker.SlackBuild` slacker-gui को छोड़ देता है।

ऑफ़लाइन बिल्ड के लिए crates सहित (vendored) एक tarball भी दिया जाता है। **हम नेटवर्क वाले बिल्ड की सलाह देते हैं**: crates सीधे crates.io से आते हैं और स्रोत के `Cargo.lock` से जाँचे जाते हैं।

### हस्ताक्षर जाँचना (वैकल्पिक)

0.14.6 से रिलीज़ पेज की हर फ़ाइल के साथ एक minisign हस्ताक्षर भी है, `फ़ाइल.minisig2`, जो मेंटेनर की post-quantum (SLH-DSA) कुंजी से बना है। इसे जाँचने के लिए **minisign 2.0 या नया** चाहिए (SlackBuilds.org पर उपलब्ध); minisign 0.12 और पुराने संस्करण ये हस्ताक्षर नहीं जाँच सकते। `.minisig2` फ़ाइल को उसी डायरेक्टरी में रखें जिसमें फ़ाइल है, और चलाएँ:

```sh
minisign -Vm slacker-cli-VERSION-source.tar.gz -P U0y84xSMkNdks+1lV7wi//V0p19KFUrDO++Fky4uUQP83e3aaRRVtNwP
```

सही फ़ाइल `Signature and comment signature verified` और हस्ताक्षर की तारीख वाला एक trusted comment दिखाती है। अगर कुछ और दिखे, या कमांड त्रुटि के साथ समाप्त हो, तो फ़ाइल का उपयोग न करें।

सार्वजनिक कुंजी यहाँ भी प्रकाशित है:

- <https://f003.backblazeb2.com/file/sbo-src/minisign2.pub>
- <https://raw.githubusercontent.com/rizitis/my-SLH-DSA/refs/heads/main/README.md>
- <https://forge.slackware.nl/rizitis/Various-patches-scripts/raw/branch/main/minisign2.pub>
- <https://codeberg.org/rizitis/my_minisign2_pub_key/raw/branch/main/minisign2.pub>

### एक पैकेज से दूसरे पर जाना

`/etc/slacker/` में आपकी सेटिंग्स जैसी हैं वैसी रहती हैं; `upgradepkg` एक पैकेज को दूसरे से बदल देता है।

`slacker` से `slacker-cli` और `slacker-gui` पर:

```sh
upgradepkg slacker%slacker-cli-VERSION-ARCH-BUILD_FRG.txz
installpkg slacker-gui-VERSION-ARCH-BUILD_FRG.txz      # केवल अगर विंडो चाहिए
```

`slacker-cli` (और `slacker-gui`) से वापस `slacker` पर:

```sh
removepkg slacker-gui                                  # अगर स्थापित है
upgradepkg slacker-cli%slacker-VERSION-ARCH-BUILD_FRG.txz
```

## पैकेज क्या स्थापित करते हैं

- **slacker-cli**: `slacker` executable (`/usr/bin/slacker`), man पेज (`man slacker`), `/etc/slacker/` के अंतर्गत सादे टेक्स्ट की कॉन्फ़िग फ़ाइलें, और bash, zsh तथा fish के लिए shell completions।
- **slacker-gui**: `/usr/bin/slacker-gui`, उसकी डेस्कटॉप एंट्री, आइकन और वह polkit नीति जिससे वह बदलाव root के रूप में चलाता है।
- **slacker**: ऊपर slacker-cli और slacker-gui का सब कुछ।
- **slacker-flatpak**: `/usr/bin/slacker-flatpak`, उसकी डेस्कटॉप एंट्री, आइकन और उसका man पेज (`man slacker-flatpak`)।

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
