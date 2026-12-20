# CLAUDE.md — نوس · NOUS

مرجع سريع للمساعدات الذكية (Claude / Antigravity) لفهم المشروع ومتابعة آخر التعديلات والقرارات.

## المالك والمشروع
- **المؤسس**: أحمد إسماعيل (`AHMED ISMAIL`) — مصمم غرافيك وموشن ومختص بالذكاء الاصطناعي من الموصل.
- **المشروع**: موقع شبكة **نوس (NOUS)** على GitHub Pages (`nous-gate/nous-gate.github.io`).
- **البنية**: موقع ثابت بالكامل (Static HTML/CSS/JS) بدون سيرفر:
  - `assets/js/data.js`: ملف المحتوى والإعدادات الوحيد (`contact`, `branches`, `designers`, `works`, `clients`, `testimonials`, `campaign`, `ataba`, `about`).
  - `index.html`: الواجهة والصفحات (`#home`, `#works`, `#archive`, `#order`, `#join`, `#about`, `#ataba`).
  - `assets/js/app.js`: منطق الخريطة المدارية، الفلاتر، نموذج الطلب، والتنقل.
  - `assets/js/ataba.js`: استوديو عَتَبة الخاص (1080×1350) المقفول برمز SHA-256.
  - `assets/css/nous.css`: التنسيق والثيم.

## الحالة الحالية (Baseline)
- **الفروع**: فرع `graphic` (الغرافيك دزاين / قسم الشكل) مفتوح؛ بقية الفروع (`photo`, `motion`, `eng`) بوضع `قريباً` (`open: false`).
- **بيانات التواصل**: حقول `contact` في `assets/js/data.js` فارغة حالياً.
- **النماذج المؤقتة**: `hideDemo: false` (العناصر المؤقتة `demo: true` ظاهرة).
- **الحملة**: `campaign.revealed: false`، وملف `00` فقط مفتوح (`released: true`).
- **عَتَبة**: `showAtaba: false` (مخفية من الخريطة العامة، وتفتح عبر `#ataba`).

---

## سجل التعديلات والملاحظات (Worklog)

### 2026-12-20
- **تهيئة ملف المزامنة (`CLAUDE.md`)**: إنشاء هذا الملف ليكون نقطة مرجعية مشتركة بين جلسات العمل، بحيث يتم توثيق أي تعديل أو قرار هنا ورفعه مباشرة على فرع `main` في GitHub.
- لم يتم إجراء أي تعديلات على كود الموقع أو `assets/js/data.js` حتى الآن.
