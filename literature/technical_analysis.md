# تحلیل فنی و مقایسه‌ای مجموعه منتخب 3D-IC

> وضعیت این سند: **غربال‌گری و تحلیل اولیه بر پایه رکورد ناشر، چکیده، بخش‌های قابل مشاهده HTML و اطلاعات تکمیلی**. این سند ادعای مطالعه کامل PDF هر پنج مقاله را ندارد. برای تحلیل نهاییِ جدول‌ها، معادلات، نمودارها، تنظیمات آزمایش و محدودیت‌های صریح نویسندگان باید PDF کامل O01 تا O05 بررسی شود. متن کامل O03 و O05 در دسترسی عمومیِ قابل مشاهده این بررسی نبود؛ برای O01، O02 و O04 بخش‌های بیشتری از متن HTML ناشر در دسترس بود.

## 1. معیارهای غربال‌گری

1. مقاله باید در مجله علمی منتشر شده باشد؛ مقاله کنفرانسی یا پیش‌چاپِ بدون نسخه ژورنالی پذیرفته نیست.
2. نوع مقاله باید Original Research / Research Article / Article باشد؛ Review جداگانه نگهداری می‌شود.
3. DOI، عنوان، نویسندگان، سال و نوع مقاله باید با رکورد ناشر تطبیق داده شوند.
4. Q1 ویژگی مجله و دسته موضوعی آن است، نه ویژگی مستقل مقاله. رتبه دسته‌ای که برای هر ژورنال گزارش می‌شود باید کنار Q1 درج شود.
5. ارزیابی علمی باید روش، داده/Benchmark، خط مبنا، معیارهای ارزیابی، هزینه پیاده‌سازی، بازتولیدپذیری و محدودیت‌ها را از هم جدا کند.

## 2. O01 — Thermal-aware routing in three-dimensional network on chips with temperature prediction using PCA and ANFIS

- **ژورنال/سال:** Engineering Applications of Artificial Intelligence, 164 Part B, 113334 (2026)
- **DOI:** https://doi.org/10.1016/j.engappai.2025.113334
- **نوع:** مقاله پژوهشی ژورنالی؛ در رکورد ناشر مقاله در یک Special Issue درباره AI-driven CPS قرار دارد، اما خود مقاله Research Article است و Proceedings نیست.
- **نویسندگان:** Erfan Khedersolh, Majid Nezarat, Hadishahriar Shahhoseini, Mohammad Reza Mosavi.

### مسئله
مسیریابی حرارت‌محور در 3D NoC به تخمین دمای آینده گره‌ها/روترها وابسته است. روش‌های پیش‌بینی ممکن است هزینه محاسباتی، تأخیر و انرژی اضافه کنند؛ بنابراین پیش‌بینی باید هم دقیق و هم سبک باشد.

### ایده و روش
1. داده‌های روتر شامل مکان، آمار بسته‌ها و تاریخچه حرارتی دریافت می‌شود.
2. داده‌ها نرمال‌سازی می‌شوند.
3. PCA ابعاد ورودی را کاهش می‌دهد.
4. ANFIS دمای روتر را تخمین می‌زند.
5. الگوریتم ژنتیک چندهدفه، مصالحه دقت و پیچیدگی مدل را تنظیم می‌کند.
6. پیش‌بینی دما به الگوریتم مسیریابی داده می‌شود تا مسیر بر اساس وضعیت حرارتی آینده انتخاب شود.

### ارزیابی گزارش‌شده
- MAE گزارش‌شده: 0.0022.
- زمان استنتاج متوسط: 1.086 میکروثانیه.
- اندازه مدل: کمتر از 1.94 KB.
- شبیه‌ساز: AccessNoxim.
- مقایسه پیش‌بینی با Decision Tree، ANN و LSTM و گزارش ablation برای PCA.
- بهبود گزارش‌شده: بیش از 50% در average delay و بیش از 31% در thermal uniformity نسبت به روش‌های مقایسه‌شده.

