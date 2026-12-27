حزمة بناء تطبيق أندرويد (APK) للعبة: نظّف الكوكب!
====================================================

محتويات الحزمة:
1) www/index.html            -> ملف اللعبة الكامل (يعمل بدون إنترنت)
2) capacitor.config.json     -> إعدادات تطبيق الأندرويد (الاسم + المعرّف)
3) package.json              -> تعريف حزم Capacitor
4) .github/workflows/build-apk.yml -> ملف بناء تلقائي للـ APK على السحابة مجاناً عبر GitHub Actions

بعد رفع ملفات المشروع:
1. افتح تبويب Actions في GitHub.
2. اختر Build Android APK ثم Run workflow.
3. بعد انتهاء البناء، نزّل artifact باسم clean-the-planet-apk.
