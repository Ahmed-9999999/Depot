# 🏺 Depot - Premium E-Commerce Frontend Web Application

A minimalist, highly optimized, and premium **E-Commerce static frontend application** named **Depot**. Engineered to act as a pixel-perfect online storefront for luxury goods, home decor, and pottery art. Built completely utilizing client-side core web technologies, this layout implements an advanced modular multi-file architecture, precise layout matrix grids, dynamic pricing transitions, fixed contextual bars, and structural breakout viewports built specifically for modern retail interfaces.

---

## Project Author

* **AHMED GAMAL** (All Rights Reserved © 2026)

---

## 🚀 Key Frontend & Visual Features

* **Modular Micro-Layouts & Layout Engines:**
  * **Fixed Navigation Hub:** Implements a top-tier sticky navigation banner (`.navbar { position: fixed, width: 100%, z-index: 1 }`) backed with an immediate transition latency scheme to manage item hover states fluidly.
  * **Asymmetric Structural Padding Matrix:** Coordinates universal responsive frame bounds utilizing strict inline calculations (`padding-inline: 7em` shrinking securely to `2em` bounds on tablets) to anchor content blocks into a cohesive visual center.
  * **Dynamic Multi-Column Footers:** Drives the sitemap footer deck utilizing a clean grid container (`grid-template-columns: repeat(4, 1fr)`) that collapses adaptively into two columns or a single column on touch footprints.
* **Intelligent Product Showcase, Single Product Views & Cart Modules:**
  * **Four-Column Product Collection Grid:** Computes card layouts through flexible width formulas (`width: calc((100% - 6em)/4)`) combined with media-responsive contraction bounds down to single-column full-width lines for mobile.
  * **Dual-Column Single Product Screen:** Allocates symmetric workspace grids (`grid-template-columns: repeat(2, 1fr)`) with wide gaps (`gap: 8em`) to seamlessly separate the product asset deck from interactive buying forms.
  * **Asymmetric Gallery Splitting:** Drives the product asset presentation via flexible flex containers, splitting the main showcase image (`width: 75%`) from the vertical thumbnail cluster deck (`width: 25%`).
  * **Sliding Cart Details Deck:** Allocates asymmetric horizontal parameters for cart tables (`width: 65%`) paired with a light contextual billing panel wrapper (`width: 30%, background: #fafafa`).
  * **Bipolar Pricing Overlap Hover Actions:** Introduces a seamless dual-span absolute overflow container inside `.product_card_content_pricing`. On hover, the default price shifts out (`left: 150%`) while the secondary interaction text slides into immediate focus (`left: 50%`).
* **Design Tokens & Elegant Micro-interactions:**
  * **Monochrome Styling Architecture:** Governed by explicit root layout tokens centered around a premium black profile (`--main-color: #000`), clear sheets (`--white-color: #fff`), dim textures (`--gray-color: #999`), and smooth animation speeds (`--transition: 0.4s ease-in-out`).
  * **Interactive Floating Action Elements:** Employs an immediate layout fix for back-to-top trigger components (`.totop { position: fixed, bottom: 5em, right: 1.5em, z-index: 5 }`) rendering high-contrast vector arrows.

---

## 🛠️ Frontend Tech Stack & Typography

* **Core Structure:** Semantic HTML5 E-Commerce DOM Node Layouts.
* **Layout Engine:** CSS3 Custom CSS Properties, Native Flexbox Structuring, Multiple Layout CSS Grids.
* **Typography Foundation:** Powered by the **Catamaran** premium Google Font family (`wght@100..900`) layered with explicit vector text normalization (`line-height: 1.4`) to preserve absolute letter-spacing structure.

---

## 📂 Project Directory Structure

