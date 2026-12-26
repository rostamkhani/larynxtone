# منابع رسمی و راهنمای استفاده از آن‌ها

**تاریخ مبنای طرح:** ۱۳ نوامبر ۲۰۲۶  
**دامنه:** دسترس‌پذیری، Android، وب، backend Python، صوت، توسعه با AI و سیاست‌های انتشار

## ۱. نکته دربارهٔ اعتبار منابع

منابع زیر مبنای بررسی اولیه یا پیوند رسمی برای ادامهٔ بررسی‌اند. صفحه‌های آنلاین و سیاست‌های فروشگاه تغییر می‌کنند؛ هنگام پیاده‌سازی یا انتشار باید متن جاری، نسخهٔ dependency و تاریخ آخرین بازبینی دوباره ثبت شود.

«بررسی‌شده در تدوین اولیه» یعنی ابزار خواندن وب در مرحلهٔ برنامه‌ریزی محتوای آن صفحه را بازیابی کرده است؛ به معنی اجرای نمونه‌کد، خواندن تمام زیربخش‌ها یا تأیید انطباق پروژه نیست. «مرجع تکمیلی» منبع پیشنهادی رسمی است و در این مرحله ادعای بازیابی موفق یا آزمون آن مطرح نمی‌شود.

در بازنگری نسخهٔ 0.2، منابع Django/DRF، async، Celery و Channels و صفحهٔ اصلی Next.js بازیابی شدند. این منابع قابلیت framework را توضیح می‌دهند؛ سندی برای ادعای «AI در Python همیشه کد بهتری تولید می‌کند» نیستند. انتخاب backend یک قضاوت مهندسی بر پایهٔ نیازهای این محصول است.

## ۲. Android و دسترس‌پذیری

### R01 — اصول دسترس‌پذیری Android

