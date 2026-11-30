[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.it) · [RU](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.ru) · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.zh) · **AR** · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.de)

<div dir="rtl">

# المستودعات والأولوية

هذه هي الفكرة التي تُعرِّف slacker، وما يُميّزه عن أداة مرايا بسيطة: **كل مستودعٍ
يعيش في نموذجٍ واحدٍ مرتَّبٍ حسب الأولوية، والأولوية لا تُنتهَك بصمتٍ أبدًا.**

---

## قاعدة الأولوية

حين يُقدِّم اسمَ الحزمة نفسه عدّةُ مستودعات، يفوز الذي من المستودع **الأعلى أولوية**.
والأهم:

> الحزمة المثبَّتة **لا** تُنقَل أبدًا بصمتٍ إلى مستودعٍ آخر، و**لا** يُخفَّض
> إصدارها أبدًا. ولا يُقترَح مرشَّحٌ إلا من مستودعٍ ذي أولويةٍ **أعلى أو مساوية**.
> والاستثناء الوحيد هو `repo:name` صريح.

لذا فإن منح مستودعٍ أولويةً عاليةً متمايزةً **يقفل** حزمه: لا يستطيع أيُّ شيءٍ من
مستودعٍ أدنى أن يستبدلها، ولو برقم إصدارٍ أحدث.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#161b22','primaryBorderColor':'#1f6feb','primaryTextColor':'#e6edf3','lineColor':'#6e7781','fontFamily':'monospace'}}}%%
flowchart TB
  I["حزمة مثبَّتة<br/>(الـ build tag = مصدرها)"] --> D{"أولوية المستودع المرشَّح<br/>مقابل المصدر المثبَّت"}
  D -->|أعلى أو مساوية| U["يجوز ترقية / استبدال"]
  D -->|أدنى| K["تُبقى - لا يُخفَّض إصدارها أبدًا<br/>لا تُنقَل أبدًا"]
  PIN["repo:name"] -. "يفرض مستودعًا,<br/>متجاوزًا الأولوية" .-> U
  classDef grey fill:#0d1117,stroke:#6e7781,color:#8b949e;
  classDef blue fill:#0d1117,stroke:#1f6feb,color:#e6edf3;
  classDef green fill:#0d1117,stroke:#2ea043,color:#e6edf3;
  class I,PIN grey
  class D blue
  class U green
  class K grey
```

كيف يعرف slacker «مصدر» حزمةٍ مثبَّتةٍ دون قاعدة بيانات؟ من **الـ build tag**
الخاص بها — حقل build منقوصًا منه الأرقام الأولى (`1_SBo` → `_SBo`، `7cf` → `cf`،
‏`1` → رسمي). سطرُ tag-priority من المستخدم، أو المستودع الثنائي الأعلى أولويةً
الذي يُقدِّم ذلك الوسم (`cf` → conraid، `alien` → alienbob، يُكتشَف تلقائيًّا)، هو
ما يُقرِّر الأولوية التي تنتمي إليها.

---

## ملف `repos`

```
# priority  name        url|mirror|mirror/<subpath>                          [flags]
100         slackware   mirror                                                official
200         patches     mirror/patches                                        subtree immutable
90          extras      mirror/extra                                          subtree immutable
85          testing     mirror/testing                                        subtree immutable
80          conraid     https://slackers.it/repository/slackware64-current    immutable
60          alienbob    https://slackware.nl/people/alien/sbrepos/current/x86_64
# أسطر tag-priority (يجوز أن تتشارك أولوية واحدة):
100         SBo         _SBo
100         local       _rtz
```

### حقل URL

| الصيغة | المعنى |
|---|---|
| رابطٌ حرفي | ‏`https://` أو `http://` أو `file://` (الأخير لنسخةٍ محلية / NFS / وسيطٍ مُركَّب — ثلاث شَرَطاتٍ مائلة للمسار المطلق) |
| `mirror` | السطر المُفعَّل من `mirrors`، كما هو — استخدمه للمستودع الرسمي |
| `mirror/<مسار-فرعي>` | المرآة المُفعَّلة مع إلحاق مسارٍ فرعي (`mirror/extra`، `mirror/testing`، `mirror/patches`) — شجرةٌ فرعيةٌ تتبع المرآة التي اخترتها |

