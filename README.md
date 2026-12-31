<div dir="rtl" align="center">

# تعريب Scritchy Scratchy — سكريتشي سكراتشي

تعريب عربي كامل لِـ **Scritchy Scratchy** (Steam AppID 3948120): القوائم والإعدادات والأزرار والرسائل والقوائم المنبثقة بالعربية، مع تشكيل عربي وترتيب بصري (RTL) داخل واجهة اللعبة.

![الإصدار](https://img.shields.io/badge/version-v1.0.1-2ea44f?style=flat-square)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.0.1**](https://github.com/yumorgan34-netizen/Scritchy-Scratchy-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Scritchy-Scratchy-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Scritchy-Scratchy-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

**Scritchy Scratchy** لعبة كشط بطاقات تدريجية ممتعة على محرك Unity 6 (IL2CPP). يعرّب هذا المشروع **1,671 نصًا قابلًا للترجمة بنسبة 100%** إلى العربية: القوائم الرئيسية، الإعدادات، الأزرار، القوائم المنبثقة، الإنجازات، ورسائل اللعب.

| | |
|---|---|
| **اللعبة** | Scritchy Scratchy |
| **المعرّف على Steam** | [3948120](https://store.steampowered.com/app/3948120) |
| **المنصة** | Steam · Windows |
| **المحرك** | Unity 6000.0.83f1 (IL2CPP) |
| **الإصدار** | v1.0.1 — 2026-12-31 |
| **"نصوص معرّبة"** | 1,671 من 1,671 نصًا قابلًا للترجمة (1,755 إجمالي الوحدات؛ 765 مدخلًا متحققًا في حزمة Unity Localization) |
| **حجم حزمة التعريب** | 39.2 م.ب (41,111,542 بايت) |
| **حجم حزمة التوزيع** | 75.7 م.ب (79,399,970 بايت) |
| **صيغة التوزيع** | لانشر مستقل `ScritchyScratchyArabic.exe` + حزمة ZIP |

## ما الذي يشمله

- القوائم الرئيسية والإعدادات والأزرار والقوائم المنبثقة والإنجازات ورسائل اللعب.
- **جداول الترجمة داخل أصول اللعبة:** تعريب جدول Unity Localization في حزمة Addressables (`localization-string-tables-english(en)_assets_all.bundle`) وتحديث `catalog.bin` ليتوافق مع الحزمة المعدّلة.
- **إصلاح عرض النص العربي في TMP (v1.0.1):** ملحق `TMLArabicIL2CPP.dll` إصدار **0.2.1** (41,472 بايت) يعيّن `font` و`fontSharedMaterial` معًا حتى لا يبقى أطلس الخط اللاتيني القديم، فتظهر النصوص العربية بخط **Tahoma** المرفق (`tml_arabic.ttf` 919,260 بايت) متصلة بلا مربعات أو مثلثات، مع خريطة TSV (`tml_arabic.tsv` 119,913 بايت) وBepInEx 5 وHarmonyX للتشكيل والترتيب البصري والالتفاف.
- **لانشر عربي جديد مستقل:** يكتشف نسخة Steam تلقائيًا، يتحقق من ملفات الحزمة، يأخذ نسخة احتياطية، يثبّت التعريب، ويزيله بضغطة.
- لا يلمس ملفات الحفظ أو تقدم اللاعب، ولا يحتاج Python ولا اتصالًا بالإنترنت.

## قبل التثبيت

- نسخة أصلية من **Scritchy Scratchy** على Steam (رقم اللعبة 3948120) — Windows، النسخة المختبرة 1.2.98d.
- إغلاق اللعبة تمامًا قبل التثبيت أو الإزالة.
- ملفات اللعبة الأصلية يجب أن تكون غير معدّلة. إن جرّبت تعريبًا قديمًا فأزله أولًا.

## التثبيت

1. نزّل الحزمة `Scritchy_Scratchy_ar_v1.0.1.zip` وفك ضغطها في مجلد فارغ.
2. شغّل `ScritchyScratchyArabic.exe`.
3. تأكّد من مجلد اللعبة (يُكتشف تلقائيًا من Steam عادةً)، وإن لم يظهر اضغط **«استعراض»**.
4. اضغط **«ثبّت التعريب»**، ثم افتح اللعبة واستمتع بالعربية.

### بديل بسطر الأوامر

```bat
ScritchyScratchyArabic.exe --check     --game "مسار مجلد اللعبة"
ScritchyScratchyArabic.exe --install   --game "مسار مجلد اللعبة"
ScritchyScratchyArabic.exe --uninstall --game "مسار مجلد اللعبة"
```

## الإزالة والاستعادة

- من اللانشر: اضغط **«أزل التعريب»** — يعيد اللعبة إلى حالتها الأصلية من النسخة الاحتياطية.
- أو Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

## التحقق من الحزمة

```bat
certutil -hashfile Scritchy_Scratchy_ar_v1.0.1.zip SHA256
```

البصمة في `SHA256SUMS.txt`: `476219c0446d43e727cad1513da8b8769fc5b5594fc82f3a7b8405facf381b6c`

## ملاحظات

- أغلق اللعبة تمامًا قبل التثبيت أو الإزالة.
- بعد أي تحديث للعبة من Steam قد تتغيّر ملفاتها؛ أعد تثبيت الحزمة أو حدّثها عند الحاجة.
- اللانشر لا يحتاج Python ولا اتصالًا بالإنترنت، ولا يرسل أي بيانات.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.

## الحقوق

- **اللعبة:** Scritchy Scratchy — جميع الحقوق لأصحابها ومطوّريها وناشريها (Lunch Money Games).
- **التعريب والقناة:** The Missing Level — ألعبني بالعربي.
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.

التفاصيل الكاملة في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for **Scritchy Scratchy** (Steam AppID 3948120, Windows, Unity 6000.0.83f1 IL2CPP): main menu, settings, buttons, popups, achievements and gameplay messages — 1,671 of 1,671 translatable strings (100%; 1,755 total units, 765 verified entries in the Unity Localization bundle) plus updated `catalog.bin`. The patch modifies 2 Unity asset files and ships 233 added files: BepInEx 5, the Unity 6 runtime plugin `TMLArabicIL2CPP.dll` v0.2.1 (41,472 bytes, SHA-256 `F6E3A5FA…07AC16`) which assigns both `font` and `fontSharedMaterial` to fix TMP Arabic rendering boxes, a TSV map (`tml_arabic.tsv`, 119,913 bytes), and the bundled Tahoma font (`tml_arabic.ttf`, 919,260 bytes) for Arabic shaping, RTL visual ordering and wrapping. A new standalone Arabic launcher (`ScritchyScratchyArabic.exe`) detects the Steam install, backs up, installs, verifies and removes the patch. No save files are touched; no Python or network connection is required. Unofficial fan localization by The Missing Level. All game assets and names belong to their owners.