- [Principles for improving app accessibility](https://developer.android.com/guide/topics/ui/accessibility/principles)
- **نوع:** مستندات رسمی Android؛ بررسی‌شده در تدوین اولیه.
- **کاربرد:** label، role، اهداف لمسی، کنترل سفارشی، نشانه‌های غیررنگی و دسترس‌پذیری media.
- **اثر بر طرح:** هشت ناحیه باید semantics واقعی داشته باشند؛ اندازهٔ هدف لمسی Android با CSS pixel وب یکی نیست.
- **سند مرتبط:** [طراحی Eyes-Free](03-eyes-free-ux-and-accessibility.md).

### R02 — Accessibility در Jetpack Compose

- [Accessibility in Jetpack Compose](https://developer.android.com/develop/ui/compose/accessibility)
- **نوع:** مستندات رسمی Android؛ بررسی‌شده در تدوین اولیه.
- **کاربرد:** semantics، ترتیب traversal، merge/clear و ابزارهای تست.
- **اثر بر طرح:** component استاندارد مسیر اول است؛ `Canvas` یا سطح سفارشی بدون semantics کافی نیست.

### R03 — پخش پس‌زمینه با Media3

- [Background playback with a MediaSessionService](https://developer.android.com/media/media3/session/background-playback)
- **نوع:** مستندات رسمی Android؛ بررسی‌شده در تدوین اولیه.
- **کاربرد:** player، media session، service و کنترل از سیستم.
- **اثر بر طرح:** playback به Activity وابسته نباشد و notification/headset state واحد داشته باشند.
- **سند مرتبط:** [معماری فنی](04-technical-architecture.md).

### R04 — راهنمای معماری Android

- [Guide to app architecture](https://developer.android.com/topic/architecture)
- **نوع:** مستندات رسمی Android؛ بررسی‌شده در تدوین اولیه.
- **کاربرد:** لایهٔ UI/data، repository، state holder، جریان داده و تست.
- **اثر بر طرح:** UDF، ViewModel و repository با persistence متناسب؛ domain layer فقط در صورت نیاز.

## ۳. استاندارد وب و گزینه‌های UI

### R05 — WCAG 2.2

- [Web Content Accessibility Guidelines 2.2](https://www.w3.org/TR/WCAG22/)
- **نوع:** توصیه‌نامهٔ W3C؛ بازیابی در تدوین اولیه، با تمرکز بر معیارهای مرتبط.
- **کاربرد:** معیارهای قابل‌آزمون، نه چک‌لیست زیبایی رابط.

معیارهای مهم برای این محصول:

| معیار | نکتهٔ مرتبط |
|---|---|
| 1.2.1 Audio-only and Video-only (Prerecorded)، سطح A | برای صوت ضبط‌شدهٔ مستقل، جایگزین مناسبِ قابل‌دسترسی لازم است؛ transcript مخفی کافی نیست |
| 1.4.2 Audio Control، سطح A | صدای خودکار طولانی نیازمند کنترل مستقل توقف/مکث یا حجم است؛ autoplay ناگهانی توصیه نمی‌شود |
| 2.1.1 Keyboard، سطح A | عملکردهای اصلی با keyboard قابل‌انجام باشند |
| 2.4.3 Focus Order و 2.4.7 Focus Visible | ترتیب و visibility focus حفظ شوند |
| 2.4.11 Focus Not Obscured (Minimum)، سطح AA | focus پشت overlay یا کنترل sticky پنهان نشود |
| 2.5.7 Dragging Movements، سطح AA | drag اجباری بدون جایگزین تک‌اشاره‌ای نباشد |
| 2.5.8 Target Size (Minimum)، سطح AA | حداقل هدف ۲۴×۲۴ CSS pixel با استثناهای مشخص؛ طراحی این اپ اهداف بزرگ‌تر را ترجیح می‌دهد |
| 3.3.8 Accessible Authentication (Minimum)، سطح AA | آزمون شناختی در احراز هویت باید راه جایگزین/کمک مناسب داشته باشد |

سیاست فعلی عدم نمایش رونوشت، برای کاربران ناشنوا و ادعای انطباق صفحات صوتی محدودیت جدی ایجاد می‌کند. یک خلاصهٔ کوتاه لزوماً معادل کامل صوت نیست. ثبت صادقانهٔ محدودیت، معافیت قانونی یا انطباق خودکار ایجاد نمی‌کند.

### R06 — Accessibility در React Native

- [React Native Accessibility](https://reactnative.dev/docs/accessibility)
- **نوع:** مستندات رسمی framework؛ بررسی‌شده در تدوین اولیه.
- **کاربرد:** مقایسهٔ label، role، state و custom action با پیاده‌سازی بومی.
- **نکته:** این منبع دلیل رد کلی React Native نیست؛ انتخاب Kotlin به Android-first بودن، هستهٔ صوتی و کنترل مستقیم accessibility وابسته است، نه مهارت قبلی تیم.

### R07 — Accessibility در Flutter

- [Flutter Accessibility](https://docs.flutter.dev/ui/accessibility-and-internationalization/accessibility)
- **نوع:** مستندات رسمی framework؛ بررسی‌شده در تدوین اولیه.
- **کاربرد:** مقایسهٔ semantics، فناوری کمکی و release checklist.
- **نکته:** چندسکویی بودن جای آزمون دستگاه واقعی و رفتار هر platform را نمی‌گیرد.

### R08 — Next.js

- [Next.js Documentation](https://nextjs.org/docs)
- **نوع:** مستندات رسمی؛ صفحهٔ اصلی در بازنگری 0.2 بازیابی شد.
- **کاربرد:** routing، server/client component، rendering و metadata.
- **نکتهٔ بررسی:** مسیرهای تخصصی accessibility آزموده‌شده پاسخ 404 دادند؛ به آن‌ها استناد نمی‌شود. صفحهٔ ریشه نقش‌های rendering، routing و metadata را توضیح می‌دهد؛ framework به‌تنهایی انطباق WCAG ایجاد نمی‌کند.

## ۴. Backend و پایگاه داده

### R09 — Kotlin در Spring Boot؛ گزینهٔ قبلی و مقایسه‌ای

- [Spring Boot Kotlin Support](https://docs.spring.io/spring-boot/reference/features/kotlin.html)
- **نوع:** مستندات رسمی Spring؛ بررسی‌شده در تدوین اولیه.
- **کاربرد:** سازگاری Kotlin، serialization، pluginها، coroutine و تست.
- **نکته:** در نسخهٔ 0.2، Spring Boot دیگر backend منتخب نیست. این منبع برای سابقهٔ مقایسه حفظ شده؛ از آن توصیهٔ نصب JVM برای backend فعلی برداشت نشود.

### R10 — PostgreSQL و JSON

- [PostgreSQL JSON Types](https://www.postgresql.org/docs/current/datatype-json.html)
- **نوع:** مستندات رسمی PostgreSQL؛ بررسی‌شده در تدوین اولیه.
- **کاربرد:** تفاوت `json` و `jsonb`، query، index و طراحی سند.
- **اثر بر طرح:** رابطه‌های حساب، follow، report و enforcement relational هستند؛ `jsonb` برای metadata محدود استفاده می‌شود.

### R11 — pgvector

- [pgvector repository and README](https://github.com/pgvector/pgvector)
- **نوع:** مخزن رسمی پروژه؛ بررسی‌شده در تدوین اولیه.
- **کاربرد:** جست‌وجوی exact/approximate، indexها، distance و filtering.
- **نکته:** index برداری به‌تنهایی مجوز محتوا، block، زبان یا کیفیت جست‌وجوی فارسی را حل نمی‌کند؛ benchmark و filter لازم است.

### R12 — NestJS، گزینهٔ مقایسه‌شده

- [NestJS Documentation](https://docs.nestjs.com/)
- **نوع:** مستندات رسمی framework؛ بررسی‌شده در تدوین اولیه.
- **کاربرد:** مقایسهٔ backend TypeScript، module و dependency injection.
- **اثر بر تصمیم:** گزینهٔ معتبر برای backend TypeScript است. انتخاب فعلی Django/DRF به قابلیت‌های آمادهٔ مدل، مدیریت و هم‌زبانی worker وابسته است، نه فرض مهارت قبلی تیم.

## ۵. رسانه و تماس بلادرنگ

### R13 — WebRTC

- [Getting started with WebRTC](https://webrtc.org/getting-started/overview)
- **نوع:** راهنمای رسمی WebRTC؛ بررسی‌شده در تدوین اولیه.
- **کاربرد:** capture، media stream و peer connection.
- **نکته:** signaling محصول، STUN/TURN، consent و ایمنی باید جدا طراحی شوند؛ آشنایی با API تضمین کیفیت شبکه نیست.

### R14 — LiveKit

- [LiveKit Documentation](https://docs.livekit.io/)
- **نوع:** مرجع رسمی؛ مقصد بررسی اولیهٔ معرفی LiveKit به صفحهٔ اصلی مستندات هدایت شد.
- **کاربرد:** SDK، room، participant، WebRTC transport و استقرار.
- **نکته:** احراز سن، matching، report و moderation مسئولیت محصول هستند. قیمت، دسترسی منطقه‌ای و قابلیت encryption باید هنگام انتخاب provider بررسی شوند.

### R15 — Media Source Extensions

- [Media Source API — MDN](https://developer.mozilla.org/en-US/docs/Web/API/Media_Source_Extensions_API)
- **نوع:** مرجع فنی MDN؛ بررسی‌شده در تدوین اولیه، نه مشخصات هنجاری W3C.
- **کاربرد:** buffering، codec/container و adaptive delivery در مرورگر.
- **اثر بر طرح:** progressive audio با HTTP range می‌تواند برای MVP ساده‌تر باشد؛ MSE/HLS به تست سازگاری واقعی نیاز دارند.

### R16 — FFmpeg

- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
- **نوع:** مرجع تکمیلی رسمی؛ در این مرحله بررسی اجرایی نشده است.
- **کاربرد:** probe، transcoding و filterهای رسانه.
- **نکته:** build، codecها، license و sandboxing باید قبل از توزیع/استقرار بررسی شوند. ذکر FFmpeg تأیید خودکار مجوز همهٔ buildها نیست.

## ۶. سیاست‌های انتشار و ایمنی

### R17 — محتوای کاربرساز Google Play

- [User Generated Content Policy](https://support.google.com/googleplay/android-developer/answer/9876937)
- **نوع:** سیاست رسمی Google Play؛ بررسی‌شده در تدوین اولیه.
- **کاربرد:** پذیرش قواعد، تعریف محتوای ممنوع، moderation مؤثر و مستمر، report و block.
- **اثر بر طرح:** گزارش و block بعداً اضافه نمی‌شوند؛ درآمدزایی نباید تولید محتوای نامناسب را تشویق کند.

### R18 — استانداردهای ایمنی کودک

- [Child Safety Standards Policy Guidance](https://support.google.com/googleplay/android-developer/answer/14747720)
- **نوع:** راهنمای رسمی سیاست Google Play؛ بررسی‌شده در تدوین اولیه.
- **کاربرد:** استاندارد منتشرشدهٔ مقابله با CSAE، گزارش درون‌برنامه‌ای، رسیدگی قانونی و نقطهٔ تماس مسئول.
- **نکته:** برنامهٔ اجتماعی یا ناشناس/تصادفی ممکن است حتی با ادعای بزرگسال‌بودن مشمول این الزامات باشد.

### R19 — Families

- [Google Play Families Policies](https://support.google.com/googleplay/android-developer/answer/9893335)
- **نوع:** سیاست رسمی Google Play؛ بررسی‌شده در تدوین اولیه.
- **کاربرد:** audience واقعی، دادهٔ کودک، SDK، تبلیغات و تجربهٔ mixed audience.
- **نکته:** نداشتن حساب برای کودک یا داشتن age gate داخلی لزوماً تعارض کل محصول با سیاست‌ها را حل نمی‌کند. دربارهٔ قابلیت اجتماعی/تماس و گروه سنی باید متن جاری کامل بررسی شود.

## ۷. منابع backend منتخب و گردش کار توسعه

### R20 — Django و چرخهٔ پشتیبانی

- [Django Overview](https://www.djangoproject.com/start/overview/)
- [Supported Django Versions](https://www.djangoproject.com/download/)
- **نوع:** منابع رسمی؛ در بازنگری 0.2 بازیابی شدند.
- **کاربرد:** قابلیت‌های یکپارچه و انتخاب نسخهٔ پشتیبانی‌شده.
- **اثر بر تصمیم:** Django 5.2 LTS با patch امنیتی جاری، هدف اولیهٔ طرح است؛ Python 3.13 و dependencyهای DRF/Celery باید هنگام bootstrap از نظر سازگاری بررسی و pin شوند.
- **محدودیت:** داشتن framework امن، authorization کاربردی یا ایمنی محتوای صوتی را خودکار حل نمی‌کند.

### R21 — Django Admin

- [The Django Admin Site](https://docs.djangoproject.com/en/5.2/ref/contrib/admin/)
- **نوع:** مستندات رسمی؛ بخش معرفی و استفادهٔ داخلی در بازنگری 0.2 بازیابی شد.
- **کاربرد:** ابزار model-centric برای کارکنان قابل‌اعتماد، نه frontend عمومی.
- **اثر بر طرح:** player و workflow پرونده، audit، MFA و محدودیت نقش‌ها جدا طراحی می‌شوند؛ ویرایش مستقیم model مسیر enforcement حساس نیست.

### R22 — Django REST Framework: permission و schema

- [DRF Permissions](https://www.django-rest-framework.org/api-guide/permissions/)
- [DRF Schemas](https://www.django-rest-framework.org/api-guide/schemas/)
- **نوع:** مستندات رسمی؛ در بازنگری 0.2 بازیابی شدند.
- **کاربرد:** تفاوت authentication و authorization و محدودیت permission object در list/create؛ تولید قرارداد OpenAPI.
- **اثر بر طرح:** queryset و service ایجاد نیز سن/block/visibility را کنترل می‌کنند. drf-spectacular پیشنهاد schema است؛ contract، فیلد حساس و client تولیدشده همچنان باید آزموده شوند.

### R23 — async و deployment Django

- [Django Asynchronous Support](https://docs.djangoproject.com/en/5.2/topics/async/)
- [Deployment Checklist](https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/)
- **نوع:** مستندات رسمی؛ در بازنگری 0.2 بازیابی شدند.
- **کاربرد:** ASGI، محدودیت ORM/transaction و middleware؛ `check --deploy`، secret، HTTPS و منع debug production.
- **اثر بر طرح:** async همگانی یا `runserver` production توصیه نمی‌شود؛ request API محل transcoding/STT نیست.

### R24 — Celery و semantics اجرای task

- [Celery Tasks](https://docs.celeryq.dev/en/stable/userguide/tasks.html)
- **نوع:** مستندات رسمی پروژه؛ بخش idempotency، acknowledgement و retry در بازنگری 0.2 بازیابی شد.
- **کاربرد:** workerهای طولانیِ جدا، timeout و مدیریت شکست.
- **اثر بر طرح:** RabbitMQ/Celery exactly-once نمی‌دهند؛ state در PostgreSQL، outbox و reconciliation لازم‌اند. `acks_late` به‌تنهایی همهٔ حالت‌های مرگ worker را حل نمی‌کند.

### R25 — Django Channels

- [Channels Introduction](https://channels.readthedocs.io/en/stable/introduction.html)
- **نوع:** مستندات رسمی پروژه؛ در بازنگری 0.2 بازیابی شد.
- **کاربرد:** WebSocket و eventهای application روی ASGI.
- **اثر بر طرح:** Channels server انتقال صدای تماس نیست؛ مجوز، reconnect و recovery با API/پایگاه داده طراحی می‌شوند.

### R26 — FastAPI؛ گزینهٔ مقایسه‌شده

- [FastAPI Background Tasks](https://fastapi.tiangolo.com/tutorial/background-tasks/)
- **نوع:** مستندات رسمی؛ در بازنگری 0.2 بازیابی شد.
- **کاربرد:** distinction میان task کوچک در process و کار سنگین در queue/worker مستقل.
- **اثر بر تصمیم:** FastAPI گزینهٔ معتبر سرویس سبک/inference است؛ در MVP backend موازی با Django ساخته نمی‌شود. `BackgroundTasks` جای خط لولهٔ durable رسانه را نمی‌گیرد.

### R27 — ابزارهای کیفیت منتخب

- [pytest-django Documentation](https://pytest-django.readthedocs.io/en/latest/)
- [Ruff Documentation](https://docs.astral.sh/ruff/)
- [mypy Documentation](https://mypy.readthedocs.io/en/stable/)
- [Playwright Documentation](https://playwright.dev/docs/intro)
- **نوع:** مراجع تکمیلی رسمی؛ در این مرحله همهٔ این صفحه‌ها بازیابی یا اجرا نشده‌اند.
- **کاربرد:** quality gate طرح توسعه با AI؛ انتخاب آن‌ها جای خروجی واقعی تست یا بازبینی مستقل را نمی‌گیرد.

## ۸. موضوع‌های نیازمند بررسی مستقل

این مجموعه ادعای تحقیق کامل دربارهٔ موضوع‌های زیر ندارد:

- قوانین حفاظت داده و رضایت کودک در هر کشور؛
- ضبط مکالمه و evidence، انتقال بین‌المللی داده و درخواست مقامات؛
- حقوق اثر موسیقی، ضبط، اجرا و مجوز بازنشر؛
- account deletion، rating و سایر سیاست‌های جاری فروشگاه؛
- قرارداد عدم آموزش providerهای AI با صدای کاربر؛
- دسترسی cloud، age assurance و پرداخت در بازار هدف؛
- ارزیابی تخصصی threat model، امنیت API و انطباق دسترس‌پذیری.

مالک حقوقی/فنی باید منبع معتبر، تاریخ بررسی، تصمیم و اثر آن را در [دفتر تصمیم‌ها](08-decisions-and-open-questions.md) ثبت کند.

## ۹. روش به‌روزرسانی منابع

پیش از هر انتشار مهم، URL معتبر، عنوان صفحه، بخش مورد استناد، تاریخ آخرین بررسی، نسخهٔ نرم‌افزار و مسئول بازبینی ثبت شوند. اگر سیاست با طرح تعارض داشت، قابلیت اصلاح یا عرضهٔ آن متوقف شود؛ تغییر label رابط جای انطباق واقعی را نمی‌گیرد.

برای ادعاهای حقوقی به متن کامل رسمی و نظر متخصص رجوع شود؛ خلاصهٔ این فایل یا خروجی ابزار خواندن وب جای آن‌ها نیست.
