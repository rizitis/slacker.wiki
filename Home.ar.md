[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Home) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Home.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Home.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Home.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Home.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Home.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Home.zh) · **AR** · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Home.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Home.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Home.de)

<div dir="rtl">

![slacker](https://forge.slackware.nl/rizitis/slacker/wiki/raw/slacker-banner.svg)

[![slackpkg + slackpkg+](https://img.shields.io/badge/slackpkg%20%2B%20slackpkg%2B-in%20one-1f6feb?style=flat-square)](https://forge.slackware.nl/rizitis/slacker)
[![Rust](https://img.shields.io/badge/Rust-1.92%2B-0d1117?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Slackware](https://img.shields.io/badge/Slackware-current-2ea043?style=flat-square)](https://www.slackware.com/)
[![License](https://img.shields.io/badge/license-Apache--2.0-6e7781?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)

# slacker

**‏`slackpkg` ‏+ ‏`slackpkg+` في أداة واحدة — مدير حزم لِـ Slackware مكتوب بلغة
Rust.**

يمنحك slacker تكافؤًا كاملًا في الإجراءات مع `slackpkg`، وحلَّ أولوياتٍ متعدّد
المستودعات على نمط `slackpkg+`، في ملفٍّ تنفيذيٍّ واحد سريع وخفيف الاعتماديات.
المرآة الرسمية ليست سوى مستودعٍ واحد من بين المستودعات، تختار *أنت* أولويته، فيمكن
أن يقع في أيِّ موضعٍ ضمن منظومتك — والأولوية العالية المتمايزة **تقفل** حزم
المستودع، فلا يستطيع أيُّ مصدرٍ أدنى أولويةً أن يستبدلها أو يخفّض إصدارها بصمت
أبدًا.

> **الحالة: نسخة تجريبية / قيد التطوير.** لم يُصدَر slacker **رسميًّا بعد**. وحتى
> Slackware 16.0 فهو موجَّهٌ إلى **فرع التطوير** وحده — 64-بت (x86_64)، ومنذ
> الإصدار 0.9.0 أيضًا 32-بت (i586/i686) — وهو مُتاحٌ للمختبِرين؛ وسيُصدَر مع 16.0.
> وهو *ليس* موجَّهًا لـ Slackware 15.0 ولن يكون كذلك أبدًا. انظر [[Status and Roadmap]].

---

## لماذا slacker

- **أداةٌ واحدة، مستودعاتٌ كثيرة.** المرآة الرسمية،
  ‏`extra`/`testing`/`patches`، وalienbob، وconraid، وktown، ومستودعك الخاص — كلها
  في نموذجٍ واحدٍ مرتَّبٍ حسب الأولوية.
- **الأولوية فوق كل شيء.** لا تُنقَل حزمةٌ مثبَّتة بصمتٍ إلى مستودعٍ آخر ولا
  يُخفَّض إصدارها أبدًا. امنح مستودعًا أولويةً عالية فتُصبح حزمه محميّة — ولا
  يتجاوز ذلك إلا `repo:name` صريح. انظر [[Repositories and Priority]].
- **تحقُّقٌ نزيه.** GPG عند كل `update`، وتواقيع لكل حزمةٍ عند التثبيت، و**تثبيت
  المفتاح بالثقة عند أول استخدام** (trust on first use)، ونموذج **حَجْر** للمستودعات
  ذات السلوك المريب. انظر [[Security]].
- **أمر تأريخٍ حقيقي.** خطٌّ زمنيٌّ (الأحدث أولًا) لكل تغييرٍ على الحزم في الجهاز —
  تثبيت، ترقية، إعادة تثبيت، إزالة — بل وحتى التغييرات التي أجرتها أدواتٌ أخرى.
  انظر [[Package History]].
- **خفيفٌ بالتصميم.** لا يُعيد أبدًا تنفيذ
  ‏`installpkg`/`upgradepkg`/`removepkg` أو `gpg` أو `bzip2` — بل يستدعي الأدوات
  التي تأتي بها Slackware أصلًا.
- **نصٌّ صِرفٌ في كل مكان.** كلُّ ما تُحرِّره هو ملفُّ نصٍّ صِرفٍ تحت
  ‏`/etc/slacker/`.

---

## البدء السريع

بعد تثبيت الحزمة، تُحرِّر **ملفّين** وتُشغِّل **بضعة أوامر**:

```sh
# 1) ابحث عن أسرع مرآة حديثة، ثم فعِّل سطرًا واحدًا فقط في /etc/slacker/mirrors
slacker find-mirror
$EDITOR /etc/slacker/mirrors

# 2) اضبط أولويات مستودعاتك
$EDITOR /etc/slacker/repos

# 3) افحص الإعداد — يعمل حتى قبل update، ويُبيّن الخطوات التالية
slacker status

# 4) استورد المفاتيح مرّة واحدة، ثم حدِّث
slacker update gpg
slacker update
slacker install-new
slacker upgrade-all
```

الدليل الكامل: [[Quick Start]].

---

## التوثيق

بالعربية: [البدء السريع](https://forge.slackware.nl/rizitis/slacker/wiki/Quick-Start.ar)
· [التثبيت](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ar)
· [المستودعات والأولوية](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.ar)
· [القائمة السوداء](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.ar)
· [الأسئلة الشائعة](https://forge.slackware.nl/rizitis/slacker/wiki/FAQ.ar)
· [الشعار](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.ar)

المرجع الكامل (بالإنجليزية): [[Commands]] · [[Configuration]] ·
[[Common Workflows]] · [[Distribution Upgrade]] · [[Package History]] ·
[[Dependencies]] · [[Docker]] · [[Security]] · [[Templates]] · [[Comparison]] ·
[[Contributing]] · [[Building and Releasing]] · [[Status and Roadmap]].

---

## الدردشة

لدى slacker غرفة على Matrix وقناة على Discord: للأسئلة، والإبلاغ عن الأخطاء، والأفكار.

**Matrix**
- الغرفة: `#slacker:slackware.nl`
- الويب: https://element.slackware.nl/#/room/#slacker:slackware.nl
- أيّ عميل Matrix: https://matrix.to/#/#slacker:slackware.nl

غرفة Matrix عامّة، ويمكن قراءة سجلّها دون الانضمام إليها.

**Discord**
- الخادم: Slackware Linux Community
- رابط الدعوة: https://discord.gg/EbzzdxK9mG

---

‏slacker برمجيةٌ حرّة بموجب **رخصة Apache 2.0**، من تأليف
**Ioannis Anagnostakis (rizitis)**. المصادر:
<https://forge.slackware.nl/rizitis/slacker>.

</div>
