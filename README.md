# SCOROO Camera Studio

**v0.3.0 Beta · Windows x64 · العربية / English · Offline**

[تحميل البرنامج مع الدليل · Download ZIP](https://raw.githubusercontent.com/scoroo/SCOROO-Camera-Studio/main/SCOROO_Camera_Studio_v0.3.0_Portable_AR_EN.zip)　|　[دليل الاستخدام · User guide](README.txt)

## صمّم كاميرات الإعادة في أسيتو كورسا

فك الضغط وشغّل `SCOROO_Camera_Studio_0.3.0.exe` واترك النافذة السوداء مفتوحة. تعمل الواجهة محلياً في متصفحك.

1. اضغط **تصفح** واختر مجلد الحلبات أو مجلد حلبة واحدة، ثم تحقق من التخطيط.
2. عدّل مواقع الكاميرات المحفوظة أو أنشئ توزيعاً جديداً. يمكنك اختيار المجموعة الأساسية أو مجموعة مرقّمة مثل `cameras_1.ini`.
3. اعرض الحلبة في وضع **Satellite**، وارسم المسار بالنقر أو قد السيارة الافتراضية. راجع الانتقالات في المحاكاة.
4. استخدم **حفظ مشروع** لتنزيل ملف JSON أو **حفظ في الحلبة** لكتابة ملفات اللعبة. راجع المسارات في نافذة التأكيد.

**جديد في هذا الإصدار** يمكنك حفظ الكاميرات حتى عند غياب خط القيادة. عند استخدام مسار خاص أو مشروع مستورد، يكون إنشاء `ai/fast_lane.ai` مفعّلاً تلقائياً إذا كان الملف مفقوداً. أزل علامة الاختيار لحفظ الكاميرات وحدها. استبدال خط موجود اختياري.

**تنبيه** توليد خط القيادة تجريبي ويستخدم تقديرات للعرض والسرعة. اختبر الانتقالات داخل اللعبة خصوصاً في المسارات المفتوحة والمتقاطعة. يحفظ البرنامج نسخ الكاميرات في `data/SCOROO_Backups` ونسخ خط القيادة في `ai/SCOROO_Backups` قبل الاستبدال.

## Quick start

Extract the ZIP, run `SCOROO_Camera_Studio_0.3.0.exe` and leave the console open. The interface runs locally in your browser.

1. Select **English** and **Browse**. Choose a tracks folder or a single track and check the layout.
2. Edit existing camera positions or generate a new set. Select the main file or a numbered set such as `cameras_1.ini`.
3. Use **Satellite** for an overhead view of supported KN5 models. Draw or drive a route and preview transitions.
4. Choose **Save project** to download JSON or **Install on track** to write game files. Check the destination paths before confirming.

**New in v0.3.0** Camera installation works without an existing driving line. For custom routes and imported projects, creation of a missing `ai/fast_lane.ai` is enabled by default. Uncheck it to install cameras only. Replacing an existing line is opt-in.

**Beta note** Generated lines use estimated widths and speeds. Test camera switching in the game, especially on open or crossing routes. Existing files are backed up separately in `data/SCOROO_Backups` and `ai/SCOROO_Backups` before replacement.

ZIP SHA-256 `871c0ffb0c04a4101f024235baf459cd4e3a64bfec4591b343c3ea96380027de`

![SCOROO Camera Studio v0.3.0](SCOROO_Camera_Studio_Poster.png)
