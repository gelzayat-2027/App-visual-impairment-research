[README.md](https://github.com/user-attachments/files/35918411/README.md)
# AccessibleStoryViewer

**منظومة المعالجة الحسية لرسوم كتب الأطفال ذوي الإعاقة البصرية — نموذج أولي بحثي**
**Multisensory processing prototype for children's book illustrations (visual impairment) — research prototype**

[العربية](#العربية) · [English](#english)

---

<div dir="rtl">

## العربية

### ما هذا المشروع؟
تطبيق ويب في ملف واحد (`index.html`) يرافق بحثاً في فنون كتاب الطفل. يأخذ صفحة مصوّرة ويساعد الفنان المصوّر على تكييفها للأطفال ضعاف البصر والأطفال ذوي الاعتلال البصري الدماغي (CVI) والمكفوفين كلياً، **بإشراف بشري في كل خطوة**. هو **نموذج أولي للنمذجة والتجريب الأولي**، وليس أداة سريرية ولا منتجاً جاهزاً للمدارس.

### التشغيل
1. نزّلي `index.html` وافتحيه في متصفح حديث (Chrome أو Edge أو Firefox). لا تثبيت ولا خادم.
2. اضغطي «ارفع صفحة من القصة» واختاري صورة. تُعالَج الصورة داخل المتصفح فقط ولا تُرسل إلى أي خادم.
3. يحتاج الخط (Cairo) إلى الإنترنت، وإلا استُخدم خط بديل دون أن يتأثر العمل.
4. للنشر كرابط تجريبي: فعّلي GitHub Pages من إعدادات المستودع.

يُخفَّض حجم الصورة تلقائياً إلى **600 بكسل كحد أقصى للبعد الأطول** مع حفظ النسبة.

### التبويبات الستة

| التبويب | ما يفعله | ملاحظات |
|---|---|---|
| **1. تكييف التباين وCVI** | انقري عنصراً ثم خلفيته لقياس نسبة التباين (WCAG 2.1) وبيان تحقيق AAA (7:1) أو AA (4.5:1). اختاري لون التركيز (أصفر `#FACC15` أو أحمر `#EF4444` أو سماوي `#22D3EE`) ثم طبّقي إعادة التلوين. | البكسلات الأفتح من 0.45 (نصوع) تأخذ لون التركيز كاملاً، والأغمق من 0.18 تُعزل إلى الأسود عند تفعيل «عزل الخلفية»، وما بينهما يُخفَّف إلى 35% أو 65% من لون التركيز. |
| **2. عزل المشتتات والخطوط السميكة** | استخلاص الحواف بمرشّح Sobel على التدرج الرمادي مع تغليظ الخطوط، وتُعرض بالأصفر على الأسود. | شريط «حساسية الحواف» (15–160، الافتراضي 55) و«مستوى العزل» (1–10؛ من 7 فأعلى يُستخدم نصف قطر تغليظ 2 بكسل، وإلا 1). |
| **3. محول الرسوم لخرائط لمسية** | معاينة ثنائية (أبيض/أسود) بعتبة كثافة، وتصدير **SVG متجهي بمقياس 1:1** بالمليمتر. | التصدير يستخدم حواف التبويب 2 (لا عتبة المعاينة)، ويحوّلها إلى مسارات بتتبّع بكسلي بسُمك الخط المحدد داخل «منطقة الطباعة» (الافتراضي 262.5×210 مم؛ **عدّليها حسب ماكينتك**). لا يحجب التقاطعات؛ الحجب في التبويب 6. |
| **4. العارض متعدد الأنماط** | ثلاثة أنماط: الأصلي، التباين العالي (CVI)، الاستكشاف الصوتي الوصفي. عند النقر في النمط الصوتي يُنطق وصف المنطقة. | خمس مناطق ثابتة (أعلى/أسفل/يسار/يمين ضمن 30% من الحواف، والباقي وسط) بأوصاف قابلة للتعديل. إن عُرّفت مناطق في التبويب 6 فوصفها هو الذي يُنطق. النطق عبر محرك المتصفح (`ar-SA`) وتتفاوت جودته وتوفره. |
| **5. القياس والتوثيق** | يحسب مؤشرات أولية للحواف والزمن ويسجّلها (راجعي القسم التالي). | يستخدم حساسية الحواف في التبويب 2. |
| **6. التجزئة والعمق والتشخيص** | تجزئة الصفحة إلى مناطق لونية، وتسمية كل منطقة وإسناد دورها السردي وترتيب طبقتها (Z) ووصفها السمعي، ثم: تقرير تشخيصي، وخريطة ارتفاع نسبية PNG، وSVG بحجب التقاطعات. | التفاصيل أدناه. |

### التبويب 6 بالتفصيل
- **التجزئة:** K-means على الألوان (K بين 3 و12، الافتراضي 6، ثمانية تكرارات) ثم استخلاص المكوّنات المتصلة والإبقاء على **أكبر 12 منطقة**. الباقي يُعامل خلفية غير مُسمّاة. الأدوار الافتراضية: منطقة وسط الصفحة «الشخصية المحورية» (Z=2)، وأكبر منطقة «الفضاء المحيط» (Z=0)، والبقية «داعمة» (Z=1). **راجعيها دائماً يدوياً.**
- **التقرير التشخيصي:** يعرض عدد المناطق ≥1% من المساحة، وكثافة الحواف، وتباين الشكل بالخلفية (تقريب بمتوسط ألوان المناطق مرجّحاً بالمساحة، لا على مستوى البكسل)، وقوة الحواف نسبةً إلى العتبة، ثم توصيات أولية. **العتبات الافتراضية** (8 مناطق، 12% كثافة، 7:1، نسبة قوة 1.5) **قيم أولية غير محقَّقة علمياً**، وهي ثابت `DIAG` في أول الشيفرة.
- **خريطة الارتفاع (PNG):** مستويات رمادية **نسبية** بحسب Z (الخلفية غير المسمّاة 0، وسطح كل منطقة من 40 إلى 200، والحواف 255). ليست عمقاً ثلاثي الأبعاد حقيقياً.
- **SVG بحجب التقاطعات:** تُرسم المناطق من الأبعد إلى الأقرب (Z تصاعدياً، وعند التساوي الأكبر أولاً)، لكل منطقة تعبئة بيضاء تحجب ما خلفها ثم كنتور أسود بسُمك الخط المحدد.

### استخدام وحدة القياس (التبويب 5)
الغرض توثيق مؤشرات قابلة للتكرار بدل التقدير بالعين.
1. ارفعي صفحة، واضبطي «حساسية الحواف» في التبويب 2 على القيمة التي ستعتمدينها وثبّتيها لكل الصفحات.
2. اكتبي اسم الصفحة، وارفعي **رسماً كنتورياً مرجعياً لنفس الصفحة** (خطوط داكنة على خلفية فاتحة، بالنسبة نفسها). يُفضّل أن يرسمه الفنان **مستقلاً** عن مخرج الأداة وإلا صارت المقارنة دائرية.
3. حدّدي «هامش التسامح» بالبكسل (الافتراضي 2).
4. أدخلي «زمن المعالجة اليدوية» للصفحة بالثواني، و«زمن المراجعة البشرية» للمخرج الآلي بالثواني.
5. اضغطي «قياس»، ثم «إضافة إلى السجل»، وكرري لكل صفحة، ثم «تصدير CSV».

**ما يُحسب:**
- **الدقة (Precision):** نسبة حواف الأداة التي تقع ضمن هامش التسامح من حافة مرجعية.
- **الاسترجاع (Recall):** نسبة حواف المرجع التي وجدتها الأداة ضمن الهامش.
- **F1:** المتوسط التوافقي لهما.
- **انخفاض الزمن (%)** = (1 − (زمن الحساب + زمن المراجعة) ÷ الزمن اليدوي) × 100.

أعمدة الملف: `page, edge_threshold, tolerance_px, compute_ms, review_s, manual_s, precision, recall, f1, time_reduction_pct`. عند الإبلاغ عن النتائج اذكري عدد الصفحات ومرجع المقارنة وهامش التسامح ومن نفّذ المعالجة اليدوية. **الوحدة لا تقيس شيئاً غير ذلك** (لا مقياس «معدل إنجاز تراكمي»).

### حدود النموذج (بصراحة)
- **التجزئة لونية-مناطقية وليست دلالية.** لا يوجد نموذج تعلّم آلي؛ تفشل مع التدرجات والخامات والألوان المتقاربة، وقد تقسم الكائن الواحد أو تدمج كائنين. التسمية والأدوار بشرية.
- **لم يُختبر مع أطفال ولا مع مختصين.** لا يوجد في المستودع تقييم سريري أو ميداني، ولا ادعاء بمطابقة احتياجات CVI. أنماط التلوين مستندة إلى أدبيات عامة ولم تُختبر هنا.
- **تباين AAA ينطبق على لون التركيز الكامل فقط.** الدرجات المخفّفة الناتجة عن إعادة التلوين أدنى منه (للأصفر على الأسود: 2.32:1 عند 35% و5.90:1 عند 65%؛ والأحمر الكامل 5.58:1 فلا يبلغ AAA).
- **السماوي والأصفر الكاملان** يعطيان 11.62:1 و13.71:1 على الأسود.
- **تصدير SVG بتتبّع بكسلي:** مساراته صحيحة لكنها غير ناعمة وقد يكبر الملف. **لا يوثّق المستودع اختباراً للطباعة على ماكينة PIAF أو الورق النافخ**، فدقّقي المسارات واضبطي سُمك الخط ومقاس الطباعة قبل الطباعة.
- **دقة العمل 600 بكسل** كحد أقصى، وليست دقة طباعة.
- **لا حفظ بين الجلسات:** المناطق وأوصافها والسجل تضيع عند إعادة تحميل الصفحة، فصدّري CSV أولاً. وأعيدي التجزئة بعد رفع صفحة جديدة.
- **واجهة بصرية بالفأرة:** لم يُقيَّم استخدامها بقارئ الشاشة، فهي أداة للفنان/المعلم لا للطفل مباشرة.
- **أرقام الكفاءة في الورقة** تظل تقديرية حتى تُقاس بوحدة القياس على عينة موثّقة.

### الاستشهاد والترخيص
ذكر الإصدار (Release) في الورقة، مثل: *AccessibleStoryViewer v1.0.0*. الترخيص: **[يحدّده المؤلف قبل النشر]**.

</div>

---

## English

### What is this?
A single-file web app (`index.html`) accompanying research on children's picture-book art. Given an illustrated page, it helps the illustrator adapt it for children with low vision, cerebral/cortical visual impairment (CVI) or total blindness, **with a human in the loop at every step**. It is a **research prototype for modelling and early experimentation**, not a clinical tool or a school-ready product.

### Running it
1. Download `index.html` and open it in a modern browser (Chrome, Edge, Firefox). No install, no server.
2. Click the upload button and choose an image. Images are processed **locally in the browser** and never sent anywhere.
3. The Cairo font needs internet access; otherwise a fallback font is used and nothing breaks.
4. For a live demo link, enable GitHub Pages in the repository settings.

Images are downscaled to **600 px on the longer side** (aspect ratio preserved).

### The six tabs

| Tab | What it does | Notes |
|---|---|---|
| **1. Contrast & CVI** | Click an element then its background to get the WCAG 2.1 contrast ratio and AAA (7:1) / AA (4.5:1) status. Pick an accent colour (yellow `#FACC15`, red `#EF4444`, cyan `#22D3EE`) and apply the remap. | Pixels brighter than 0.45 luminance take the full accent colour; darker than 0.18 go black when "isolate background" is on; the rest are scaled to 35% or 65% of the accent. |
| **2. Declutter & thick lines** | Sobel edge extraction on greyscale plus line thickening, shown as yellow on black. | Edge sensitivity slider (15–160, default 55); declutter level 1–10 (≥7 uses a 2 px dilation radius, otherwise 1). |
| **3. Tactile converter** | Binary black/white preview, and **vector SVG export at 1:1 scale** in millimetres. | Export uses the tab-2 edges (not the preview threshold), traced pixel-run by pixel-run at the chosen stroke width inside the print area (default 262.5×210 mm; **set it for your machine**). No occlusion here; occlusion is in tab 6. |
| **4. Multimodal viewer** | Three modes: original, high-contrast (CVI), audio-descriptive exploration. Clicking in audio mode speaks the description. | Five fixed zones (top/bottom/left/right within 30% of the edges, otherwise centre) with editable descriptions. If regions are defined in tab 6, the region description is spoken. Speech uses the browser engine (`ar-SA`); voice availability and quality vary. |
| **5. Measurement** | Records preliminary edge and time indicators (see below). | Uses the tab-2 edge sensitivity. |
| **6. Segmentation, height & diagnosis** | Splits the page into colour regions; you name each region and set its narrative role, layer (Z) and audio description. Then: diagnostic report, relative height-map PNG, occlusion-aware SVG. | Details below. |

### Tab 6 in detail
- **Segmentation:** K-means on colours (K 3–12, default 6, 8 iterations), then connected components, keeping the **12 largest regions**; the remainder is an unlabeled background. Default roles: the region at the page centre = focal character (Z=2), the largest region = surroundings (Z=0), others = supporting (Z=1). **Always review them manually.**
- **Diagnostic report:** number of regions ≥1% of area, edge density, figure/ground contrast (an approximation from area-weighted mean region colours, not per pixel), and edge strength relative to the threshold, followed by preliminary recommendations. The **default thresholds** (8 regions, 12% density, 7:1, strength ratio 1.5) are **unvalidated starting values**, held in the `DIAG` constant at the top of the script.
- **Height map (PNG):** **relative** grey levels by Z (unlabeled background 0, region plateaus 40–200, edges 255). It is not true 3D depth.
- **Occlusion SVG:** regions are drawn back to front (Z ascending, larger first on ties), each with a white fill that hides what lies behind it and then a black outline at the chosen stroke width.

### Using the measurement tab (tab 5)
Its purpose is to document repeatable indicators instead of eyeballed estimates.
1. Upload a page and set the edge sensitivity in tab 2 to the value you will report; keep it fixed across pages.
2. Enter a page name and upload a **reference contour drawing of the same page** (dark lines on a light background, same aspect ratio). Ideally the illustrator draws it **independently** of the tool's output, otherwise the comparison is circular.
3. Set the tolerance in pixels (default 2).
4. Enter the **manual processing time** (seconds) and the **human review time** spent on the automated output (seconds).
5. Click "Measure", then "Add to log"; repeat for each page; then "Export CSV".

**What is computed:**
- **Precision:** share of the tool's edge pixels within tolerance of a reference edge.
- **Recall:** share of reference edge pixels the tool found within tolerance.
- **F1:** their harmonic mean.
- **Time reduction (%)** = (1 − (compute time + review time) ÷ manual time) × 100.

CSV columns: `page, edge_threshold, tolerance_px, compute_ms, review_s, manual_s, precision, recall, f1, time_reduction_pct`. When reporting, state the number of pages, the reference source, the tolerance, and who did the manual processing. **The tab measures nothing else** (there is no "cumulative completion rate").

### Limitations (stated plainly)
- **Segmentation is colour-based, not semantic.** There is no machine-learning model; it struggles with gradients, textures and similar colours, and may split one object or merge two. Names and roles are human-assigned.
- **Not tested with children or specialists.** The repository contains no clinical or field evaluation and makes no claim of meeting CVI needs. The colour schemes follow general literature and were not tested here.
- **AAA contrast holds for the full accent colour only.** The scaled mid-tones produced by the remap fall below it (yellow on black: 2.32:1 at 35%, 5.90:1 at 65%; full red is 5.58:1, below AAA).
- Full yellow and cyan on black give 13.71:1 and 11.62:1.
- **SVG export is pixel-run tracing:** paths are valid but not smooth and files can be large. **The repository documents no print test on a PIAF machine or swell paper**, so check paths, stroke width and print area before printing.
- **Working resolution is 600 px at most**, not print resolution.
- **No persistence:** regions, descriptions and the log are lost on reload, so export the CSV first. Re-run segmentation after uploading a new page.
- **Mouse-driven visual UI:** not evaluated with screen readers; it is a tool for the illustrator/teacher, not for the child directly.
- **Efficiency figures in the paper** remain estimates until measured with the tab-5 module on a documented sample.

### Citing and licence
Cite a specific release in the paper, e.g. *AccessibleStoryViewer v1.0.0*. Licence: **[to be set by the author before publication]**.
