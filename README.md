<div align="center" dir="rtl">

<img src="https://i.ibb.co/93Wmpc3z/image.png" alt="Drawing Studio Logo" width="140" />

# 🎨 Drawing Studio (`drawing-studio-`)

**تطبيق رسم أندرويد مبني برمجياً بـ Java وMaterial 3 مع دعم متقدم لـ PDF، وتعديل النصوص، وتصدير متجهي وZIP**

[![Platform](https://img.shields.io/badge/Platform-Android%20(minSdk%2024)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)
[![Language](https://img.shields.io/badge/Language-Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![PDF Engine](https://img.shields.io/badge/PDF-PdfBox--Android%202.0.27.0-FF4B4B?style=for-the-badge)](https://github.com/TomRoush/PdfBox-Android)
[![UI](https://img.shields.io/badge/UI-Material%203%20Programmatic-6750A4?style=for-the-badge)](https://m3.material.io/)

<br/>

[✨ المميزات](#-المميزات-الفعلية-في-الكود) • [📦 التثبيت والمتطلبات](#-التثبيت-والمتطلبات) • [🧩 إعدادات Manifest والموارد](#-إعدادات-manifest-والموارد) • [⚙️ إدارة الذاكرة والتصدير](#-إدارة-الذاكرة-والتصدير)

</div>

---

<div dir="rtl">

## 📖 عن المشروع

**Drawing Studio** هو نشاط أندرويد (`MainActivity`) يُبنى فيه كامل الواجهة برمجياً داخل `onCreate` دون ملفات XML للواجهة. يجمع بين الرسم الحر والأشكال والقص وتدوير العناصر، وبين التعامل المباشر مع ملفات **PDF** والصور عبر `PdfRenderer` و**PdfBox-Android** مع إمكانية استخراج النصوص، تحميل الخطوط الناقصة من Google Fonts، والتصدير المتجهي أو كصور داخل `ZIP`.

---

## ✨ المميزات الفعلية في الكود

| القسم | التفاصيل الموجودة في `MainActivity.java` |
| :--- | :--- |
| **🖌️ أدوات الرسم والتحرير** | `select`، `hand`، `crop`، `pen`، `pencil`، `brush`، `marker`، `callig`، `spray`، `eraser`، `seraser`، `line`، `rect`، `ellipse`، `arrow`، `text`، `retext`، `bucket`، `pick`. |
| **✍️ تعديل نصوص PDF (`ProEdit`)** | استخراج الكلمات والأسطر عبر `WordCollector`، معاينة حيّة مباشرة فوق السطر، ترميم الخلفية (`makePatch`)، دعم `B`/`I` والمحاذاة والالتفاف، ومحاولة مطابقة الخط (المضمّن في الملف ← Google Fonts ← بديل النظام). |
| **📄 عرض وتنقل مستمر** | `DrawView` يعرض الصفحات عمودياً بعرض موحد (`DOCW = 1000f`) مع تكبير بإصبعين، نقرتين للتقريب، ارتداد مطاطي، شريط تنقل سريع على الحافة اليمنى، ووضع ملء الشاشة بإخفاء الشريط السفلي. |
| **📤 التصدير والمشاركة والطباعة** | تصدير `PNG` و`JPG` للصفحة الحالية، `PDF` (صفحة واحدة أو كل الصفحات متجهياً عبر `writeVectorPdf`)، `PDF` مسطّح (`flatAll`)، تصدير الصفحات كصور داخل `ZIP` (`exportZipDialog`)، تحويل `PDF` خارجي إلى `ZIP` صور (`zipPicker`)، مشاركة عبر `FileProvider`، وطباعة عبر `PrintManager`. |
| **🎞️ شاشة بداية متحركة** | `playSplash` تقرأ `res/raw/ic_launcher_round.png` (أو أيقونة التطبيق كبديل) مع حلقات `Ring` وحركة دخول/نبضة/خروج. |

---

## 📦 التثبيت والمتطلبات

الحزمة الافتراضية في الكود هي `com.drawing.studio.abd` (عدّلها لتطابق `applicationId` و`namespace` في مشروعك).

### 1. الاعتماديات (`app/build.gradle`)

```gradle
android {
    compileSdk 34 // أو أحدث حسب بيئتك

    defaultConfig {
        applicationId "com.drawing.studio.abd"
        minSdk 24
        targetSdk 34
    }
}

dependencies {
    implementation 'com.tom-roush:pdfbox-android:2.0.27.0'
    implementation 'com.google.android.material:material:1.11.0'
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'androidx.activity:activity:1.8.2'
}