يشير الرابط إلى **جذر** المستودع الذي يحوي `PACKAGES.TXT`؛ وللمرايا الرسمية، يقع
‏`MANIFEST.bz2` في مجلَّدٍ فرعيٍّ حسب المعمارية يجده slacker تلقائيًّا.

### الأعلام

| العلم | ما يفعله |
|---|---|
| `official` | يُعلِّم المستودع المتتبَّع: فهو يُغذّي `show-changelog` وهو الافتراضي لـ `install-new`. **يبقى موضعه بالأولوية فقط** — فالمستودع الرسمي يمكن أن يقع في أيِّ مكان. |
| `immutable` | كل حزمةٍ تُنسَب إلى هذا المستودع تبقى خارج `clean-system`. استخدمه لما تُبقيه مثبَّتًا من `extra`/`testing`/`patches`، بدل إدراج كلٍّ منها في القائمة السوداء. |
| `subtree` | هذا الرابط شجرةٌ فرعيةٌ من توزيعة Slackware (`extra`، `patches`، `testing`، `pasture`). يُدرِج `PACKAGES.TXT` الخاص بها مواقع نسبيّةً إلى **جذر** التوزيعة، فتُجلَب الحزم و`GPG-KEY` من الرابط الأب (الجذر) بينما تأتي البيانات الوصفية من الرابط نفسه. **وبدونه، تُعطي هذه الحزم 404 مع جزء مسارٍ مكرَّر.** ويجب أن تحمل الأشجار الفرعية الأربع هذا العلم دائمًا. |
| `verify=...` | تجاوزُ التحقُّق لكل مستودع (انظر [[Security]]). |
| `key=...` | بصمة مفتاح GPG الرئيسي للمستودع (40 محرفًا سداسيًّا عشريًّا، بلا مسافات؛ وعدّة بصماتٍ تُفصَل بفواصل)، كما يُعطيها ناشره. يُقارَن المفتاح الذي يُقدِّمه المستودع بها **قبل** تثبيته وفي كل `update`؛ والمفتاح غير المطابق يُجمِّد المستودع، والمفتاح الجديد الذي يُسمّيه `key=` يحلّ محلّ التثبيت القديم. وبدونه يُثبَّت المفتاح عند أول اتصال. انظر [[Security]]. |

> **‏`mirror/extra` + `subtree` زوجٌ متلازم.** يحلُّ `mirror/extra` الرابط؛
> ويُصحِّح `subtree` كيفية جلب الحزم والمفتاح منه.

---

## التثبيت (pinning) والمحدِّدات

قد يكون **PATTERN** في سطر الأوامر:

| الصيغة | يُطابِق |
|---|---|
| `firefox` | اسم حزمةٍ مضبوطًا تمامًا |
| `python` | **سلسلةً جزئيّة** من الاسم — كل `python-*` |
| `kde` | **سلسلة** Slackware (`a`، `ap`، `d`، `k`، `kde`، `l`، `n`، `t`، `x`، `xap`، `xfce`، `y`، …) — تلك السلسلة فقط، وليس السلاسل الجزئية أبدًا |
| `repo:name` | **pin** — يفرض مستودعًا بصرف النظر عن الأولوية (مثل `alienbob:vlc`) |
| `@repo` | **محدِّد مجموعة** — كل حزمةٍ في ذلك المستودع (`install @gnome`، `remove @gnome`) |
| `@_tag` | كل حزمةٍ تحمل وسم البناء ذاك (`remove @_SBo`) |

> الـ `@` إلزامي، كي لا تُؤخَذ كلمةٌ مجرَّدةٌ على أنها مستودع. ويُعطي `@repo`/`@_tag`
> المجهول اقتراح «did you mean» ويُدرِج المستودعات والأوسمة المتاحة. وعلى العكس، فإن
> كلمةً مجرَّدةً تُسمِّي **مستودعًا** لا حزمة (`download fontforge ponce` — نقطتان
> منسيّتان) لا يُردُّ عليها بأقرب اسم حزمة: يقول slacker إنه مستودع ويُعطي الصيغتين
> معًا، `ponce:<package>` و`@ponce`.

