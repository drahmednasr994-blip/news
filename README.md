# موجز — موقع أخبار وراديو مباشر

موقع عربي بملف HTML واحد، جاهز للنشر على GitHub Pages. ما يحتاجش تثبيت برامج أو build.

## رفعه على GitHub

1. فك ضغط الملف على جهازك.
2. افتح المستودع بتاعك على GitHub.
3. ارفع `index.html` و`.nojekyll` (وممكن كمان `README.md`) للمجلد الرئيسي للمستودع، واعمل Commit.
4. من المستودع افتح **Settings → Pages**.
5. تحت **Build and deployment** اختار **Deploy from a branch**.
6. اختار الفرع `main` والمجلد `/(root)` وبعدها اضغط **Save**.
7. استنى شوية، هتلاقي رابط الموقع ظاهر في نفس صفحة Pages.

## بديل باستخدام Git من جهازك

بعد فك الضغط، افتح الطرفية داخل المجلد ونفّذ (بدّل الرابط برابط مستودعك):

```bash
git init
git add index.html README.md .nojekyll
git commit -m "Add Mogaz news and radio site"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

بعدها فعّل GitHub Pages من **Settings → Pages** زي الخطوات فوق.

## ملاحظات

- بث القنوات والراديو والعناوين محتاجين اتصال إنترنت.
- القنوات بتشغّل بثها الرسمي أو رابطها الرسمي؛ وممكن التضمين يتمنع من بعض الناشرين أو تختلف الإتاحة حسب البلد.
- لو مشغل قناة ما ظهرش، استخدم زر فتح البث الرسمي.
- تحميل الأخبار بيعتمد على RSS وخدمة وسيطة؛ لو ما اشتغلش، جرّب تحديث الصفحة أو افتح مصدر الأخبار مباشرة.
