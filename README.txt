حزمة مشروع تطبيق الأندرويد (مجمع بنود المياه والصرف)

محتويات الحزمة:
1. package.json - إعدادات حزم Capacitor للأندرويد.
2. capacitor.config.json - إعدادات التطبيق ومعرف الحزمة.
3. www/index.html - واجهة البرنامج الكاملة وبوابة الدخول وتجميع البنود وتصدير الإكسيل.
4. .github/workflows/build-apk.yml - ملف البناء التلقائي لإخراج ملف APK عبر GitHub Actions.

طريقة استخراج ملف APK:
- ارفع محتويات هذا المجلد إلى مستودع على GitHub في الفرع main.
- افتح تبويب Actions وانتظر انتهاء عملية Build Android APK.
- حمّل ملف water-sewage-collector-apk.zip من قسم Artifacts وفك الضغط عنه لتحصل على app-debug.apk.
