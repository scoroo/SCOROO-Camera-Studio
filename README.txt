SCOROO Camera Studio  |  v0.3.0 Beta  |  Windows x64
تطوير scoroo  •  العربية أولاً  •  English instructions below

العربية — دليل الاستخدام

الجديد في الإصدار التجريبي
• زر «تصفح» يفتح نافذة ويندوز لاختيار مجلد الحلبات أو مجلد حلبة واحدة. اختر التخطيط الصحيح.
• عند استخدام مسار خاص يُفعّل إنشاء ai\fast_lane.ai تلقائياً إن كان مفقوداً. أزل العلامة لحفظ الكاميرات فقط.
• استبدال خط موجود اختياري. نسخته الاحتياطية في ai\SCOROO_Backups. للاسترجاع اختر التاريخ واضغط «استعادة خط القيادة».
• لاستعادة حالة عدم وجود خط، أغلق اللعبة وانقل الملف الذي أنشأه البرنامج خارج مجلد ai بعد التحقق من التخطيط.
• إذا لم يوجد خط قيادة وأردت تعديل كاميرات موجودة، ارسم مسارك، واضغط إنهاء وتوزيع ثم تحميل الكاميرات المحفوظة.
• تعديل مواقع مجموعة مقروءة يحافظ على إعداداتها الأخرى. إعادة التوزيع تستبدلها بمجموعة جديدة.
• نسخ المجموعات المرقمة محفوظة في مجلدات مستقلة داخل data\SCOROO_Backups. استعادة الكاميرات مستقلة عن خط القيادة.
• افحص المسار أولاً في جلسة فردية. قد تختلف الانتقالات خصوصاً في المسارات المفتوحة والمتقاطعة.
  قد تحتاج المسارات المفتوحة إلى إعدادات بداية ونهاية في الحلبة. البرنامج لا يعدّل تلك الإعدادات.

١. التشغيل واختيار الحلبة
فك ضغط الحزمة في مجلد مستقل وشغّل SCOROO_Camera_Studio_0.3.0.exe.
اترك النافذة السوداء مفتوحة. تظهر الواجهة في متصفحك وتعمل محلياً دون إنترنت.
إذا لم تفتح تلقائياً، انسخ الرابط الكامل الذي يبدأ بـ http://127.0.0.1 من النافذة إلى المتصفح.
يمكنك تبديل اللغة والثيم من أعلى الصفحة. يحفظ البرنامج اختيارك تلقائياً.

اختر مجلد tracks الذي يحتوي على جميع الحلبات. مثال على المسار
E:\SteamLibrary\steamapps\common\assettocorsa\content\tracks
اضغط «بحث عن الحلبات»، ثم اختر الحلبة والتخطيط الذي ستستخدمه داخل اللعبة.

٢. اختر طريقة العمل
إذا توفر «خط الحلبة» يمكنك اختياره. تأكد أن الخط الأزرق يطابق الطريق.
عند توفر خط قيادة يحاول البرنامج تحميل مواقع الكاميرات من المجموعة المحددة. يمكنك اختيار cameras_1.ini وغيرها.
يدعم التصدير المسارات المرسومة والمسجلة والمشاريع المستوردة حتى دون ملف fast_lane.ai.

لإنشاء مسار درفت خاص اختر القيادة أو الرسم. اضغط حفظ في الحلبة مباشرة بعد تحديد المسار أو بعد التوزيع.
إنشاء fast_lane.ai تجريبي. يقدّر البرنامج عرض الطريق والسرعات، ولا ينشئ ترافيك أو يضبط قيادة المنافسين.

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
إذا أضفت صورة يدوية وطابقتها، تُضمّن في الملف عند مشاركته.
بعد فتح المشروع تأكد من التخطيط ومواقع الكاميرات ثم اختر «حفظ في الحلبة».
احفظ مشروعك قبل تغيير الحلبة أو إعادة التوزيع.

للتثبيت، أغلق جلسة القيادة، واضغط «حفظ في الحلبة» وتحقق من مسار الملف قبل التأكيد.
يتحقق البرنامج من الملف بعد الكتابة. تأكد من اسم المجموعة والتخطيط في رسالة التأكيد.
جرّب مجموعة SCOROO TV في الإعادة. بعض الحلبات المعبأة في data.acd قد تتجاهل الملف الخارجي.

٦. استعادة الكاميرات
قبل استبدال ملف موجود، يحفظ البرنامج نسخة ويتحقق منها داخل مجلد التخطيط
data\SCOROO_Backups
اختر النسخة حسب التاريخ والوقت ثم اضغط «استعادة النسخة المحددة». لا تغيّر أسماء النسخ الاحتياطية.
إذا لم يوجد ملف سابق، فلن توجد نسخة لذلك التثبيت الأول. لإلغائه انقل الملف الجديد خارج مجلد data
بعد التأكد من الاسم والتخطيط. احتفظ بالنسخ خارج مجلد الحلبة قبل حذفها أو تحديثها.
عند الانتهاء، احفظ عملك وأغلق التبويب والنافذة السوداء.

ENGLISH — USER GUIDE

Beta changes
• Browse opens the Windows folder picker. Select a collection, a track folder or its layout, then verify the destination.
• Custom routes default to creating ai\fast_lane.ai if missing. Uncheck this option to install only cameras.
• Replacing an existing AI line is opt-in. Use Restore driving line for backups stored under ai\SCOROO_Backups.
• If no line existed before, close the game and move the newly created file outside ai to undo its creation.
• Without a driving line, draw a path and select Finish & generate, then Load saved cameras to edit existing positions.
• Moving existing cameras preserves their other settings. Regenerating replaces the set with new settings.
• Numbered sets have separate subfolders under data\SCOROO_Backups. Camera and AI backups are independent.
• Test offline first. Switching may differ on open routes and crossings. The studio does not configure start or finish gates.

1. Start the studio
Extract the ZIP to its own folder and run SCOROO_Camera_Studio_0.3.0.exe.
Keep the console window open. The interface runs locally in your browser and works offline.
If the browser does not open, copy the full http://127.0.0.1 address from the console.
Select English at the top. The studio remembers your language and Light or Dark theme.

Select the tracks folder containing all your tracks. Example path
E:\SteamLibrary\steamapps\common\assettocorsa\content\tracks
Click Scan tracks. Choose the same track and layout you intend to use in Assetto Corsa.

2. Choose a workflow
If available, select Track line and check that the blue line follows the road.
With a driving line present the studio tries to load existing positions. Select cameras.ini or an existing numbered set.
You can also install cameras from drawn, driven and imported paths without fast_lane.ai.

For a custom route choose Drive or Draw. Install on track can finish the route and generate cameras in one step.
Experimental AI export estimates widths and speeds. It does not create traffic or tune AI opponents.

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
After opening a JSON project, check the layout and camera positions and select Install on track.
Starting a new path discards unsaved changes. Save a project before switching paths.


End the driving session, click Install on track and verify the destination before confirming.
The studio verifies the selected camera file after writing. Check the layout and set name at confirmation.
Try SCOROO TV in replay. Some tracks using packed data.acd may ignore external files.

6. Restore cameras
Before replacing an existing file, the studio creates and verifies a backup in the layout's
data\SCOROO_Backups folder. Select the desired date and time, then click Restore selected backup.
Keep the backup filenames unchanged. If no file existed, the first installation has no previous
file to restore. To undo that installation, verify the layout and move the newly created
cameras.ini outside the data folder. Copy backups elsewhere before updating or deleting a track.
Save your work before closing the browser tab and console window.