### ارزش علمی
- اتصال مستقیم ML سبک به تصمیم مسیریابی در 3D NoC.
- ارزیابی هم‌زمان کیفیت پیش‌بینی و هزینه استنتاج.
- برای موضوع thermal-aware architecture و runtime management مفید است.

### نقد و مواردی که باید در PDF کامل راستی‌آزمایی شوند
- MAE=0.0022 بدون دانستن واحد/مقیاس نرمال‌سازی و تعریف دقیق هدف دما قابل تفسیر کامل نیست.
- باید افق پیش‌بینی، نرخ به‌روزرسانی، مجموعه workloadها و نحوه جداسازی داده train/test بررسی شود؛ جداسازی تصادفی نمونه‌ها ممکن است ارزیابی تعمیم را خوش‌بینانه کند.
- تأخیر استنتاج به‌تنهایی سربار سخت‌افزاری را نشان نمی‌دهد؛ area، power، حافظه، هزینه ارتباطی و پیاده‌سازی روی router/NoC باید بررسی شود.
- باید روشن شود بهبود delay و thermal uniformity با چه baselineها، توپولوژی‌ها و بارهای ترافیکی حاصل شده است.
- ارتباط مقاله با Physical Design در سطح routing معماری NoC است، نه routing فیزیکی سیم‌ها در place-and-route.

**ارزیابی اولیه:** ارتباط بالا با 3D NoC و thermal-aware routing؛ ارتباط متوسط با Physical Design کلاسیک.

## 3. O02 — CTWR: A congestion, temperature and wear-aware routing algorithm for partially-connected 3D network-on-chip

- **ژورنال/سال:** Computers and Electrical Engineering, 124 Part B, 110421 (May 2025)
- **DOI:** https://doi.org/10.1016/j.compeleceng.2025.110421
- **نوع:** Journal Article / Original Research؛ نه مقاله کنفرانسی.
- **نویسندگان:** Mojtaba Asadboland, Amin Mehranzadeh, Mohammad Mosleh.

### مسئله
در 3D NoC با اتصال عمودی جزئی، مسیرهای بین‌لایه‌ای محدودند. تصمیم مسیریابی باید هم‌زمان ازدحام، hotspot حرارتی و فرسودگی لینک‌های عمودی/TSV را کنترل کند.

### ایده و روش
- الگوریتم تطبیقی CTWR برای ترکیب inter-layer و intra-layer routing.
- استفاده از اطلاعات محلی و سراسری دما و ازدحام.
- انتخاب elevator/vertical link با توجه به وضعیت لحظه‌ای لینک.
- برآورد عمر لینک عمودی با یک سیستم فازی که پارامترهایی مانند دما و تنش را لحاظ می‌کند.

### ارزیابی گزارش‌شده
- شبیه‌ساز: Access-Noxim، پیاده‌سازی مبتنی بر SystemC.
- توپولوژی گزارش‌شده در بخش ارزیابی: 7×7×4، wormhole switching و FIFO چهار flit برای هر کانال ورودی.
- مقایسه با ETW، EF، HE و Nezarat.
- کاهش average packet delay گزارش‌شده نسبت به چهار baseline به‌ترتیب 92.71%، 67.84%، 56.33% و 26.91%.
- افزایش average throughput به‌ترتیب 9.88%، 4.38%، 2.64% و 1.66%.
- تحلیل سطح حرارتی تراشه نیز توزیع حرارتی متعادل‌تری گزارش می‌کند.

### ارزش علمی
- اضافه‌کردن lifetime/wear لینک عمودی به تصمیم مسیریابی، فراتر از معیارهای صرفاً دما و ازدحام.
- توجه به توپولوژی partially-connected که از نظر تعداد TSV و محدودیت vertical links مهم است.
- استفاده از اطلاعات global و local می‌تواند از تمرکز ترافیک روی یک elevator جلوگیری کند.