```text
├── css/
│   ├── banner.css                 # Hero viewport banner layout, desktop, and mobile dots pagination
│   ├── cart.css                   # Shopping cart tables, pricing totals, and layout voucher fields
│   ├── footer.css                 # Four-column responsive link grid, dark themes, and social links
│   ├── globalstyle.css            # Base typography initialization, custom resets, and anchor links
│   ├── navbar.css                 # Fixed entry header configuration and tool links
│   ├── product_card.css           # Product grid metrics, overlay badges, and double price hov actions
│   ├── product_section.css        # Interactive tab sorting row and nested hidden flyout filter block
│   ├── reset.css                  # Core CSS box model normalize and global margins wipeout
│   ├── root.css                   # Centralized design tokens and global variable definitions
│   ├── shop.css                   # Collection view breadcrumbs and general layout margins
│   ├── single_product.css         # Asymmetric photo splitting grid and absolute tabs deck layout
│   └── style.css                  # Monolithic entry hub driving sequential multi-file `@import` calls
└── index.html                     # Central structural entry canvas exhibiting home views
```

---

## 📑 Stylesheet Architecture & Reference

The app implements a modular importing template inside `css/style.css` using native CSS `@import` properties to maintain strict layer separation:

```css
@import "./root.css";
@import "./reset.css";
@import "./globalstyle.css";
@import "./navbar.css";
@import "./banner.css";
@import "./product_section.css";
@import "./product_card.css";
@import "./footer.css";
@import "./single_product.css";
@import "./shop.css";
@import "./cart.css";
```

---

## ⚙️ Local Workspace Execution & Initialization

### 1. Prerequisites
No package builders, bundlers, compilers, or npm scripts are required. Runs natively on any modern browser.

### 2. Workspace Setup
```bash
cd Depot_Storefront
```

### 3. Serving the Application Viewport
* **Approach A (Direct Link):** Double-click `index.html` inside your machine file explorer to test instantly.
* **Approach B (Live Server Extension):** Open the project directory inside VS Code, right-click `index.html`, and choose **Open with Live Server**.

---

## 📜 Project Terms & License

* **License Structure:** ISC Standard Code Open Authorization.
* **Project Type:** Client-side Static E-Commerce Frontend Template.

---
---
---


# 🏺 Depot - قالب متجر إلكتروني متكامل للواجهات الأمامية

تطبيق واجهة أمامية استاتيكي (Static Frontend Application) متطور ومصمم بدقة بصرية فائقة تحت اسم **Depot**، صُمم خصيصاً ليعمل كلوحة عرض ومستودع رقمي فاخر لبيع المنتجات المنزلية، الديكورات، والفخاريات. تم بناء وتطوير المشروع بالكامل بالاعتماد على تقنيات الواجهة الأمامية دون أي حزم برمجية خلفية، ويتميز بالاعتماد على نظام استيراد الملفات المنفصلة، وشبكات العرض الهيكلية، وحركات التفاعل السلسة لأسعار المنتجات مع دعم كامل للملاحة الثابتة والتجاوب الشامل مع الهواتف الذكية.

---

## 👤 صاحب المشروع ومطور الواجهة (Author)

* **AHMED GAMAL** (جميع الحقوق محفوظة © 2026)

---

## 🚀 المميزات البصرية والوظيفية للواجهة الأمامية

* **هندسة التوزيع والتنظيم الموديلاري (Layout Engines):**
  * **شريط ملاحة علوي ثابت:** تثبيت شريط التنقل العلوي بالكامل في أعلى الصفحة (`.navbar { position: fixed, width: 100%, z-index: 1 }`) لضمان سهولة التنقل مدعوماً بتأثير شفافية ناعم عند تمرير الفأرة.
  * **منظومة الحواف والهوامش الداخلية المتوازنة:** ضبط توزيع محتوى الحاويات أفقياً عبر قيم حسابية دقيقة (`padding-inline: 7em`) تتقلص تلقائياً إلى مقاس `2em` على الشاشات اللوحية لحصر العناصر بصرياً في المنتصف.
  * **توزيع روابط التذييل (Footer) الشبكي:** تقسيم قوائم روابط أسفل الصفحة عبر حاوية شبكية متطورة (`grid-template-columns: repeat(4, 1fr)`) تلتف عمودياً بالكامل على شاشات الهواتف لسهولة التصفح.
