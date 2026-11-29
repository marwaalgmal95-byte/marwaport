# طريقة إضافة أعمالك إلى البورتفوليو

الموقع يعمل بـ HTML وCSS فقط، لذلك إضافة مشروع جديد تتم بتكرار بطاقة مشروع وتعديل بياناتها. لا تحتاجين إلى JavaScript أو React.

تمت إضافة العملين الحاليين إلى `index.html` و`projects.html`:

- [Restaurant website demo](https://css-nu-opal.vercel.app/)
- [First demo website](https://firstdemo-48qsv4i79-marwa-99c0.vercel.app/)

إذا ظهر الرابط الثاني على صفحة تسجيل دخول Vercel، فهذا يعني أن المشروع غير متاح للعامة بعد أو يحتاج صلاحية وصول.

## 1. أضيفي صورة المشروع

ضعي صورة Screenshot داخل:

```text
assets/images/
```

مثال:

```text
assets/images/landing-page.jpg
```

يفضل أن تكون الصورة بصيغة JPG أو PNG وبعرض مناسب للبطاقة.

## 2. افتحي `projects.html`

ابحثي عن أي عنصر يبدأ بهذا الشكل:

```html
<article class="project-card">
```

انسخي بطاقة كاملة والصقيها بعدها داخل عنصر `.project-grid`.

## 3. عدّلي بيانات البطاقة

غيّري رقم المشروع، الاسم، الوصف، والتقنيات:

```html
<article class="project-card">
  <div class="project-visual">
    <img class="project-screenshot" src="assets/images/landing-page.jpg" alt="Screenshot of the landing page project">
  </div>
  <div class="project-info">
    <span class="project-number">04 / LANDING PAGE</span>
    <h3>اسم المشروع الحقيقي</h3>
    <p>اكتبي هنا وصفًا قصيرًا لما بنيته والمشكلة التي يحلها.</p>
    <ul class="tech-list" aria-label="Technologies used">
      <li>HTML5</li>
      <li>CSS3</li>
      <li>Responsive Design</li>
    </ul>
    <a class="text-link project-link" href="project-details.html">View project details</a>
  </div>
</article>
```

## 4. أضيفي رابط المشروع الحقيقي

إذا كان المشروع منشورًا، استبدلي رابط التفاصيل بالرابط الحقيقي، مثل:

```html
<a class="text-link project-link" href="https://example.com" target="_blank" rel="noreferrer">Open live project</a>
```

يمكنك أيضًا استخدام رابط GitHub بنفس الطريقة.

## 5. حدّثي صفحة التفاصيل

افتحي `project-details.html` واكتبي معلومات المشروع الحقيقي في الأقسام التالية:

- Project overview
- Project goals
- HTML structure
- CSS implementation
- Responsive design approach
- Challenges and solutions
- Project screenshots

احرصي على كتابة ما تم تنفيذه فعلًا فقط، وعدم إضافة خبرة أو نتائج غير مؤكدة.

## 6. لإضافة صورة داخل صفحة التفاصيل

ضعي الصورة داخل `assets/images/` ثم استبدلي العنصر التجريدي بهذا الشكل:

```html
<img class="detail-screenshot" src="assets/images/landing-page-desktop.jpg" alt="Desktop screenshot of the project">
```

بعد التعديل، احفظي الملفات وافتحي `index.html` أو Preview لرؤية النتيجة.