### نقد و مواردی که باید در PDF کامل راستی‌آزمایی شوند
- درصدهای بسیار بزرگ کاهش delay باید همراه با latency مطلق، بار ترافیکی، اشباع شبکه و شرایط یکسان baseline بررسی شوند.
- مدل wear/lifetime فازی باید از نظر کالیبراسیون با مدل فیزیکی فرسودگی و داده تجربی ارزیابی شود؛ برآورد عمر در شبیه‌سازی به‌تنهایی اثبات عمر واقعی TSV نیست.
- deadlock freedom، starvation، fairness و تضمین QoS باید بررسی شوند.
- انرژی هر بسته، توان router، area اضافه منطق فازی و سربار محاسبه global information باید استخراج شوند.
- لازم است بررسی شود آیا baselineها با تنظیمات و توپولوژی یکسان اجرا شده‌اند یا خیر.

**ارزیابی اولیه:** ارتباط بالا با 3D NoC، مدیریت حرارتی و قابلیت اطمینان؛ ارتباط متوسط با طراحی فیزیکی، چون تمرکز اصلی routing در سطح شبکه است.

## 4. O03 — Multi-objective GA-SA (MOGASA) algorithm for TSV and thermal aware 3D IC floorplanning

- **ژورنال/سال:** Case Studies in Thermal Engineering, 74, 106944 (October 2025)
- **DOI:** https://doi.org/10.1016/j.csite.2025.106944
- **نوع:** مقاله پژوهشی Open Access تحت مجوز Creative Commons در صفحه ناشر.
- **نویسندگان:** J. Shanthi, D. Gracia Nirmala Rani, M. Rajalakshmi, Ayodeji Olalekan Salau.

### مسئله
در floorplanning مدار سه‌بعدی، کاهش wirelength یا area به‌تنهایی ممکن است تعداد TSV و دمای تراشه را بدتر کند. طراحی باید چند معیار متعارض را با هم ببیند.

### ایده و روش
- تجزیه مسئله 3D floorplanning به چند مسئله floorplanning دوبعدی لایه‌ای.
- استفاده از B*-Tree برای نمایش/چیدمان ماژول‌ها در هر لایه.
- مرحله Global: الگوریتم ژنتیک برای تخصیص ماژول‌ها به لایه‌ها و تمرکز بر تعداد TSV.
- مرحله Local: الگوریتم Simulated Annealing برای بهبود floorplan هر لایه و کاهش دما.
- جایابی TSV با هدف حفظ اتصال عمودی و کاهش سطح اشغال‌شده.

### ارزیابی گزارش‌شده
- Benchmark: مدارهای GSRC.
- کاهش wirelength: 7.9%.
- کاهش تعداد TSV: 2.9%.
- کاهش دمای تراشه: 19.8%.
- داده‌های مقاله بنا بر صفحه ناشر upon request ارائه می‌شود.

### ارزش علمی
- مستقیم‌ترین مقاله این مجموعه برای مفهوم VLSI Physical Design است؛ Floorplanning، layer assignment، B*-Tree و TSV را در یک مسئله بهینه‌سازی قرار می‌دهد.
- معیارهای فیزیکی و حرارتی را با هم وارد طراحی اولیه می‌کند.
- برای ساختن baseline الگوریتمی در موضوع thermal-aware 3D-IC floorplanning مناسب است.

### نقد و مواردی که باید در PDF کامل راستی‌آزمایی شوند
- باید تابع هدف دقیق، وزن‌ها/قیود، روش محاسبه دما و نحوه ترکیب چهار معیار استخراج شود.
- عنوان multi-objective است؛ باید مشخص شود خروجی واقعاً Pareto front است یا یک راه‌حل بر اساس وزن‌دهی/ترتیب‌دهی اهداف.
- درصد بهبودها باید برای هر benchmark و نسبت به baseline دقیق گزارش شوند؛ میانگین‌گیری و پراکندگی اهمیت دارد.
- چون GA و SA پشت سر هم اجرا می‌شوند، باید زمان اجرا، همگرایی، حساسیت به seed و مقیاس‌پذیری بررسی شود.
- لازم است مشخص شود wirelength و TSVها با قیود واقعی‌تر طراحی و مسیرهای اتصال عمودی سنجیده شده‌اند یا با مدل انتزاعی.
- گزارش داده «upon request» است؛ بازتولیدپذیری بدون کد/داده عمومی محدودتر است.

