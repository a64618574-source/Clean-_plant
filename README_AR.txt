حزمة بناء تطبيق أندرويد (APK) للعبة: نظّف الكوكب!
====================================================

محتويات الحزمة:
1) www/index.html            -> ملف اللعبة الكامل (يعمل بدون إنترنت)
2) capacitor.config.json     -> إعدادات تطبيق الأندرويد (الاسم + المعرّف)
3) package.json              -> تعريف حزم Capacitor
4) .github/workflows/build-apk.yml -> ملف بناء تلقائي للـ APK على السحابة مجاناً عبر GitHub Actions

أسهل طريقة لاستخراج APK مجاناً بدون تثبيت Android Studio:
1. أنشئ مستودعاً (Repository) جديداً على GitHub.
2. ارفع جميع ملفات هذا المجلد (بما فيها مجلد .github المخفي).
3. ادخل إلى تبويب Actions في GitHub -> Build Android APK -> Run workflow.
4. بعد دقيقتين ستجد ملف clean-the-planet-apk جاهزاً للتحميل وتثبيته على هاتفك!

الطريقة المحلية (باستخدام Android Studio على الكمبيوتر):
1. npm install
2. npx cap add android
3. npx cap sync android
4. npx cap open android
5. Build -> Build Bundle(s) / APK(s) -> Build APK(s)
