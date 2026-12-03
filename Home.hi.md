[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Home) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Home.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Home.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Home.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Home.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Home.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Home.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Home.ar) · **HI** · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Home.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Home.de)

![slacker](https://forge.slackware.nl/rizitis/slacker/wiki/raw/slacker-banner.svg)

[![slackpkg + slackpkg+](https://img.shields.io/badge/slackpkg%20%2B%20slackpkg%2B-in%20one-1f6feb?style=flat-square)](https://forge.slackware.nl/rizitis/slacker)
[![Rust](https://img.shields.io/badge/Rust-1.92%2B-0d1117?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Slackware](https://img.shields.io/badge/Slackware-current-2ea043?style=flat-square)](https://www.slackware.com/)
[![License](https://img.shields.io/badge/license-Apache--2.0-6e7781?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)

# slacker

**`slackpkg` + `slackpkg+` एक में — Rust में लिखा गया Slackware का एक पैकेज
प्रबंधक।**

slacker आपको `slackpkg` के साथ पूर्ण क्रिया-समानता और `slackpkg+` शैली का बहु-रिपॉज़िटरी
प्राथमिकता-समाधान देता है — एक ही तेज़ और कम-निर्भरता वाली बाइनरी में। आधिकारिक मिरर बस
रिपॉज़िटरीयों में से एक है, जिसकी प्राथमिकता *आप* चुनते हैं — इसलिए वह आपके ढेर में कहीं
भी रह सकता है, और एक अलग, ऊँची प्राथमिकता किसी रिपॉज़िटरी के पैकेजों को **तालाबंद** कर
देती है, ताकि किसी भी निचली प्राथमिकता का स्रोत उन्हें कभी चुपचाप न बदल सके और न ही
पदावनत कर सके।

> **स्थिति: बीटा / विकासाधीन।** slacker **अभी रिलीज़ नहीं हुआ है**। Slackware 16.0 तक
> यह केवल **डेवलपमेंट ब्रांच** के लिए है — 64-बिट (x86_64) और, 0.9.0 से, 32-बिट
> (i586/i686) — और परीक्षकों के लिए उपलब्ध है; यह 16.0 के साथ रिलीज़ होगा। यह
> Slackware 15.0 के लिए *नहीं* है और कभी नहीं होगा। देखें [[Status and Roadmap]]।

---

## slacker क्यों

- **एक उपकरण, अनेक रिपॉज़िटरी।** आधिकारिक मिरर, `extra`/`testing`/`patches`,
  alienbob, conraid, ktown, आपका अपना — सब एक ही प्राथमिकता-क्रमित मॉडल में।
- **प्राथमिकता सबसे ऊपर।** कोई स्थापित पैकेज कभी चुपचाप किसी अन्य रिपॉज़िटरी में
  स्थानांतरित नहीं होता और न ही पदावनत होता है। किसी रिपॉज़िटरी को ऊँची प्राथमिकता दें और
  उसके पैकेज सुरक्षित हो जाते हैं — केवल एक स्पष्ट `repo:name` ही इसे लाँघता है। देखें
  [[Repositories and Priority]]।
- **ईमानदार सत्यापन।** हर `update` पर GPG, स्थापना पर प्रति-पैकेज हस्ताक्षर, **पहले उपयोग
  पर ही कुंजी का पिनिंग** (trust on first use), और संदिग्ध व्यवहार वाले रिपॉज़िटरीयों के
  लिए एक **क्वारंटीन** मॉडल। देखें [[Security]]।
- **एक सच्चा इतिहास आदेश।** मशीन पर हर पैकेज-परिवर्तन की एक समयरेखा (नवीनतम पहले) —
  स्थापित, उन्नत, पुनः स्थापित, हटाया गया — यहाँ तक कि अन्य उपकरणों द्वारा किए गए
  परिवर्तन भी। देखें [[Package History]]।
- **डिज़ाइन से ही हल्का।** यह `installpkg`/`upgradepkg`/`removepkg`, `gpg` या `bzip2`
  को कभी पुनः क्रियान्वित नहीं करता — यह उन्हीं उपकरणों को बुलाता है जो Slackware पहले
  से देता है।
- **हर जगह सादा पाठ।** आप जो कुछ संपादित करते हैं वह `/etc/slacker/` के अंतर्गत एक सादा
  पाठ फ़ाइल है।

---

## त्वरित आरंभ

पैकेज स्थापित करने के बाद, आप **दो फ़ाइलें** संपादित करते हैं और **कुछ आदेश** चलाते हैं:

```sh
# 1) सबसे तेज़ ताज़ा मिरर खोजें, फिर /etc/slacker/mirrors में केवल एक सक्रिय करें
slacker find-mirror
$EDITOR /etc/slacker/mirrors

# 2) अपने रिपॉज़िटरीयों की प्राथमिकताएँ निर्धारित करें
$EDITOR /etc/slacker/repos

# 3) विन्यास जाँचें — update से पहले भी काम करता है, और आगे के चरण बताता है
slacker status

# 4) कुंजियाँ एक बार आयात करें, फिर ताज़ा करें
slacker update gpg
slacker update
slacker install-new
slacker upgrade-all
```

पूरी मार्गदर्शिका: [[Quick Start]]।

---

## दस्तावेज़ीकरण

हिन्दी में: [त्वरित आरंभ](https://forge.slackware.nl/rizitis/slacker/wiki/Quick-Start.hi)
· [स्थापना](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.hi)
· [रिपॉज़िटरी और प्राथमिकता](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.hi)
· [ब्लैकलिस्ट](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.hi)
· [FAQ](https://forge.slackware.nl/rizitis/slacker/wiki/FAQ.hi)
· [प्रतीक](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.hi)

पूरा संदर्भ (अंग्रेज़ी में): [[Commands]] · [[Configuration]] · [[Common Workflows]] ·
[[Distribution Upgrade]] · [[Package History]] · [[Dependencies]] · [[Docker]] · [[Security]] ·
[[Templates]] · [[Comparison]] · [[Contributing]] · [[Building and Releasing]] ·
[[Status and Roadmap]]।

---

## चैट

slacker का एक Matrix रूम और एक Discord चैनल है: प्रश्न, बग रिपोर्ट, सुझाव।

**Matrix**
- रूम: `#slacker:slackware.nl`
- वेब: https://element.slackware.nl/#/room/#slacker:slackware.nl
- कोई भी Matrix क्लाइंट: https://matrix.to/#/#slacker:slackware.nl

Matrix रूम सार्वजनिक है, और उसका इतिहास जुड़े बिना पढ़ा जा सकता है।

**Discord**
- सर्वर: Slackware Linux Community
- आमंत्रण: https://discord.gg/EbzzdxK9mG

---

slacker **Apache लाइसेंस 2.0** के अंतर्गत मुक्त सॉफ़्टवेयर है, रचयिता
**Ioannis Anagnostakis (rizitis)**। स्रोत:
<https://forge.slackware.nl/rizitis/slacker>।
