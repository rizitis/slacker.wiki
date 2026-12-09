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

لمعمارية أخرى، أو إن كنت تفضّل بناءها بنفسك، نزِّل أرشيفات المصدر التي تحتاجها من **أحدث إصدار** على <https://forge.slackware.nl/rizitis/slacker/releases>، كلٌّ مع ملف `.md5` الخاص به. كل أرشيف يبني حزمة بالاسم نفسه:

| الأرشيف | الحزمة | ما هي |
|---|---|---|
| `slacker-cli-VERSION-source.tar.gz` | `slacker-cli` | أداة سطر الأوامر وحدها (الخوادم، الطرفيات) |
| `slacker-gui-VERSION-source.tar.gz` | `slacker-gui` | واجهة GTK4 وحدها؛ **تتطلّب `slacker-cli`** |
| `slacker-VERSION-source.tar.gz` | `slacker` | أداة سطر الأوامر وslacker-gui في حزمة واحدة |
| `slacker-flatpak-VERSION-source.tar.gz` | `slacker-flatpak` | برنامج Flatpak؛ مستقلّ، **يتطلّب `flatpak`** |

كل أرشيف يحمل إصدار برنامجه، لذا فإن `VERSION` ليس نفسه في الأربعة (لـ slacker-gui وslacker-flatpak ترقيمهما الخاص).

**اختر `slacker-cli` (ومعه `slacker-gui` إن أردت النافذة)، أو `slacker`؛ لا الاثنين معًا أبدًا.** تحوي `slacker` الملفات نفسها التي تحويها `slacker-cli` و`slacker-gui` معًا، وأدوات pkgtools لا تتحقّق من التعارض، فلن يوقفك `installpkg`. أما `slacker-flatpak` فلا يتعارض مع أيٍّ منها: ثبّته بجانب أيٍّ منها، أو وحده.

ثم، بصلاحيات root، لكل أرشيف (هنا `slacker-cli`؛ لغيره بدِّل الاسم):

```sh
md5sum slacker-cli-VERSION-source.tar.gz      # قارِن بملف .md5
tar xf slacker-cli-VERSION-source.tar.gz
cd slacker-cli-VERSION-source
sh slacker-cli.SlackBuild
installpkg /tmp/slacker-cli-VERSION-*.txz
```

كل أرشيف يُفَكّ إلى `الاسم-VERSION-source/` وفيه `الاسم.SlackBuild`. يجلب SlackBuild حزم crates الخاصة بـ Rust من الشبكة، ويبني بـ `--locked` (أي crates التي يحدّدها `Cargo.lock` في المصدر)، ويشغّل الاختبارات، ويترك الحزمة في `/tmp`. يلزم Rust 1.89 أو أحدث لـ slacker، و1.92 أو أحدث لـ slacker-gui وslacker-flatpak؛ مع إصدار أقدم يتوقّف البناء برسالة تذكر الإصدار المطلوب. مع أرشيف `slacker`، الأمر `GUI=no sh slacker.SlackBuild` يستثني slacker-gui.

يُوفَّر أيضًا أرشيف فيه crates مضمَّنة (vendored) للبناء دون شبكة. **نوصي بالبناء عبر الشبكة**: تأتي crates مباشرة من crates.io، ويُتحقَّق منها مقابل `Cargo.lock` في المصدر.

### التحقّق من التوقيع (اختياري)

بدءًا من 0.14.6، لكل ملف في صفحة الإصدار توقيع minisign أيضًا، `الملف.minisig2`، مصنوع بمفتاح المُشرف ما بعد الكمّي (SLH-DSA). يتطلّب التحقّق منه **minisign 2.0 أو أحدث** (متوفّر في SlackBuilds.org)؛ لا يستطيع minisign 0.12 وما قبله التحقّق من هذه التواقيع. ضع ملف `.minisig2` في المجلّد نفسه الذي فيه الملف، ثم شغّل:

```sh
minisign -Vm slacker-cli-VERSION-source.tar.gz -P U0y84xSMkNdks+1lV7wi//V0p19KFUrDO++Fky4uUQP83e3aaRRVtNwP
```

الملف السليم يطبع `Signature and comment signature verified` وتعليقًا موثوقًا (trusted comment) فيه تاريخ التوقيع. إن طبع أي شيء آخر، أو انتهى بخطأ، فلا تستخدم الملف.

المفتاح العام منشور أيضًا في:

- <https://f003.backblazeb2.com/file/sbo-src/minisign2.pub>
- <https://raw.githubusercontent.com/rizitis/my-SLH-DSA/refs/heads/main/README.md>
- <https://forge.slackware.nl/rizitis/Various-patches-scripts/raw/branch/main/minisign2.pub>
- <https://codeberg.org/rizitis/my_minisign2_pub_key/raw/branch/main/minisign2.pub>

### الانتقال من حزمة إلى أخرى

تبقى إعداداتك في `/etc/slacker/` كما هي؛ يستبدل `upgradepkg` حزمة بأخرى.

من `slacker` إلى `slacker-cli` و`slacker-gui`:

```sh
upgradepkg slacker%slacker-cli-VERSION-ARCH-BUILD_FRG.txz
installpkg slacker-gui-VERSION-ARCH-BUILD_FRG.txz      # فقط إن أردت النافذة
```

من `slacker-cli` (و`slacker-gui`) عودةً إلى `slacker`:

```sh
removepkg slacker-gui                                  # إن كانت مثبّتة
upgradepkg slacker-cli%slacker-VERSION-ARCH-BUILD_FRG.txz
```

## ما تُثبّته الحزم

- **slacker-cli**: الملف التنفيذي `slacker` (`/usr/bin/slacker`)، وصفحة man (`man slacker`)، وملفات الإعداد النصية تحت `/etc/slacker/`، وإكمال الأوامر لـ bash وzsh وfish.
- **slacker-gui**: `/usr/bin/slacker-gui`، ومدخل سطح المكتب الخاص به، والأيقونات، وسياسة polkit التي يستخدمها لتنفيذ التغييرات بصلاحيات root.
- **slacker**: كل ما في slacker-cli وslacker-gui أعلاه.
- **slacker-flatpak**: `/usr/bin/slacker-flatpak`، ومدخل سطح المكتب الخاص به، والأيقونات، وصفحة man الخاصة به (`man slacker-flatpak`).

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