> **لا تخلِط اسم حزمةٍ مجرَّدًا مع `@repo` في أمرٍ واحد.** فـ `install vlc @alienbob`
> يُقرأ «vlc **وكل** حزمةٍ في alienbob»، وهو ما لا يكاد يكون المقصود — يرفضه slacker
> ويُشير إلى `alienbob:vlc`. أما كلُّ صيغةٍ وحدها فلا تتأثّر: `@repo` ما يزال يأخذ
> مستودعًا كاملًا، وعدّة `@repo` تجتمع، ويجوز أن يقف تثبيت `repo:name` إلى جانب
> `@repo` لأنه يُسمِّي مستودعه أصلًا ولا يتوسّع.

> **أيُّ مُعامِلٍ لا يُطابِق شيئًا يُلغي الأمر بأكمله.** فـ `install` و`upgrade`
> و`reinstall` و`remove` و`download` تعمل على كل مُعامِلاتها أو لا تعمل على أيٍّ
> منها: إن لم يُطابِق أحدها شيئًا، لا يحدث شيء ويُذكَر المُعامِل باسمه. و`-y` لا
> يتجاوز ذلك.

حين يُطابِق نمطٌ أكثر من حزمة، تُظهِر `install`/`upgrade`/`reinstall`/`remove`
قائمةً مرقَّمة — Enter للكل، أرقام/نطاقات مثل `1 3 5` أو `2-4`، و`n` للإلغاء.

> **لا محرف بدلٍ `*`** للاختيار في سطر الأوامر. فالـ `*` غير المُقتبَس تُوسِّعه
> *الصدفة (shell)* لديك إلى أسماء ملفّات المجلَّد الحالي قبل تشغيل slacker (لا يرى
> slacker الـ `*` أبدًا ولا يقرأ مجلَّدك)؛ وإن أنتج ذلك سيلًا من وسائط ليست حزمًا،
> يُدرِك slacker ذلك و**يرفض الأمر دون تغيير أيِّ شيء**. اقتبس نمطًا حرفيًّا، أو
> استخدم `@repo` لمستودعٍ كامل. (و[[Blacklist]] هي الموضع الوحيد الذي تكون فيه
> الأنماط *فعلًا* glob/regex.)

---

## إدارة المستودعات من سطر الأوامر

```sh
slacker add-repo  85 ktown https://slackware.nl/people/alien/ktown/current/x86_64
slacker add-repo  90 extras mirror/extra subtree immutable
slacker del-repo  ktown
slacker pri-repo  95 extras          # إعادة ضبط أولوية مستودعٍ قائم
slacker add-tag   100 SBo _SBo
slacker del-tag   _SBo
slacker list-repos          # الأولوية، verify، الأعلام، أعداد المثبَّت
```

> **هذه الأوامر تأخذ أسماء مستودعاتٍ مجرَّدة، بلا `@`.** فالـ `@` لا يوجد إلا حيث
> تكون الكلمة المجرَّدة اسمَ حزمةٍ لولاه؛ أما `install-new` و`clean-cache`
> و`vet-repo` و`trust-repo` و`distrust-repo` و`del-repo` و`pri-repo` فلا تقبل سوى
> المستودعات، فلا شيء يُميَّز. ويُرفَض `install-new @ponce` مع اقتراح الاسم المجرَّد.

يتحقّق `add-repo` من السطر، ويجلب المستودع و**يفحصه (vets)** بعد التأكيد (انظر
[[Security]]).

يُثبِّت الفحصُ مفتاحَ GPG الخاص بالمستودع ويطبع بصمته مرّةً واحدة: قارِنها بالبصمة التي
يُعطيها الناشر، أو أعطِها مسبقًا عبر `key=`:

```sh
slacker add-repo  60 myrepo https://example.org/slackware64-current key=<fingerprint>
```

ومع `--dry-run` تُظهِر `add-repo` و`del-repo` و`pri-repo` و`add-tag` و`del-tag` ما
كانت ستفعله فقط، ولا تُغيِّر شيئًا.

يُغيِّر `pri-repo PRIORITY NAME` أولوية مستودعٍ تملكه سلفًا. يتحقّق من أن `NAME`
مستودعٌ مُفعَّل (مقترِحًا أقرب تطابقٍ عند خطأٍ مطبعي)، ويرفض `PRIORITY` يحملها مستودعٌ
آخر، مُسمّيًا التعارض كي تختار قيمةً أخرى — إذ يجب أن تبقى الأولويات متمايزة. ولا
يُعاد كتابة إلا أولوية ذلك السطر؛ أما الرابط والأعلام فيبقيان تمامًا كما كانا.

</div>
