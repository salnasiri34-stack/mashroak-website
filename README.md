# موقع مشروعك

موقع عربي (RTL) لمشروع **مشروعك | Mashroak** لتصميم وبناء المواقع: مواقع مطاعم وكافيهات، متاجر إلكترونية، وواجهات مشاريع تخرج وجامعات. السعر حسب المميزات، والنماذج المعروضة تجريبية صريحة وليست أعمال عملاء.

- الطلب عبر واتساب: ‎+966500919401‎
- TikTok: ‏[@satr_38](https://www.tiktok.com/@satr_38)

## بنية المشروع

```
mashroak-website/
├── firebase.json          إعداد الاستضافة وقواعد Firestore
├── firestore.rules        قواعد الأمان
└── public/
    ├── index.html         الصفحة الرئيسية (خدمات، نماذج، طلب عرض سعر)
    ├── admin.html         لوحة الإدارة (طلبات + تحرير محتوى)
    └── firebase-config.js إعداد Firebase (مكان واحد)
```

الموقع يعمل فورًا بدون أي إعداد: نموذج الطلب يفتح واتساب برسالة جاهزة. عند إضافة إعداد Firebase تُحفظ الطلبات في Firestore وتعمل لوحة الإدارة.

## خطوات النشر على Firebase

1. أنشئ مشروعًا في [Firebase Console](https://console.firebase.google.com) (مثال: `mashroak-website`).
2. من إعدادات المشروع ← «تطبيقاتك» أضف **تطبيق ويب**، وانسخ قيم `firebaseConfig`.
3. الصق القيم في `public/firebase-config.js` بدل `null`.
4. فعّل الخدمات:
   - **Firestore Database**: أنشئ قاعدة بيانات (وضع الإنتاج).
   - **Authentication**: فعّل مزود «البريد الإلكتروني/كلمة المرور»، ثم من تبويب Users أنشئ مستخدم الإدارة ببريدك وكلمة مرور قوية.
5. ثبّت أدوات Firebase وسجّل الدخول واربط المشروع:
   ```bash
   npm install -g firebase-tools
   firebase login
   firebase use --add   # اختر مشروعك
   ```
6. انشر الموقع وقواعد الأمان معًا:
   ```bash
   firebase deploy
   ```
   أو الاستضافة فقط: `firebase deploy --only hosting`
   أو القواعد فقط: `firebase deploy --only firestore:rules`
7. افتح رابط الاستضافة الذي يظهر بعد النشر، ولوحة الإدارة على `/admin.html` (أو `/admin`).

## ربط GitHub

```bash
git init
git add .
git commit -m "موقع مشروعك: صفحة رئيسية ولوحة إدارة"
git branch -M main
git remote add origin https://github.com/<اسم-المستخدم>/mashroak-website.git
git push -u origin main
```

> قيم `firebaseConfig` للويب ليست سرية (الأمان الحقيقي في `firestore.rules` وتسجيل دخول الإدارة)، لكن لا ترفع أي كلمات مرور أو مفاتيح خدمة إلى GitHub أبدًا.

للنشر التلقائي عند كل دفع إلى GitHub: من Firebase Console ← Hosting ← «إعداد النشر المستمر» واربط مستودع GitHub، أو شغّل `firebase init hosting:github`.

## كيف تعمل الطلبات والإدارة

- الزائر يعبّي نموذج «اطلب عرض سعر» ويختار المميزات:
  - مع إعداد Firebase: يُحفظ الطلب في مجموعة `orders` بحالة «جديد».
  - بدون إعداد: يفتح واتساب برسالة طلب جاهزة.
- لوحة الإدارة (`/admin.html`) بعد تسجيل الدخول:
  - إحصائيات: كل الطلبات / جديدة / قيد التنفيذ / مكتملة.
  - جدول الطلبات مع تغيير الحالة (جديد، قيد التنفيذ، مكتمل، ملغي) وحذف الطلب.
  - تحرير محتوى الموقع: العنوان الرئيسي، الوصف، رقم الواتساب، والإعلان العلوي — يُحفظ في `settings/site` وتقرأه الصفحة الرئيسية فورًا.
- قواعد الأمان (`firestore.rules`): إنشاء الطلبات متاح للعامة مع التحقق من الحقول، والقراءة والتعديل والحذف للمسجلين فقط، وإعدادات الموقع قراءتها عامة وكتابتها للمسجلين.

## معاينة محلية

```bash
cd public && python3 -m http.server 8080
# افتح http://localhost:8080 و http://localhost:8080/admin.html
```

أو بمحاكي Firebase: `firebase emulators:start`