* **معرض المنتجات الذكي، صفحة المنتج الفردي، ونظام سلة المشتريات:**
  * **شبكة عرض المنتجات رباعية الأعمدة:** حساب عرض بطاقة المنتج في المتجر بدقة عبر معادلة الكسر التلقائي (`width: calc((100% - 6em)/4)`) مع مرونة التحول البرمجي السلس إلى عمودين أو عمود واحد حسب حجم جهاز العرض.
  * **التقسيم الثنائي لصفحة المنتج الفردي:** بناء مساحة عمل متوازنة في صفحة المنتج (`grid-template-columns: repeat(2, 1fr)`) بفواصل عريضة جداً (`gap: 8em`) لفصل مساحة استعراض الأصول البصرية عن النماذج التفاعلية للشراء.
  * **تقسيم غير متماثل لمعرض الصور:** تنظيم لقطات السلعة الفردية بربط حاوية العرض الرئيسية الكبرى بنسبة (`75%`) بشريط عمودي فرعي مخصص للمصغرات الجانبية بنسبة (`25%`).
  * **أقسام معالجة الفواتير وحقيبة التسوق:** توزيع المساحات الأفقية داخل صفحة السلة ليعطي حيزاً كبيراً لجدول المشتريات وصورها بنسبة `65%` بالتوازي مع قسم جانبي خفيف مخصص لحساب الفواتير الإجمالية بنسبة `30%`.
  * **تأثير تبديل الأسعار التفاعلي المبتكر:** بناء حاوية مزدوجة للأسعار بداخل `.product_card_content_pricing`. عند تمرير مؤشر الفأرة على كارت المنتج، يتحرك السعر الافتراضي فوراً خارج الحاوية (`left: 150%`) ويتحرك زر الإضافة إلى السلة ليحل محله في المنتصف مباشرة (`left: 50%`).
* **أدوات التنسيق والتأثيرات الحركية الدقيقة (Micro-interactions):**
  * **لوحة الألوان الأحادية الفاخرة:** يعتمد القالب على تفعيل متغيرات الـ CSS من ملف الجذور لتشمل اللون الأسود الملكي الطاغي (`--main-color: #000`)، الأبيض النقي (`--white-color: #fff`)، والرمادي الخفيف للفواصل النحيفة بجانب تأثيرات الحركة الانسيابية المتكاملة.
  * **زر العودة السريعة للأعلى التكيفي:** دمج عنصر ثابت وتفاعلي في زاوية الشاشة (`.totop { position: fixed, bottom: 5em, right: 1.5em, z-index: 5 }`) يظهر أعلى كافة الطبقات لتمكين المستخدم من صعود الصفحة فوراً بضغطة واحدة.

---

## 🛠️ تقنيات الواجهة الأمامية ونظام الخطوط (Frontend Tech Stack)

* **الهيكل البرمجي الأساسي:** بنية عناصر ولغات HTML5 الدلالية المخصصة للمتاجر الإلكترونية وسلال الشراء.
* **محرك التنسيق والتوزيع:** المتغيرات الموديلارية لـ CSS3، توزيعات Flexbox المتوازية، ونظم الـ CSS Grid المتطورة.
* **نظام مقاييس النصوص والقراءة:** تفعيل خط الويب الفاخر **Catamaran** من قوقل بالأوزان الكاملة (`wght@100..900`) مع ضبط حقول العرض والارتفاع (`line-height: 1.4`) لتعزيز الهوية البصرية العصرية للموقع وضمان مقروئية عالية لكافة التفاصيل.

---

## 📂 هيكل ملفات ومجلدات المشروع

