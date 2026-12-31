# ملاحظات الإصدار v1.0.1 — Scritchy Scratchy (تعريب عربي)

- **التاريخ:** 2026-12-31
- **اللعبة:** Scritchy Scratchy — Steam AppID 3948120 — Windows (Unity 6000.0.83f1 (IL2CPP)) — النسخة المختبرة 1.2.98d
- **حزمة التعريب (المضمّنة في اللانشر):** `Scritchy_Scratchy_ar_v1.0.1.zip` — 41,111,542 بايت (39.2 م.ب)
  - SHA-256: `3BAEE45C657A964BEE1F8CF6B6769941BF73A1F4668FCE38929CBC01BCAAD025`
- **حزمة التوزيع المنشورة (لانشر + دليل):** `Scritchy_Scratchy_ar_v1.0.1.zip` — 79,399,970 بايت (75.7 م.ب)
  - SHA-256: `476219C0446D43E727CAD1513DA8B8769FC5B5594FC82F3A7B8405FACF381B6C`
- **اللانشر المستقل:** `ScritchyScratchyArabic.exe` — 80,127,924 بايت
  - SHA-256: `10FBDF705C979C1298592B72496CC0F9D8E3AE1E0625AC437BB67B3D4DB84611`
- **دليل الاستخدام:** `README_AR.txt` — 1,551 بايت
  - SHA-256: `31B44B4BF09DDD3ED7338F8B096F4C47278B148E6AA8249F2BCD679E84FCE97A`

## المحتوى

- **1,671 نصًا معرّبًا بالكامل** من أصل 1,671 نصًا قابلًا للترجمة (1,755 وحدة إجمالًا)؛ QA: 0 أخطاء / 79 تحذيرًا وتغطية 100%.
- **ملفا أصول معدّلان + 233 ملفًا مضافًا:** BepInEx 5، الملحق `TMLArabicIL2CPP.dll` إصدار **0.2.1** (41,472 بايت، SHA-256 `F6E3A5FA666C074665B0278ABBF8784DB13D9266CEA942C249C961D87B07AC16`)، `tml_arabic.tsv` (119,913 بايت، SHA-256 `57DBDC80A7AD67EB12A89AD5B584F63D907EAD7AC5ECFF936A8191166ED8CFD4`)، `tml_arabic.ttf` (Tahoma، 919,260 بايت).
- **الملفان المعدّلان:** `ScritchyScratchy_Data/StreamingAssets/aa/catalog.bin` و`ScritchyScratchy_Data/StreamingAssets/aa/StandaloneWindows64/localization-string-tables-english(en)_assets_all.bundle` (765 مدخلًا عربيًا متحققًا منها).

## أبرز ما في هذا الإصدار (v1.0.1)

- **إصلاح عرض النص العربي (مثلثات/مربعات TMP):** ملحق Unity 6 IL2CPP صار يعيّن `t.fontSharedMaterial = _arabicFont.material` بعد `t.font` (مع Dirty flags وإعادة التثبيت عند إعادة اللعبة تعيين خطها)، فظهرت القائمة الرئيسية والأزرار بخط Tahoma متصلًا بدل مربعات الخط اللاتيني القديم.
- **إعادة بناء اللانشر الجديد:** `ScritchyScratchyArabic.exe` مبني بأحدث مولّد اللانشر القياسي (بطاقات حالة ورأس عربي ودليل README محدّث) ويحمل حزمة v1.0.1 بداخلها الملحق 0.2.1 المصحّح.
- **لانشر عربي مستقل:** يكتشف نسخة Steam تلقائيًا، يتحقق من ملفات الحزمة، يأخذ نسخة احتياطية، يثبّت التعريب، ويزيله بضغطة. لا يحتاج Python ولا اتصالًا بالإنترنت، ولا يلمس ملفات الحفظ.

## التحقق

- **تحقق بصري فعلي للعبة (بدون debug):** القائمة الرئيسية في Scritchy Scratchy تعرض «ابدأ اللعب / التحديات / الإعدادات / خروج من اللعبة / فريق العمل» بخط Tahoma متصلًا بلا مربعات أو مثلثات، واللوج بلا أخطاء ملحق (`TMP font loaded (bundled)` و`heartbeat: font=tmp, applied=4`).
- **اختبار اللانشر الجديد فعليًا على نسخة اختبار بأصول أصلية:** `--check` قبل التثبيت = `original`، ثم `--install` = `installed` (الـDLL المثبّت 41,472 بايت SHA `F6E3A5FA666C0746…`، والحزمة `B44AD06250B17C5A…`)، ثم `--check` = `installed`، ثم `--uninstall` = `uninstalled` (استُعيد `catalog.bin` وbundle ببصمتيهما الأصليتين وحُذف الـDLL).
- اختبارات TML: `test_plugin_autobuild` (9) OK، `test_installed_games` (3) OK.

## التثبيت

1. أغلق اللعبة تمامًا.
2. نزّل `Scritchy_Scratchy_ar_v1.0.1.zip` وفك ضغطه، ثم شغّل `ScritchyScratchyArabic.exe`.
3. تأكّد من مجلد اللعبة (يُكتشف تلقائيًا من Steam عادةً)، ثم اضغط «ثبّت التعريب» وافتح اللعبة.

## الإزالة

- من اللانشر: «أزل التعريب».
- أو Steam ← خصائص اللعبة ← الملفات المثبّتة ← التحقق من سلامة ملفات اللعبة.

## ملاحظات

- التعريب غير رسمي من إنتاج The Missing Level، وجميع حقوق اللعبة لأصحابها (Lunch Money Games).
- يعمل دون Python ودون اتصال بالإنترنت، ولا يلمس ملفات الحفظ.