**ارزیابی اولیه:** بالاترین ارتباط با VLSI Physical Design در میان پنج مقاله؛ به‌ویژه اگر موضوع درس Floorplanning و 3D-IC باشد.

## 5. O04 — TSV-ThermSense: A DTCO framework for in-situ inter-tier thermal sensing in 3D-ICs

- **ژورنال/سال:** Applied Thermal Engineering, 298 Part 2, 131074 (June 2026)
- **DOI:** https://doi.org/10.1016/j.applthermaleng.2026.131074
- **نوع:** Research Paper طبق برچسب صریح ناشر.
- **نویسندگان:** Haoyu Zhang, Wangyong Chen, Weizhi Li, Ziyong Wang, Yaojie Mo, Linlin Cai.

### مسئله
سنسورهای پیرامونی یا تخمین غیرمستقیم دما ممکن است hotspotهای بین‌لایه‌ای را به‌خوبی مشاهده نکنند. در 3D-IC باید دمای tierها و hotspotها با سربار کم پایش شود.

### ایده و روش
- استفاده مجدد از TSVهای redundant به‌صورت شبکه thermoresistive سری؛ مقاومت وابسته به دما به حسگری تبدیل می‌شود.
- سطح device: مدل جانشین DNN/response-surface و بهینه‌سازی چندهدفه برای sensitivity، power-temperature coefficient، thermal time constant و hotspot resolvability.
- سطح system: مدل‌سازی پاسخ حرارتی convolution-based.
- استفاده از K-means برای شناسایی نواحی حساس به دمای پیک و متوسط و بهینه‌سازی مکان سنسورها با بودجه ثابت.
- لحاظ‌کردن محدودیت‌های ADC دوازده‌بیتی و نویز خوانش.

### ارزیابی گزارش‌شده
- خطای پایش میانگین دمای بین‌لایه‌ای: حداکثر 0.1 K.
- خطای دمای پیک: کمتر از 3 K در بدترین حالت گزارش‌شده (2.82 K) و تا 0.0342 K در سناریوهای مناسب.
- حساسیت بیش از 21 µV/K در یکی از نقاط Pareto.
- ثابت زمانی پاسخ حدود 0.1 ms در نقطه طراحی سریع.
- نیاز تعداد TSV به هدف دقت و SNR وابسته است؛ با افزایش SNR هدف از 4 به 8 dB، حداقل TSV لازم از 5 به بیش از 8 می‌رسد.

### ارزش علمی
- پیوند طراحی سنسور، خواص TSV، محدودیت خوانش مدار و جایابی در سطح سیستم؛ این همان نوع DTCO میان device/circuit/system است.
- به‌جای افزودن ساختار جدید، از TSVهای redundant استفاده می‌کند.
- مسئله observability حرارتی را با بودجه سنسور و دقت واقعی خوانش پیوند می‌دهد.

### نقد و مواردی که باید در PDF کامل راستی‌آزمایی شوند
- باید تفکیک شود کدام نتایج از مدل/شبیه‌سازی‌اند و آیا نمونه فیزیکی ساخته و اندازه‌گیری شده است یا خیر.
- اعتبار DNN surrogate باید با خطای مدل، داده آموزش و ناحیه اعتبارسنجی مشخص شود.
- فرضیات مقاومت TSV، تغییرات ساخت، نویز، drift، aging و حساسیت فرایندی باید بررسی شوند.
- خطای average و peak را نباید با یک عدد واحد مقایسه کرد؛ معیارها و شرایط سناریو متفاوت‌اند.
- هزینه readout، multiplexing، routing سنسورها و تأثیر بر سیگنال‌های TSV باید استخراج شود.

