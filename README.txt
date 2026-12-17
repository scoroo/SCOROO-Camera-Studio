SCOROO Camera Studio  |  v0.2.9 Beta  |  Windows x64
تطوير scoroo  •  العربية أولاً  •  English instructions below

العربية — دليل الاستخدام

١. التشغيل واختيار الحلبة
فك ضغط الحزمة في مجلد مستقل وشغّل SCOROO_Camera_Studio_0.2.9.exe.
اترك النافذة السوداء مفتوحة. تظهر الواجهة في متصفحك وتعمل محلياً دون إنترنت.
إذا لم تفتح تلقائياً، انسخ الرابط الكامل الذي يبدأ بـ http://127.0.0.1 من النافذة إلى المتصفح.
يمكنك تبديل اللغة والثيم من أعلى الصفحة. يحفظ البرنامج اختيارك تلقائياً.

اختر مجلد tracks الذي يحتوي على جميع الحلبات. مثال على المسار
E:\SteamLibrary\steamapps\common\assettocorsa\content\tracks
اضغط «بحث عن الحلبات»، ثم اختر الحلبة والتخطيط الذي ستستخدمه داخل اللعبة.

٢. اختر طريقة العمل
لتركيب كاميرات في اللعبة، اختر «خط الحلبة». تأكد أن الخط الأزرق يطابق الطريق.
ينشئ الاستوديو توزيعاً جديداً ولا يحمّل مواقع الكاميرات القديمة.
يتطلب التثبيت المباشر ملف ai\fast_lane.ai صالحاً بالإصدار 7 في التخطيط المحدد.

لرسم مسار درفت خاص، اختر «قيادة» أو «رسم بالنقر». تتيح هذه المسارات المعاينة
وحفظ المشروع فقط. لا ينشئ البرنامج ملف قيادة AI أو ملف ترافيك.

٣. القيادة والرسم
• القيادة — انقر لوضع السيارة. اسحب الدائرة الخضراء أمامها لضبط الاتجاه قبل الانطلاق
  أو أثناء التخطيط. استخدم زري 5 درجات للضبط الدقيق أو 180 درجة لعكس الاتجاه.
• استخدم W و S للتقدم والرجوع و A و D للتوجيه، أو مفاتيح الأسهم.
  اضغط Shift الأيسر للتسريع. تُسجّل الحركة تلقائياً. اترك المفاتيح للتوقف.
• الرسم — انقر لإضافة النقاط بالترتيب واسحبها للتعديل. اضبط الانحناء أو اجعله صفراً للخطوط المستقيمة.
• اترك «وصل النهاية بالبداية» غير محدد للمسار المفتوح. فعّله للدائرة المغلقة بعد تحديد ثلاث نقاط على الأقل.
• بعد رسم أو قيادة 20 متراً على الأقل، اضغط «إنهاء وتوزيع». استخدم «تعديل المسار» للعودة للنقاط.
• للتراجع اضغط Ctrl+Z وللإعادة Ctrl+Y. لا تسترجع هذه الاختصارات ملفات اللعبة.

٤. الخريطة ومعاينة الكاميرات
حرّك الخريطة بالسحب بالزر الأيمن. استخدم العجلة للتقريب عند المؤشر.
«توسيط» يعرض الحلبة، و«إظهار السيارة» يعيد السيارة إلى وسط الشاشة.
يولّد Satellite منظراً علوياً من ملفات KN5 المحلية. قد تغيب بعض المجسمات والخامات أو العوائق.
لإضافة صورة علوية اختيارية، اضغط «فتح صورة يدوية». اختر معلمين متباعدين على الخريطة
ثم حددهما على الصورة بالترتيب نفسه. اضبط الشفافية للتحقق من التطابق.

اختر عدد الكاميرات من 2 إلى 120 واضغط «إعادة التوزيع التلقائي» قبل التعديل اليدوي.
إعادة التوزيع تستبدل مواقع الكاميرات المعدّلة في المعاينة. احفظ مشروعك قبلها إذا لزم الأمر.
اسحب رقم الكاميرا لتغيير موقعها واضبط ارتفاعها عن خط القيادة أو انقلها للجهة المقابلة.
اللون الأخضر يبيّن المقطع الذي تنشط فيه الكاميرا. اضغط «محاكاة» لمراجعة الانتقالات.
المعاينة علوية تقريبية. افحص زوايا التصوير والعوائق داخل اللعبة.

٥. حفظ المشروع أو تثبيت الكاميرات
«حفظ مشروع» ينزّل SCOROO_Path.json عبر المتصفح. اختر التخطيط نفسه ثم «فتح مشروع» لاستكمال العمل.
إذا أضفت صورة يدوية وطابقتها، تُضمّن في الملف عند مشاركته. المشاريع المفتوحة من JSON للمعاينة فقط.
إذا كان زر «حفظ في الحلبة» معطلاً، احفظ مشروعك أولاً ثم اختر «خط الحلبة» إذا كان متاحاً.
بدء مسار جديد يلغي التعديلات غير المحفوظة ولا يحوّل المسار الخاص إلى خط قيادة أصلي.

