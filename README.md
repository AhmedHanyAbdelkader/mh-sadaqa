# موقع صدقة جارية - الأستاذ محمد حسن عبدالمنعم

كل شيء مجاني على خطة Firebase المجانية (Spark) ولا يحتاج بطاقة بنكية.
الموقع نفسه ملفات ثابتة (Hosting)، والعدّاد والذكريات في قاعدة Firestore، والصور تُحفظ مضغوطة داخل القاعدة،
وصور الألبوم والصورة الرئيسية ملفات داخل مجلد photos على الاستضافة نفسها.

## 1) إنشاء المشروع (٥ دقائق)
1. ادخل https://console.firebase.google.com بحساب Google، واضغط Add project، واختر أي اسم (مثال: sadaqa-mohamed). عطّل Google Analytics.
2. من القائمة اليسرى: Build ثم Firestore Database ثم Create database.
   اختر موقعًا قريبًا (europe-west أو eur3) ثم Start in production mode.
3. من Project settings (أيقونة الترس) ثم Your apps ثم أيقونة الويب </> وسجّل تطبيقًا باسم أي شيء.
   سيظهر لك كائن firebaseConfig: انسخ قيمه.
4. افتح index.html وابحث عن `var CFG=` في أول السكربت، وضع القيم مكان PASTE_API_KEY وPROJECT وغيرها.

## 2) الصور
- ضع صورته الرئيسية في مجلد photos باسم main.jpg (يفضّل صورة طولية، عرض ٦٠٠ بكسل أو أكثر).
- لصور الألبوم: ضعها في photos وأضف سطرًا في ALBUM داخل index.html، مثال:
  `var ALBUM=[{src:"photos/1.jpg",cap:"في رحلة العمرة"},{src:"photos/2.jpg",cap:""}];`
- صغّر الصور قبل الرفع (يفضّل أقل من ٣٠٠ كيلوبايت للصورة) ليفتح الموقع بسرعة.

## 3) النشر على الاستضافة المجانية
على جهازك (يلزم Node.js):
```
npm install -g firebase-tools
firebase login
firebase init      # اختر Firestore وHosting، وأبقِ الملفات الموجودة كما هي (لا تستبدل index.html ولا firestore.rules)
firebase deploy
```
عند السؤال عن public directory اكتب نقطة `.` (المجلد الحالي)، وعند السؤال عن single-page app اكتب No.
سيعطيك الأمر رابطًا مثل https://اسم-المشروع.web.app وهذا هو رابط الموقع.
الأمر نفسه ينشر قواعد الأمان (firestore.rules) أيضًا.

بديل بدون سطر أوامر: يمكن رفع المجلد نفسه على Netlify Drop أو Cloudflare Pages أو GitHub Pages، فتبقى قاعدة البيانات على Firebase.
لكن لا بد من نشر ملف firestore.rules من تبويب Rules في Firestore (انسخ محتواه والصقه ثم Publish).

## 4) إدارة المحتوى
- حذف ذكرى غير مناسبة: Firebase Console ثم Firestore ثم مجموعة memories ثم احذف المستند.
  (العدّاد لا ينقص بالحذف، وهذا مقصود لتبقى الأرقام تراكمية.)
- لتصفير الأرقام: عدّل المستند stats/main يدويًا من اللوحة.
- نصيحة: قيّد مفتاح الـ API على نطاق موقعك من Google Cloud Console ثم APIs and Services ثم Credentials.

## حدود الخطة المجانية (تقريبية، راجع صفحة التسعير)
قراءات يومية بالآلاف وكتابات يومية عشرات الآلاف وتخزين ١ جيجابايت، وهذا يكفي موقعًا عائليًا بزيارات كثيرة.
العدّاد يجمّع النقرات ويكتبها كل ثانيتين ونصف تقريبًا لتقليل الكتابات.

## ماذا يحدث قبل ربط Firebase؟
يعمل الموقع بوضع تجريبي: كل شيء محفوظ على جهاز الزائر فقط ويظهر شريط أصفر يوضح ذلك. يختفي الشريط تلقائيًا بعد وضع إعدادات Firebase.