**ارزیابی اولیه:** ارتباط بسیار بالا با thermal-aware 3D-IC و DTCO؛ از نظر floorplanning به‌تنهایی نیست، اما برای thermal sensing و design constraints مهم است.

## 6. O05 — Monolithic three-dimensional integration of silicon transistors

- **ژورنال/سال:** Nature, 654, 652–659 (2026)
- **DOI:** https://doi.org/10.1038/s41586-026-10496-6
- **نوع:** Article / Original Research؛ Nature صفحه peer-review و اطلاعات داوری را نیز ارائه می‌کند.
- **نویسندگان:** Bao Lam, Yung Man Yu, Hyunjun Nam, Hsu-Chih Ni, Shomik Chatterjee, Shaloo Rakheja, Jian-Min Zuo, Qing Cao.

### مسئله
M3D به ساخت ترانزیستورهای با عملکرد بالا در tierهای بالایی نیاز دارد، اما فرایندهای بالایی باید با thermal budget پایین و سازگار با BEOL انجام شوند. فناوری‌های جایگزین قبلی غالباً عملکرد و قابلیت اطمینان پایین‌تری نسبت به ترانزیستورهای سیلیکونی tier پایین دارند.

### ایده و روش
- استفاده از silicon nanomembrane تک‌بلوری و بسیار نازک (حداکثر 10 nm).
- انتقال عمودی با روش roll-transfer printing.
- ساخت sequential complementary junctionless transistors در چند tier.
- نگه‌داشتن دمای فرایند در حداکثر 400°C برای سازگاری با thermal budget.
- ساخت گیت‌های منطقی و SRAM در ساختار سه‌لایه.

### نتایج گزارش‌شده
- مقیاس انتقال تا wafer 200 mm (8-inch) در extended data.
- ثبت بین‌لایه‌ای کمتر از 10 nm.
- چگالی جریان بیش از 650 µA/µm.
- ساخت inverter، NAND، NOR و SRAM تا سه tier.
- مجموعه‌ای از داده‌های یکنواختی wafer و مشخصه ترانزیستور در extended data ارائه شده است.

### ارزش علمی
- این مقاله برخلاف چهار مقاله الگوریتمی، یک دستاورد ساخت/فرایند و device-level واقعی برای M3D ارائه می‌کند.
- محدودیت حرارتی BEOL را به‌صورت مستقیم وارد مسیر ساخت می‌کند.
- وجود مدارهای منطقی و SRAM چندلایه نشان می‌دهد کار از سطح ماده و ترانزیستور به نمونه مدار رسیده است.

### نقد و مواردی که باید در PDF کامل راستی‌آزمایی شوند
- نمونه نمایش‌داده‌شده تا سه tier است؛ مقیاس‌پذیری به تعداد لایه‌های بیشتر و پیچیدگی تجاری باید جداگانه بررسی شود.
- باید عملکرد، variability، yield، reliability طولانی‌مدت و پایداری interface در stress حرارتی/الکتریکی استخراج شود.
- مقایسه با فناوری‌های M3D دیگر باید از نظر شرایط اندازه‌گیری و ابعاد دستگاه منصفانه باشد.
- Nature خود مقاله را به‌عنوان مسیری امیدوارکننده به‌ویژه برای research و low-volume prototyping توصیف می‌کند؛ بنابراین نباید آن را اثبات آمادگی تولید انبوه دانست.
- این مقاله مستقیماً thermal-aware floorplanning یا thermal routing نیست؛ ارتباط آن با پروژه از مسیر M3D process integration و BEOL thermal budget است.

**ارزیابی اولیه:** بالاترین اعتبار و اهمیت فناوری ساخت در مجموعه؛ اما ارتباطش با الگوریتم‌های thermal-aware design غیرمستقیم‌تر است.