للتثبيت، أغلق جلسة القيادة، واضغط «حفظ في الحلبة» وتحقق من مسار الملف قبل التأكيد.
يكتب البرنامج data\cameras.ini ويترك مجموعات الكاميرات المرقمة دون تغيير.
جرّب مجموعة SCOROO TV في الإعادة. بعض الحلبات المعبأة في data.acd قد تتجاهل الملف الخارجي.

٦. استعادة الكاميرات
قبل استبدال ملف موجود، يحفظ البرنامج نسخة ويتحقق منها داخل مجلد التخطيط
data\SCOROO_Backups
اختر النسخة حسب التاريخ والوقت ثم اضغط «استعادة النسخة المحددة». لا تغيّر أسماء النسخ الاحتياطية.
إذا لم يوجد ملف سابق، فلن توجد نسخة لذلك التثبيت الأول. لإلغائه انقل الملف الجديد خارج مجلد data
بعد التأكد من الاسم والتخطيط. احتفظ بالنسخ خارج مجلد الحلبة قبل حذفها أو تحديثها.
عند الانتهاء، احفظ عملك وأغلق التبويب والنافذة السوداء.

ENGLISH — USER GUIDE

1. Start the studio
Extract the ZIP to its own folder and run SCOROO_Camera_Studio_0.2.9.exe.
Keep the console window open. The interface runs locally in your browser and works offline.
If the browser does not open, copy the full http://127.0.0.1 address from the console.
Select English at the top. The studio remembers your language and Light or Dark theme.

Select the tracks folder containing all your tracks. Example path
E:\SteamLibrary\steamapps\common\assettocorsa\content\tracks
Click Scan tracks. Choose the same track and layout you intend to use in Assetto Corsa.

2. Choose a workflow
To install cameras, select Track line. Check that the blue line follows the correct road.
The studio generates a new layout without loading the positions of existing cameras.
Direct installation requires a valid version 7 ai\fast_lane.ai in the selected layout.

For a custom drift route, choose Drive or Draw. Custom paths support preview and project
export only. The studio does not generate AI or traffic files.

3. Drive or draw
• Drive — Click to place the car. Drag the green handle in front of it to turn it before
  starting or during recording. Use the 5° buttons for fine adjustments or 180° to reverse.
• Use W and S to drive forward and backward, A and D to steer, or use the arrow keys.
  Hold Left Shift for more speed. Movement is recorded automatically. Release the keys to stop.
• Draw — Click to add points in sequence. Drag points to adjust them. Set Curve strength
  to zero for straight segments or increase it for smoother turns.
• Leave Close loop off for an open route. Enable it for a circuit with at least three points.
• After at least 20 metres, click Finish & generate. Click Edit path to return to the points.
• Use Ctrl+Z to undo and Ctrl+Y to redo. These shortcuts do not restore installed files.

4. Map and camera preview
Right-drag to pan. Scroll to zoom at the pointer. Fit map shows the full track.
Find car centres the car on screen. Satellite renders a top view from local KN5 files.
Some models, textures or obstacles may be missing.
For an optional overhead image, click Load image. Pick two landmarks far apart on the map,
then click the same two landmarks in the same order on the image. Check alignment with Opacity.

Set the camera count from 2 to 120 and click Regenerate cameras before manual adjustments.
Regeneration replaces edited camera positions in the preview. Save a project first if needed.
Drag a camera number to move it. Adjust its height above the driving line or move it to
the opposite side. Green marks the active segment. Click Preview to check the transitions.
The overhead preview is approximate. Check actual camera angles and obstructions in the game.

5. Save a project or install cameras
Save project downloads SCOROO_Path.json through your browser. Select the same layout and
click Open project to resume. An aligned custom image is included when you share the file.
Projects opened from JSON are preview-only. If Install on track is disabled, save your project
first, then select Track line if available. Starting a new path discards unsaved edits and
does not convert a custom route into the original driving line.

End the driving session, click Install on track and verify the destination before confirming.
The studio writes data\cameras.ini and leaves numbered camera sets unchanged.
Try SCOROO TV in replay. Some tracks using packed data.acd may ignore external files.

6. Restore cameras
Before replacing an existing file, the studio creates and verifies a backup in the layout's
data\SCOROO_Backups folder. Select the desired date and time, then click Restore selected backup.
Keep the backup filenames unchanged. If no file existed, the first installation has no previous
file to restore. To undo that installation, verify the layout and move the newly created
cameras.ini outside the data folder. Copy backups elsewhere before updating or deleting a track.
Save your work before closing the browser tab and console window.