```text
├── css/
│   ├── banner.css                 # تنسيق لافتة الهيرو الرئيسية ونظام النقاط التناوبية لسطح المكتب والهواتف
│   ├── cart.css                   # تصميم جداول سلة المشتريات، حساب الإجماليات وحقول قسائم الخصم
│   ├── footer.css                 # شبكة روابط التذييل رباعية الأعمدة، السمات الداكنة وروابط الهوية الاجتماعية
│   ├── globalstyle.css            # إعدادات الخطوط الافتراضية، تصفير هوامش العناصر وتنسيق الروابط العامة
│   ├── navbar.css                 # إعدادات ترويسة الموقع الثابتة وعناصر التحكم وأزرار الدخول والسلة
│   ├── product_card.css           # أبعاد كروت المنتجات، شارات الخصم وحركات تبديل الأسعار التفاعلية
│   ├── product_section.css        # شريط تصنيفات المنتجات التفاعلي وقائمة الفلاتر الجانبية المنسدلة المخفية
│   ├── reset.css                  # تصفير وضبط قيم نماذج الصناديق الافتراضية لكافة المتصفحات
│   ├── root.css                   # ملف الجذور البرمجية ويحتوي على متغيرات التصميم والألوان الأساسية للمتجر
│   ├── shop.css                   # تنسيق مسارات التنقل (Breadcrumbs) لهيكل المتجر وهوامش الحاويات
│   ├── single_product.css         # التقسيم الشبكي لصفحة المنتج الفردي وتوزيع الصور وعلامات التبويب المطلقة
│   └── style.css                  # ملف الربط الشامل الذي يستدعي كافة ملفات التنسيق الموديلارية عبر بروتوكول الـ Import
└── index.html                     # الواجهة الهيكلية الرئيسية للمتجر وتستعرض أقسام معرض الأعمال والمنتجات
```

---

## 📑 معمارية ملفات التنسيق وآلية الاستدعاء

يعتمد مشروع **Depot** على آلية استيراد موديلارية متسلسلة ونظيفة جداً بداخل الملف الأساسي `css/style.css` باستخدام بروتوكول الاستدعاء الناتي `@import` لتجميع ملفات الاستايل كالتالي:

```css
@import "./root.css";
@import "./reset.css";
@import "./globalstyle.css";
@import "./navbar.css";
@import "./banner.css";
@import "./product_section.css";
@import "./product_card.css";
@import "./footer.css";
@import "./single_product.css";
@import "./shop.css";
@import "./cart.css";
```

---

## ⚙️ طريقة التشغيل والإعداد في البيئة المحلية

### 1. المتطلبات الأساسية
المشروع عبارة عن واجهة أمامية استاتيكية نقية ومعرض متجر ثابت (Static Frontend Template). لا يتطلب تثبيت أي حزم برمجية، خوادم محليّة أو بيئات تشغيل مثل Node.js. تحتاج فقط لمتصفح إنترنت حديث ومحدث.

### 2. تهيئة المشروع محلياً
توجه عبر شاشة الـ Terminal أو موجه الأوامر إلى مسار المجلد الرئيسي للمتجر:
```bash
cd Depot_Storefront
```

### 3. تشغيل واستعراض الموقع
* **الطريقة الأولى (التشغيل الفوري):** اذهب إلى مجلد مشروعك عبر مستعرض الملفات بجهازك، واضغط مرتين متتاليتين على ملف `index.html` ليفتح مباشرة على متصفح الإنترنت لديك.
* **الطريقة الثانية (استخدام إضافة Live Server):** افتح المجلد الرئيسي عبر محرر الأكواد Visual Studio Code، ثم اضغط بالزر الأيمن للفأرة على ملف `index.html` واختر **Open with Live Server** ليتم تشغيل المتجر محلياً تحت المسار الافتراضي `http://127.0.0.1:5500`.

---

## 📜 شروط ورخصة المشروع

* **نوع رخصة المشروع:** رخصة ISC البرمجية القياسية المفتوحة للجميع.
* **طبيعة المستند:** قالب متجر إلكتروني مفتوح المصدر للواجهات الأمامية (Open Source Frontend E-Commerce Template).