## 7. R01 — A review on monolithic 3D integration: From bulk semiconductors to low-dimensional materials

- **ژورنال/سال:** Nano Research, 18(3), 94907225 (2025)
- **DOI:** https://doi.org/10.26599/NR.2025.94907225
- **نوع:** Review Article؛ صفحه SciOpen صریحاً نوع مقاله را Review Article می‌داند.
- **دسترسی:** Open Access، مجوز CC BY 4.0.
- **نویسندگان:** Ziying Hu, Hongtao Li, Mingdi Zhang, Zeming Jin, Jixiang Li, Wenku Fu, Yunyun Dai, Yuan Huang, Xia Liu, Yeliang Wang.

### دامنه مرور
- تحول M3D از نیمه‌رساناهای bulk به مواد کم‌بعد.
- مواد دوبعدی به‌ویژه TMDCها و CNTها.
- کاربردها: logic، SRAM، RRAM، sensors، optoelectronics و AI computing.
- چالش‌های ساخت، مقیاس‌پذیری و مسیرهای آینده.

### نقش این Review در پروژه
این مقاله نقشه فناوری و واژگان پایه را فراهم می‌کند، اما جایگزین پنج مقاله پژوهشی نیست. برای فصل background باید از آن برای طبقه‌بندی مسیرهای M3D، مزایا/محدودیت‌های مواد و تعیین جایگاه پژوهش استفاده کرد؛ ادعاهای کلیدی آن باید به مقالات اصلی ارجاع داده شوند.

### نقد
- چون مرور M3D گسترده است، لزوماً تحلیل عمیق الگوریتم‌های floorplanning، NoC routing یا thermal sensing ارائه نمی‌کند.
- برای شکاف حرارتی/Physical Design باید منابع تخصصی‌تر و مقالات اصلی ارجاع‌شده در Review هم بررسی شوند.
- برای ارزیابی کامل، PDF ذخیره‌شده در ریپو باید فصل‌به‌فصل خوانده شود؛ این سند فعلاً بر اساس رکورد ناشر و چکیده است.

## 8. مقایسه بین مقاله‌ها

| مقاله | سطح طراحی | مسئله اصلی | روش اصلی | شواهد ارزیابی |
|---|---|---|---|---|
| O01 | Architecture / NoC runtime | پیش‌بینی دما و مسیر | PCA + ANFIS + GA | AccessNoxim |
| O02 | Architecture / NoC runtime | ازدحام، دما و فرسودگی لینک | adaptive routing + fuzzy lifetime | Access-Noxim |
| O03 | Physical Design | floorplanning، TSV و دما | B*-Tree + GA + SA | GSRC benchmarks |
| O04 | Device/Circuit/System DTCO | پایش دمای بین‌لایه‌ای | TSV thermoresistor + DNN surrogate + K-means | thermal/power scenarios و readout constraints |
| O05 | Process / Device / Circuit | ساخت M3D با thermal budget پایین | silicon nanomembrane transfer + junctionless transistors | wafer/device/logic demonstration |

### برداشت مقایسه‌ای
- O01 و O02 از نظر دامنه هم‌پوشانی دارند: هر دو thermal-aware routing در 3D NoC هستند. تفاوت کلیدی O01 در prediction مبتنی بر ML و O02 در لحاظ‌کردن wear/lifetime لینک عمودی است.
- O03 تنها مقاله این مجموعه است که مستقیماً floorplanning و physical placement را هدف گرفته است.
- O04 لایه observability و sensing را اضافه می‌کند؛ بدون سنجش دما، کنترل حرارتی قابل اتکا دشوار است.
- O05 فناوری پایه ساخت tierهای M3D را پوشش می‌دهد و محدودیت thermal budget فرایند را نشان می‌دهد.

## 9. شکاف‌های پژوهشی مشترک که از این مجموعه قابل استخراج‌اند

