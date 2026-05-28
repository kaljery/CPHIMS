# منصة محاكاة الاختبارات — Offline PWA
**الإصدار:** 1.1.0 | **آخر تحديث:** مايو 2026

---

## التشغيل المحلي

```bash
cd exam-platform
python -m http.server 8080
```

ثم افتح: **http://localhost:8080**

> ⚠️ فتح `index.html` مباشرة من المجلد يعمل جزئياً فقط. Service Worker وPWA يحتاجان `localhost` أو `https`.

---

## ما يُميّز هذه النسخة (v1.1.0)

| الميزة | التفاصيل |
|--------|----------|
| **فصل الأسئلة** | ملف JSON منفصل تماماً — لا أسئلة داخل الكود |
| **IndexedDB** | 7 object stores: questions, attempts, answers, settings, eventLog, syncQueue, questionPacks |
| **حفظ تلقائي** | كل إجابة تُحفظ فور التغيير |
| **استعادة المحاولة** | بعد إغلاق المتصفح أو انقطاع الكهرباء |
| **زر السابق** | موجود في جميع أنواع الاختبارات |
| **أنواع الأسئلة** | single_choice · multiple_choice · true_false · matching |
| **التصحيح الدقيق** | Strict للأسئلة متعددة الإجابات — أي خيار زائد = صفر |
| **الشرح العربي** | يظهر بعد التصحيح مع سبب خطأ كل خيار |
| **لوحة النتائج** | أداء حسب Topic وحسب الصعوبة |
| **Dark/Light Mode** | قابل للتبديل في أي وقت |
| **تكبير/تصغير الخط** | A+ / A− |
| **RTL كامل** | `dir="rtl"` على مستوى HTML |
| **PWA** | manifest + Service Worker — قابل للتثبيت |
| **تصدير البيانات** | تصدير التقدم والنتائج بصيغة JSON |

---

## الإصلاحات في v1.1.0

1. **topicPerformance كانت فارغة دائماً** — computeHistoricalStats تحسب الأداء التاريخي الفعلي الآن
2. **Pagination لجدول المراجعة** — 50 سؤال/صفحة بدل جدول ضخم دفعةً واحدة
3. **Timer عند استعادة المحاولة** — يُخصم الوقت المنقضي من remainingSeconds المحفوظ لا من startedAt
4. **whyOthersWrong يُعرض في الشرح** — يشرح سبب خطأ كل خيار بالعربية
5. **شاشة تحميل أثناء seeding** — لا صفحة فارغة عند أول تشغيل
6. **Modal احترافي بدل confirm()** — تصميم متناسق مع الواجهة ولا يتوقف Timer
7. **normalizeCategory** — category يُقبل كـ string أو object بدون أخطاء
8. **bulkPut بـ chunking** — تجنب timeout في transactions عند بنوك الأسئلة الكبيرة
9. **isCorrect لا يُحسب في وضع الاختبار قبل التسليم** — منع رؤية الإجابات مسبقاً عبر IndexedDB
10. **CSS كامل** — styles لـ Modal, wrongReasons, pagination, rowCorrect/rowWrong, تحسينات responsive

---

## بنية الملفات

```
exam-platform/
├── index.html                        ← صفحة HTML الوحيدة
├── manifest.webmanifest              ← PWA manifest
├── service-worker.js                 ← Offline cache
├── assets/styles.css                 ← كل CSS في ملف واحد
├── src/
│   ├── app.js                        ← المنطق الكامل للتطبيق
│   ├── db.js                         ← IndexedDB wrapper
│   ├── scoring.js                    ← منطق التصحيح
│   └── schema.js                     ← validation + normalizeCategory
├── data/
│   └── question-bank.cphims.v1.json  ← 723 سؤال CPHIMS
├── icons/                            ← أيقونات PWA
├── docs/
│   ├── DATA_AUDIT.md                 ← تقرير بيانات المصدر
│   ├── DATA_AUDIT.json
│   ├── TEST_PLAN.md
│   └── ACCEPTANCE_CRITERIA.md
└── tools/
    └── validate_pack.mjs             ← أداة التحقق من بنك الأسئلة
```

---

## إضافة بنك أسئلة جديد

يجب أن يتبع ملف JSON هذا الهيكل:

```json
{
  "packId": "my-pack-v1",
  "name": "اسم البنك",
  "version": "1.0.0",
  "questions": [
    {
      "id": "Q-0001",
      "type": "single_choice",
      "prompt": { "en": "Question text", "ar": "نص السؤال" },
      "options": [
        { "id": "A", "text": "Option A" },
        { "id": "B", "text": "Option B" }
      ],
      "correctAnswer": ["A"],
      "explanation": { "ar": "الشرح بالعربية", "en": "English explanation" },
      "topic": "General",
      "difficulty": "medium",
      "scoring": { "points": 1, "partialCredit": false, "penalizeExtraWrongOptions": true }
    }
  ]
}
```

**أنواع الأسئلة المدعومة:**
- `single_choice` — radio button، إجابة واحدة
- `multiple_choice` — checkboxes، أكثر من إجابة
- `true_false` — radio button، A=True / B=False
- `matching` — يحتاج: `leftItems[]`, `rightItems[]`, `correctPairs{}`

**للتحقق من ملف JSON قبل الاستيراد:**
```bash
node tools/validate_pack.mjs data/your-pack.json
```

---

## ملاحظة أمنية (Offline)

الحماية في Offline لا يمكن أن تكون 100% مضمونة — كل شيء على جهاز المستخدم.
المنصة تُطبّق:
- تخزين الإجابات في IndexedDB (لا في HTML)
- عدم حساب isCorrect في وضع الاختبار حتى التسليم
- تسجيل أحداث الخروج من الشاشة (visibility_lost)
- تحذير beforeunload عند محاولة الخروج أثناء الاختبار

---

## الأداء

| الحجم | الوقت المتوقع |
|-------|--------------|
| 723 سؤال (الحالي) | < 2 ثانية seeding |
| 2000 سؤال | 3–5 ثوانٍ |
| 5000 سؤال | 8–12 ثانية (chunked bulkPut) |

---

## نقاط يجب مراجعتها قبل الإطلاق

- [ ] **Q-0065**: معرّف كـ `multiple_choice` لكن إجابته واحدة فقط — يحتاج مراجعة المحتوى
- [ ] **96 رقم سؤال مكرر**: حقل `number` مكرر (لا تأثير وظيفي، الـ `id` فريد)
- [ ] **prompt.ar فارغ**: جميع الأسئلة إنجليزية — مقبول لـ CPHIMS لكن يحتاج قرار
- [ ] **جميع الأسئلة difficulty="medium"**: تصنيف الصعوبة يحتاج مراجعة يدوية
