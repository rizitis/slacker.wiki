[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Installation) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.zh) · **AR** · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.de)

<div dir="rtl">

# التثبيت

## الحزمة الثنائية

الحزمة الثنائية لـ **Slackware64-current (x86_64)** موجودة في مستودع **conraid**، ومعها slacker وslacker-gui:

<https://slackers.it/repository/slackware64-current>

ثبِّتها من هناك بـ `installpkg`. ثم فعِّل سطر `conraid` في `/etc/slacker/repos` (موجود فيه أصلًا، مُعلَّقًا)، وستصلك كل نسخة جديدة من slacker عبر `slacker update` و`slacker upgrade-all`.

لمعمارية **aarch64**، تتضمّن الإصدارات على <https://forge.slackware.nl/rizitis/slacker/releases> أحيانًا حزمًا ثنائية.

> ملاحظة: حزم aarch64 يبنيها ويوقّعها [@n4t3r](https://forge.slackware.nl/n4t3r)، ونشكره جزيل الشكر.

لـ **Slackware المستقرّة**، سيكون لـ slacker سكربت SlackBuild على [SlackBuilds.org](https://slackbuilds.org) ابتداءً من Slackware 16.0. **Slackware 15.0 غير مدعومة.**

## أو ابنِ حزمتك بنفسك

لمعمارية أخرى، أو إن كنت تفضّل بناءها بنفسك، نزِّل أرشيف مصدر واحدًا من **أحدث إصدار** من <https://forge.slackware.nl/rizitis/slacker/releases>، مع ملف `.md5` الخاص به:

| Tarball | يبني |
|---|---|
| `slacker-cli-VERSION-source.tar.gz` | slacker وحده |
| `slacker-VERSION-source.tar.gz` | slacker وslacker-gui |
| `slacker-flatpak-VERSION-source.tar.gz` | slacker وslacker-gui وslacker-flatpak |

**اختر واحدًا.** الثلاثة تُنتج الحزمة نفسها `slacker`، فيحلّ أحدها محلّ الآخر، ولا يمكن تثبيتها معًا. ثم، بصلاحيات root:

```sh
md5sum slacker-VERSION-source.tar.gz      # قارن مع ملف .md5
tar xf slacker-VERSION-source.tar.gz
cd slacker-VERSION-source
sh slacker.SlackBuild
installpkg /tmp/slacker-VERSION-*.txz
```

كل أرشيف يُفَكّ إلى `slacker-VERSION-source/`. يطلب SlackBuild تأكيدك قبل أن يبدأ، ويتحقّق من أن نسخة Rust لديك حديثة بما يكفي، ويجلب crates الخاصة بـ Rust من الشبكة، ويبني محتوى الأرشيف في حزمة واحدة في `/tmp`.

يُوفَّر أيضًا أرشيف يحوي الـ crates (vendored) للبناء دون اتصال. **نوصي بالبناء عبر الشبكة**: تأتي الـ crates مباشرة من crates.io، ويُتحقَّق منها مقابل `Cargo.lock` في المصدر.

## ما تُثبّته الحزمة

- الملفّ التنفيذي `slacker` (`/usr/bin/slacker`)،
- صفحة الدليل (`man slacker`)،
- ملفّات الإعداد النصّية تحت `/etc/slacker/`،
- الإكمال التلقائي في الصَّدَفة لـ bash وzsh وfish،
- ‏**slacker-gui** (`/usr/bin/slacker-gui`)، مع مُدخَل سطح المكتب والأيقونات وسياسة polkit التي يستعملها لتنفيذ التغييرات بصلاحيات root، إن كان مُضمَّنًا،
- ‏**slacker-flatpak** (`/usr/bin/slacker-flatpak`)، إن كان مُضمَّنًا.

**أنت لا تنسخ أيَّ شيء.** بعد تثبيت الحزمة، الإعداد الوحيد هو تحرير ملفّين (اختيار مرآةٍ في `mirrors` وضبط أولويات المستودعات في `repos`)، ثم تشغيل `slacker status` (يفحص الإعداد ويُخبرك بما يلي)، و`slacker update gpg`، و`slacker update`. انظر [[Quick Start]].

> عند الترقيات، تُسلِّم Slackware ملفّات الإعداد المتغيّرة بصيغة `*.new` كي لا تُمحى تعديلاتك أبدًا؛ ويساعدك `slacker new-config` على التوفيق بينها.

## ما يحتاجه slacker من النظام

يستعين slacker بالأدوات التي تأتي بها Slackware أصلًا:

- ‏`installpkg` / `upgradepkg` / `removepkg` لعمليات الحزم الفعلية،
- ‏`gpg2` (أو `gpg` إن لم يوجد) للتحقُّق من التواقيع،
- ‏`bzip2` لِـ MANIFEST،
- ‏`sha256sum` لمجاميع SHA الاختبارية،
- ‏`diff` لِـ `new-config`.

يُعالَج TLS داخل العملية بواسطة **rustls**، وتُصرَّف SQLite ضمن الملف التنفيذي، فلا يرتبط slacker **لا بـ OpenSSL النظام ولا بـ SQLite النظام**.

يرتبط **slacker-gui** بـ **GTK4** و**libadwaita (>= 1.5)**، ويحتاج إلى **polkit** (`pkexec`) مع وكيل مصادقة في الجلسة للإجراءات التي تُعدِّل النظام. أمّا slacker نفسه فلا يعتمد عليه.

يرتبط **slacker-flatpak** بـ **GTK4** و**libadwaita (>= 1.5)**، ويحتاج إلى **flatpak**، وهو ليس جزءًا من الحزمة. يشغّل flatpak بصلاحيات المستخدم، لا بصلاحيات root أبدًا؛ وللتغييرات على التثبيت على مستوى النظام (system-wide) يطلب flatpak نفسه الإذن عبر polkit، لذا لا يلزم وكيل المصادقة إلا لهذه التغييرات.

## للمطوِّرين

البناء والاختبارات وأدنى نسخة Rust وتجميد الاعتماديات لحزمة توزيع موضَّحة في [[Contributing]] و[[Building and Releasing]].

## تأكَّد من أنه يعمل

```sh
slacker --version
slacker status        # فحص سلامة الإعداد بأكمله
```

التالي: [[Quick Start]].

</div>
