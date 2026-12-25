# سَجَى – المراجعة الصيفية الممتعة

تطبيق Android أصلي (Java + Android SDK)، وليس موقع ويب أو PWA. يعمل المحتوى الأساسي محلياً دون إنترنت.

## هوية التطبيق
- الاسم: سَجَى – المراجعة الصيفية الممتعة
- الإشراف: الأستاذة تهاني الغماري، مربية الصفوف الأولى بمدارس طيبة الأهلية
- اسم القصص الافتراضي للبنات: سَجَى، وللأولاد: مُحَمَّد
- شعار مدارس طيبة والصورة الخطية المرفقان مدمجان ضمن موارد التطبيق. أيقونة المشغّل مبنية على شعار طيبة.

## بناء APK عبر GitHub (الطريقة الأسهل)
1. نزّل الملف ZIP وفك ضغطه في هاتفك أو حاسوبك.
2. افتح GitHub وأنشئ مستودعاً جديداً باسم `saja-summer-review` واجعله Public أو Private.
3. ارفع **محتويات المجلد** إلى المستودع، وليس ملف ZIP نفسه. تأكد أن `app` و`build.gradle` و`settings.gradle` و`.github` تظهر في جذر المستودع.
4. افتح تبويب **Actions** في المستودع.
5. إذا ظهرت رسالة تفعيل GitHub Actions فاضغط **I understand my workflows, go ahead and enable them**.
6. اختر سير العمل **Build Saja Android APK** ثم اضغط **Run workflow** ثم الزر الأخضر **Run workflow**.
7. انتظر حتى يصبح التنفيذ أخضر (Success)، وافتح نتيجة التنفيذ.
8. في أسفل صفحة التنفيذ ستجد **Artifacts**، اضغط `saja-summer-review-apk` لتنزيل ملف ZIP يحتوي على `app-debug.apk`.
9. فك ضغط الملف الذي نزلته، ثم افتح `app-debug.apk` على هاتف Android واسمح بالتثبيت من هذا المصدر عند طلب النظام.

## البناء محلياً عبر Android Studio
- افتح مجلد المشروع في Android Studio حديث.
- استخدم JDK 17 وAndroid SDK Platform 35 وGradle 8.9 وAndroid Gradle Plugin 8.7.3.
- نفّذ Build > Build Bundle(s) / APK(s) > Build APK(s).
- ملف APK الناتج: `app/build/outputs/apk/debug/app-debug.apk`.

## معلومات تقنية
- Application ID: `ye.taiba.saja`
- Version: `1.0.0` (versionCode 1)
- Minimum Android: 6.0 (API 23)
- Target SDK: 35
