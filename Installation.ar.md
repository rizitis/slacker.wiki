[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Installation) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.zh) · **AR** · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.de)

<div dir="rtl">

# التثبيت

## الطريقة السهلة: الحزمة الثنائية

على Slackware تُثبِّت **الحزمة الثنائية** المبنيّة من SlackBuild. وهي تضع كل شيءٍ
في موضعه نيابةً عنك:

- الملفُّ التنفيذيُّ `slacker` (`/usr/local/sbin/slacker`)،
- صفحة الدليل (`man slacker`)،
- ملفّات الإعداد النصّية الصِّرفة تحت `/etc/slacker/`.

**أنت لا تنسخ أيَّ شيء.** بعد تثبيت الحزمة، الإعداد الوحيد هو تحرير ملفّين — اختيار
مرآةٍ في `mirrors` وضبط أولويات المستودعات في `repos` — ثم تشغيل `slacker status`
(يفحص الإعداد ويُخبرك بما يلي)، و`slacker update gpg`، و`slacker update`. انظر
[[Quick Start]].

> عند الترقيات، تُسلِّم Slackware ملفّات الإعداد المتغيّرة بصيغة `*.new` كي لا
> تُمحى تعديلاتك أبدًا؛ ويساعدك `slacker new-config` على التوفيق بينها.

## البناء من المصدر (للمطوِّرين)

يتطلّب البناء **Rust 1.85.1 أو أحدث** — وهي أدنى نسخة Rust مدعومةٍ *فعليًّا*.
وتأتي Slackware الحالية بـ Rust 1.96، وهو ملائم. (الـ crate نفسه من edition 2021،
لكن اعتماديةً اسمها `clap_lex` مكتوبةٌ بـ edition 2024، وهي ما يضع الحدَّ عند
1.85.1 — لا شيفرة slacker نفسها.)

```sh
cargo build --release
install -m0755 target/release/slacker /usr/sbin/slacker
install -m0644 slacker.8 /usr/man/man8/slacker.8
mkdir -p /etc/slacker/templates
for f in slacker.conf mirrors repos blacklist; do
  install -m0644 examples/etc-slacker/current/$f /etc/slacker/$f
done
```

لا حاجة إلى root للبناء أو لتشغيل مجموعة الاختبارات؛ فقط الأوامر التي تُعدِّل النظام
تحتاج إلى root.

```sh
cargo build
cargo test            # كل الاختبارات تنجح؛ والبناء خالٍ من التحذيرات
```

### الاعتماديات

‏slacker خفيف الاعتماديات عن قصد. الـ crates المباشرة: `clap`، `ureq`، `md-5`،
‏`regex`. وكلُّ ثقيلٍ يُحال إلى الأدوات التي تأتي بها Slackware أصلًا:

- ‏`installpkg` / `upgradepkg` / `removepkg` — لعمليات الحزم الفعلية،
- ‏`gpg` — للتحقُّق من التواقيع،
- ‏`bzip2` — لِـ MANIFEST،
- ‏`sha256sum` — لمجاميع SHA الاختبارية.

يُعالَج TLS داخل العملية بواسطة **rustls** (عبر ميزة `tls` في `ureq`)، فلا اعتمادية
لـ slacker على `libssl`/OpenSSL النظام **البتّة**. وهذا متعمَّد: ملفٌّ تنفيذيٌّ لا
يحتاج إلى `libssl` يظلُّ يعمل على قاعدةٍ أقدم من تلك التي بُني عليها — وهو ما يتيح
لـ slacker المبنيِّ على `-current` أن يقود ترقية توزيعةٍ على جهاز 15.0 (انظر
[[Distribution Upgrade]]).

### ملاحظات التحزيم

إن كنت تبني حزمةً قابلة للتوزيع، فجمِّد إصدارات الاعتماديات أولًا كي يبقى البناء
قابلًا لإعادة الإنتاج. انظر [[Building and Releasing]].

## تأكَّد من أنه يعمل

```sh
slacker --version
slacker status        # فحص سلامة الإعداد بأكمله
```

التالي: [[Quick Start]].

</div>