این موارد **فرضیه‌های اولیه شکاف پژوهشی** هستند، نه ادعای قطعی novelty؛ برای اثبات novelty باید مرور نظام‌مندتر و جست‌وجوی آثار مشابه انجام شود.

1. **نبود co-optimization بین physical floorplanning و runtime NoC routing:** O03 در مرحله floorplanning و O01/O02 در زمان اجرا کار می‌کنند؛ چارچوبی که تصمیمات این دو مرحله را با هم بهینه کند می‌تواند بررسی شود.
2. **نبود حلقه بسته بین sensing و control:** O04 دمای بین‌لایه‌ای را مشاهده می‌کند، O01/O02 از داده حرارتی برای routing استفاده می‌کنند؛ اتصال عملی sensor placement/accuracy به thermal-aware routing یک مسیر پژوهشی است.
3. **هزینه سخت‌افزاری ML و control به اندازه دقت گزارش نشده:** لازم است area، power، latency، memory، router overhead و هزینه readout در یک مدل مشترک گزارش شوند.
4. **اعتبارسنجی محدود به benchmark/simulation:** نتایج AccessNoxim و GSRC باید در برابر مدل‌های حرارتی/فیزیکی معتبر، workloadهای متنوع و در صورت امکان نمونه سخت‌افزاری سنجیده شوند.
5. **تعارض منابع TSV:** TSV هم‌زمان interconnect، مسیر حرارتی، عنصر حسگر و منبع هزینه area/strain است. تصمیم مشترک درباره تعداد، مکان و نقش TSVها یک مسئله چندفیزیکی و چندهدفه است.
6. **تعمیم‌پذیری:** باید بررسی شود روش‌ها با تعداد tier، topology، power map، workload، process node و محدودیت‌های ساخت متفاوت چه رفتاری دارند.

## 10. ارزیابی تناسب مجموعه برای موضوع درس

اگر موضوع درس «مدارهای مجتمع پرتراکم پیشرفته» و تمرکز کلی 3D-IC باشد، این مجموعه تنوع مناسبی در سطوح فناوری، device، circuit، physical design و architecture دارد.

اگر تمرکز مشخص پروژه **thermal-aware VLSI physical design** باشد، اولویت مطالعه پیشنهادی:
1. O03 — floorplanning
2. O04 — thermal sensing / DTCO
3. O01 — predictive thermal routing
4. O02 — routing with wear-aware TSV selection
5. O05 — M3D process/device context

O05 از نظر اعتبار و نوآوری فناوری بسیار مهم است، اما برای مسئله الگوریتمی floorplanning/routing نقش زمینه‌ای دارد.

## 11. وضعیت تکمیل

| مورد | وضعیت |
|---|---|
| عنوان، DOI، مجله و سال | کنترل‌شده با رکوردهای ناشر/کتاب‌شناختی |
| ژورنالی بودن و Original/Review type | کنترل‌شده |
| Q1 ژورنال | جداگانه در سطح مجله و دسته‌بندی بررسی شود؛ به مقاله نسبت داده نشود |
| تحلیل روش و نتایج | تحلیل اولیه از چکیده و بخش‌های قابل مشاهده ناشر |
| جدول‌ها، فرمول‌ها و جزئیات کامل آزمایش | نیازمند PDF کامل |
| نقد نهایی و بازتولیدپذیری | در انتظار بررسی متن کامل و ضمائم |

## 12. منابع ناشر

- O01: https://www.sciencedirect.com/science/article/pii/S0952197625033652
- O02: https://www.sciencedirect.com/science/article/abs/pii/S0045790625003647
- O03: https://www.sciencedirect.com/science/article/pii/S2214157X25012043
- O04: https://www.sciencedirect.com/science/article/pii/S1359431126013827
- O05: https://www.nature.com/articles/s41586-026-10496-6
- R01: https://www.sciopen.com/article/10.26599/NR.2025.94907225
