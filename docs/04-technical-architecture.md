# معماری فنی پیشنهادی

**وضعیت:** معماری مرجع نسخهٔ 0.2، بازنگری‌شده برای توسعه با AI  
**رویکرد:** ساده، ماژولار، قابل‌آزمون و آمادهٔ رشد بدون توزیع زودهنگام  
**تصمیم اصلی:** backend با Python/Django/DRF؛ Android بومی با Kotlin/Compose؛ وب با TypeScript/Next.js

## ۱. اهداف معماری

معماری باید این ویژگی‌ها را پشتیبانی کند:

- ضبط و پخش قابل‌اعتماد روی Android؛
- تجربهٔ کامل TalkBack و کنترل media سیستم؛
- upload قابل‌ادامه و پردازش امن فایل صوتی؛
- فید، جست‌وجو و گراف اجتماعی با رشد تدریجی؛
- رونوشت مخفی قابل‌کنترل برای جست‌وجو و moderation؛
- جداسازی جدی قابلیت‌های ۱۳+ و ۱۸+ در سمت سرور؛
- تماس صوتی کم‌تأخیر بدون ساخت SFU اختصاصی در MVP؛
- حذف و اعمال policy در database، object storage، CDN و index؛
- مشاهده‌پذیری بدون ثبت محتوای حساس در log؛
- قابلیت تعویض providerهای زیرساخت و AI.

## ۲. تصمیم پلتفرم، مستقل از مهارت قبلی

معیارهای انتخاب، نیازهای واقعی همین محصول و توسعه با کمک AI هستند: کم‌کردن کد اختصاصی، قرارداد روشن، بازخورد سریع تست، قابلیت نگه‌داری، دسترس‌پذیری و هزینهٔ عملیات. فرض آشنایی قبلی با Kotlin، Python یا TypeScript حذف شده است. هیچ زبان یا framework به‌طور عمومی «بهترین برای همه» یا تضمین‌کنندهٔ کدنویسی درست توسط AI نیست.

### ۲.۱ Android: Kotlin و Jetpack Compose

دلایل انتخاب:

- پشتیبانی مستقیم از semantics و TalkBack؛
- کنترل دقیق `AudioManager`، audio focus، routing، Bluetooth و میکروفن؛
- Media3 برای player، media session و playback پس‌زمینه؛
- WorkManager برای upload و کارهای قابل‌تعویق؛
- Coroutines/Flow برای state و جریان‌های ناهم‌زمان؛
- compiler و type system برای گرفتن بخشی از خطاهای کد تولیدشده؛
- کاهش وابستگی به pluginهای واسط در هستهٔ صوتی؛ خود کتابخانه‌ها نیز باید آزموده و نسخه‌بندی شوند.

### ۲.۲ چرا Flutter یا React Native انتخاب اول نیستند؟

هر دو می‌توانند برنامهٔ دسترس‌پذیر بسازند و برای محصول‌های چندسکویی مناسب‌اند. بااین‌حال، مزیت اشتراک UI در این پروژه از هزینهٔ bridgeها و تفاوت platform behavior کمتر است، زیرا:

- Android مقصد نخست است؛
- بخش‌های حیاتی عمیقاً به media، lifecycle و accessibility بومی وابسته‌اند؛
- وب به HTML معنایی مستقل نیاز دارد؛
- iOS هنوز در محدودهٔ نسخهٔ اول نیست.

این تصمیم مطلق نیست؛ پس از تثبیت محصول می‌توان Kotlin Multiplatform را فقط برای مدل‌ها و منطق غیر UI ارزیابی کرد، بدون اجبار به اشتراک رابط.

### ۲.۳ وب: TypeScript، React و Next.js

اهداف وب:

- صفحهٔ عمومی پست، پروفایل و مجموعه؛
- player قابل‌دسترسی و قابل‌اشتراک؛
- جست‌وجوی عمومیِ محتوای مجاز؛
- صفحات سیاست، گزارش و حذف حساب؛
- در فاز بعد dashboard سازنده و ضبط مرورگر.

SSR/metadata در Next.js به اشتراک‌گذاری پیوند و discovery کمک می‌کند. componentهای native HTML بر widgetهای کاملاً سفارشی ترجیح دارند. API وب و Android یک قرارداد دارند ولی view model یا component مشترک ندارند.

React با Vite برای یک وب صرفاً client-side گزینهٔ ساده‌تری بود، ولی صفحهٔ عمومی پست/پروفایل و metadata برای این محصول مهم‌اند؛ بنابراین Next.js انتخاب می‌شود. برای جلوگیری از پیچیدگی اضافی، Next.js مرجع قواعد حساب، سن، محتوا یا matching نیست؛ این قواعد در Django باقی می‌مانند.

### ۲.۴ Backend: Python، Django و Django REST Framework

**انتخاب نهایی backend اصلی:** Python + Django + Django REST Framework (DRF).

این محصول فقط endpoint ندارد؛ هویت، مدل اجتماعی، مجوز، migration، گزارش، audit و مدیریت محتوا نیز می‌خواهد. Django ORM، migrations، authentication پایه و admin را در یک چارچوب استاندارد فراهم می‌کند؛ بنابراین سطح کدی که باید از صفر با AI تولید و نگه‌داری شود کمتر است. API موبایل/وب با DRF عرضه می‌شود و workerهای صوت/STT نیز Python هستند.

| معیار | Python/Django/DRF | Kotlin/Spring Boot | نتیجه برای این پروژه |
|---|---|---|---|
| مدل، migration و مدیریت داخلی | ORM، migration و admin یکپارچه | اکوسیستم قوی؛ UI مدیریت معمولاً ساخت/انتخاب جدا می‌خواهد | Django مسیر کوتاه‌تری برای عملیات اولیه دارد |
| خطاهای تایپی | type hint و ابزار بیرونی؛ runtime validation همچنان لازم | compiler و type system قوی | مزیت Kotlin واقعی است؛ Python به quality gate سخت‌گیرانه نیاز دارد |
| پردازش صوت و AI | اتصال مستقیم به اکوسیستم Python در worker | با SDK/HTTP یا سرویس جدا ممکن است | هم‌زبانی API و worker هزینهٔ اتصال را کاهش می‌دهد |
| هم‌زمانی و CPU | process/worker و native library؛ نباید CPU داخل request بماند | JVM برای workloadهای هم‌زمان/CPU گزینهٔ قوی است | مسیر صوت از CDN/LiveKit است؛ API مالک metadata و مجوز است |
| تولید کد با AI | conventions و قابلیت‌های آماده سطح implementation را کم می‌کنند | AI قادر به تولید این stack نیز هست | ادعای برتری عمومی کیفیت AI نداریم؛ کاهش کد اختصاصی معیار است |
| رشد | ORM، query، cache و scaling باید benchmark شوند | scaling نیز به طراحی و عملیات نیاز دارد | انتخاب زبان جای ظرفیت‌سنجی را نمی‌گیرد |

FastAPI برای API کوچک، async I/O یا سرویس inference مستقل مناسب است. اما برای backend کامل این شبکه باید ORM/migration، مدیریت، هویت و سیاست‌های کاربردی جدا ترکیب شوند؛ در نسخهٔ نخست Django انتخاب می‌شود و **Django و FastAPI هم‌زمان به‌عنوان دو backend محصول ساخته نمی‌شوند**. NestJS/Go نیز گزینه‌های معتبرند، ولی برای این نیازها مزیت لازم برای افزودن stack دیگر ندارند.

### ۲.۵ اجزای ثابت stack سرور

- Python 3.13 به‌عنوان runtime هدف اولیه و Django 5.2 LTS با آخرین patch امنیتی سازگار؛ قبل از bootstrap پشتیبانی و سازگاری DRF/Celery دوباره بررسی و نسخه‌ها pin شوند.
- Django ORM و Django Migrations؛ نه SQLAlchemy/Alembic و نه Flyway/Liquibase برای schema اصلی.
- DRF با serializerهای صریح، permission و queryهای فیلترشده؛ OpenAPI با drf-spectacular.
- Django Admin برای مدیریت داخلی اولیه و viewهای اختصاصی برای جریان پروندهٔ moderation؛ admin جای frontend عمومی نیست.
- Celery و RabbitMQ برای کارهای طولانی؛ PostgreSQL مرجع state و outbox است، نه result/eventهای موقت Celery.
- Redis برای cache، rate counter، matching کوتاه‌عمر و channel layer در صورت نیاز؛ منبع حقیقت محتوا/مجوز نیست.
- Django Channels روی ASGI فقط وقتی event بلادرنگ لازم شد؛ polling محدود برای نسخهٔ ساده مجاز است.
- pytest/pytest-django، Ruff، mypy و lockfile برای کیفیت و بازتولیدپذیری؛ type hint تضمین runtime نیست.

### ۲.۶ محدودیت‌هایی که با Python باید جدی گرفته شوند

- DRF CRUD و transactionهای ORM ابتدا به‌صورت sync و قابل‌آزمون نوشته می‌شوند؛ ASGI به معنی asyncشدن خودکار همهٔ viewها و ORM نیست.
- `transaction.atomic()` در سرویس sync اجرا می‌شود؛ از consumer async با adapter معتبر فراخوانی می‌شود. غیرفعال‌کردن محافظ async با `DJANGO_ALLOW_ASYNC_UNSAFE` راه‌حل نیست.
- transcoding، STT، embedding و محاسبات CPU/GPU در worker مستقل اجرا می‌شوند؛ `async` یا thread به‌تنهایی مشکل CPU/GIL را حل نمی‌کند.
- timeout، query count، N+1، serialization و مصرف حافظه اندازه‌گیری می‌شوند؛ benchmark framework به‌تنهایی پیش‌بینی ظرفیت این محصول نیست.
- schema، static check، constraint پایگاه داده و تست authorization جای ریسک‌های dynamic typing را تا حدی کنترل می‌کنند، نه اینکه آن را حذف کنند.

JDK برای build Android لازم می‌ماند، اما **runtime backend دیگر JVM نیست**. نسخهٔ دقیق JDK/AGP/Compose هنگام bootstrap Android هماهنگ می‌شود.

## ۳. نمای سطح بالا

```mermaid
flowchart LR
    A[Android App] -->|HTTPS / REST| B[Django + DRF API]
    W[Next.js Web] -->|HTTPS / REST| B
    A <-->|WebSocket events| B
    B --> P[(PostgreSQL)]
    B --> R[(Redis)]
    B --> O[Object Storage]
    O --> C[CDN]
    A -->|Signed upload| O
    W -->|Playback| C
    A -->|Playback| C
    B --> Q[RabbitMQ Job Broker]
    Q --> M[Python Celery Media Workers]
    M --> O
    M --> S[STT / Safety Adapters]
    S --> B
    A <-->|WebRTC audio| L[LiveKit SFU / TURN]
    B -->|Short-lived room token| L
    B --> T[Moderation Console]
```

اصل کلیدی: فایل صوتی از API اصلی عبور نمی‌کند. client پس از مجوز server با URL امضاشده مستقیماً به object storage می‌فرستد. API metadata و state machine را کنترل می‌کند.

## ۴. ساختار Android

### ۴.۱ لایه‌ها

```text
app/
core/
  accessibility/
  audio/
  database/
  designsystem/
  model/
  network/
  observability/
  security/
feature/
  auth/
  feed/
  player/
  profile/
  publish/
  search/
  safety/
  settings/
  matching/        # feature-flagged; later phase
```

- **UI layer:** Compose screenها، state holderها و eventهای کاربر؛
- **Domain/use-case layer:** فقط برای قواعدی که چند repository را هماهنگ می‌کنند؛
- **Data layer:** repository به‌عنوان مرجع داده، API، Room و cache؛
- **Platform services:** player، recorder، WorkManager، permission و connectivity.

قواعد وابستگی از feature به interfaceهای `core` است. featureها مستقیم به implementation یکدیگر وابسته نمی‌شوند.

### ۴.۲ الگوی state

- state غیرقابل‌تغییر؛
- unidirectional data flow؛
- `ViewModel` به‌عنوان state holder صفحه؛
- `StateFlow` برای UI state و eventهای مصرف‌نشدنی با الگوی روشن؛
- side effectهای media و navigation پشت interface؛
- state قابل‌بازیابی با `SavedStateHandle` فقط برای دادهٔ غیرحساس؛
- draftهای صوتی در storage محافظت‌شده، نه در bundle.

### ۴.۳ پخش

- AndroidX Media3 `ExoPlayer`؛
- `MediaSessionService` برای playback خارج از Activity؛
- queue واحد به‌عنوان source of truth؛
- اتصال UI با `MediaController`؛
- media notification و فرمان headset؛
- مدیریت audio focus، noisy intent و route changes؛
- ذخیرهٔ progress با debounce و sync idempotent؛
- signed playback URL کوتاه‌عمر یا cookie/token CDN؛
- cache محدود با رعایت حذف و مجوز سنی.

Service پخش نباید business rule دسترسی را حدس بزند؛ entitlement از backend می‌آید و URL منقضی می‌شود.

### ۴.۴ ضبط

پیشنهاد MVP:

- API بومی پایدار با پروفایل 48 kHz؛
- voice به‌صورت mono و music در صورت انتخاب آگاهانه stereo؛
- ذخیرهٔ container موقت مطمئن مانند M4A/AAC بر اساس پشتیبانی دستگاه؛
- meter قابل‌دسترسی برای سکوت و clipping؛
- pause/resume در صورت پشتیبانی معتبر؛ در غیر این صورت segmentهای محلی و merge server-side؛
- foreground indication مطابق سیاست Android برای ضبط طولانی؛
- فایل موقت با نام تصادفی، حداقل permission و پاک‌سازی lifecycle؛
- عدم اعمال denoise مخرب به موسیقی؛ profile پردازش «گفتار» و «موسیقی» جدا.

Codec و bitrate نهایی باید با دستگاه‌های هدف benchmark شوند. ضبط خام دائمی برای MVP هزینه و ریسک حریم خصوصی بالایی دارد.

### ۴.۵ offline و sync

- Room برای metadata، queue، progress و draft manifest؛
- فایل draft در app-private storage؛
- WorkManager برای upload constraint-aware؛
- کلید idempotency برای create/finalize؛
- server timestamp و version برای حل تعارض؛
- tombstone برای حذف و جلوگیری از بازگشت دادهٔ cache؛
- تنظیم «فقط Wi-Fi» و نمایش اندازهٔ upload.

## ۵. ساختار وب

پیشنهاد ماژول‌ها:

```text
app/
  (public)/post/[id]/
  (public)/profile/[handle]/
  (public)/search/
  policies/
  account/
components/
  accessible-player/
  audio-card/
  report-dialog/
lib/
  api/
  auth/
  accessibility/
  telemetry/
```

قواعد:

- Server Component برای دادهٔ عمومی در صورت سود واقعی؛
- Client Component فقط برای player و interaction؛
- URL واقعی برای هر پست و profile؛
- cache key وابسته به visibility و age class؛
- عدم cache اشتراکی پاسخ شخصی؛
- CSP، security header و cookie امن؛
- کنترل media مبتنی بر `<audio>` و Media Session API در صورت پشتیبانی؛
- progressive enhancement و عملکرد پایه بدون gesture پیچیده.

## ۶. Modular Monolith در backend

### ۶.۱ ماژول‌ها

| ماژول | مسئولیت | دادهٔ تحت مالکیت |
|---|---|---|
| Identity | حساب، session، رضایت، age class | account، credential reference، consent |
| Profile | نام کاربری، معرفی و تنظیمات عمومی | profile، handle history |
| SocialGraph | follow، block و رابطه‌ها | follow، block |
| Content | پست، مجموعه، visibility و lifecycle | post، collection، topic |
| Media | upload، asset، variant و پردازش | media asset، job state |
| Feed | candidate generation و ranking | feed cursor، feature snapshot محدود |
| Search | index متنی/برداری و query | search document، embedding reference |
| Safety | report، enforcement، appeal و policy | case، report، action، audit |
| Notification | preference، template و delivery | notification، delivery status |
| Realtime | eventهای client و presence حداقلی | connection metadata کوتاه‌عمر |
| Matching | eligibility، queue و pairing ۱۸+ | match request، session |
| Admin | ابزار عملیاتی با کنترل دسترسی | admin audit و configuration |

هر ماژول package و interface عمومی روشن دارد. دسترسی مستقیم به table ماژول دیگر ممنوع یا با تست معماری کنترل می‌شود. در شروع همه در یک deployable و یک PostgreSQL قرار دارند، اما مالکیت schema منطقی حفظ می‌شود.

### ۶.۲ نگاشت به Django و مرزهای کد

چیدمان پیشنهادی، نقشهٔ آینده است و در این مرحله هنوز کد اجرایی ندارد:

```text
backend/
  pyproject.toml
  manage.py
  config/                 # settings, urls, asgi, celery
  modules/
    identity/
    profiles/
    social_graph/
    content/
    media/
    feed/
    search/
    safety/
    notifications/
    matching/             # later, feature-flagged
  shared/                 # محدود: خطا، observability و outbox
  tests/
```

در هر Django app، `models.py` و `migrations/` صاحب داده‌اند، `services.py` command و transaction را اجرا می‌کند، `selectors.py` queryهای مجاز را متمرکز می‌کند و `api/` شامل serializer/view/permission است. این قرارداد پروژه است، نه الزام خود Django؛ لایهٔ بی‌مصرف یا repository عمومی روی ORM افزوده نمی‌شود.

- custom user model پیش از اولین migration تعیین شود؛ تغییر دیرهنگام آن پرهزینه است.
- قواعد تغییر state در service صریح باشند؛ signal مخفی و admin edit مستقیم، مسیر business action حیاتی نیستند.
- FK بین appها مجاز و مستند است؛ query و تغییر دادهٔ app دیگر از قرارداد مالک عبور می‌کند.
- serializer عمومی فیلدها را صریح whitelist می‌کند؛ `fields = '__all__'` برای مدل دارای transcript، سن یا safety metadata ممنوع است.
- permission سطح object به‌تنهایی list/create را امن نمی‌کند؛ queryset و service ایجاد نیز محدودیت سن، block و visibility را اعمال کنند.
- auth موبایل/OIDC، MFA کارکنان و audit کامل «خودکار از Django» نمی‌آیند؛ ابزار استاندارد مناسب انتخاب و تست می‌شود.

### ۶.۳ ارتباط داخلی و jobهای قابل‌بازیابی

- command هم‌زمان برای consistency ضروری؛
- domain event درون process برای واکنش‌های جدا؛
- transactional outbox برای کارهایی که باید به worker یا provider برسند؛
- consumer idempotent و inbox/deduplication؛
- event schema نسخه‌دار؛
- عدم استفاده از Kafka صرفاً برای مدرن‌بودن.

انتخاب پایه Celery + RabbitMQ است، ترجیحاً broker مدیریت‌شده در production. ثبت تغییر state و outbox در یک `transaction.atomic()` انجام می‌شود و dispatcher پیام را منتشر می‌کند. صرف `transaction.on_commit()` و ارسال به broker، پنجرهٔ از‌دست‌رفتن پیام پس از commit را کامل حل نمی‌کند.

taskها فقط شناسهٔ asset/job را می‌گیرند، نه بایت صوت یا transcript در message. queue پایدار، publish confirmation، retry محدود با backoff، acknowledgement مناسب و workflow شکست/بازبینی لازم‌اند. اجرای تکراری ممکن است؛ claim/constraint/idempotency در PostgreSQL و reconciliation باید اثر تکراری را خنثی کنند. Celery، RabbitMQ یا `acks_late` به‌تنهایی exactly-once ایجاد نمی‌کنند. Redis منبع دائمی jobهای حیاتی انتخاب نمی‌شود.

## ۷. API و قراردادها

### ۷.۱ REST

REST/JSON برای command و queryهای محصول کافی است:

- `/v1/auth/*`
- `/v1/profiles/*`
- `/v1/posts/*`
- `/v1/uploads/*`
- `/v1/feed/*`
- `/v1/search/*`
- `/v1/reports/*`
- `/v1/blocks/*`
- `/v1/matching/*` فقط با feature flag و eligibility

قواعد قرارداد:

- OpenAPI به‌عنوان قرارداد بررسی‌شونده؛
- شناسهٔ opaque، نه ID ترتیبی قابل‌حدس؛
- cursor pagination؛
- RFC 7807/Problem Details یا envelope خطای معادل؛
- `Idempotency-Key` برای create، finalize، report و payment آینده؛
- optimistic concurrency برای ویرایش؛
- server-side authorization روی هر object؛
- versioning تکاملی و دورهٔ deprecation.

در DRF، serializerهای ورودی/خروجی عمومی از serializer کارکنان جدا هستند؛ رونوشت، evidence سن و safety score در response عمومی وجود ندارند. drf-spectacular قرارداد OpenAPI را تولید می‌کند، ولی schema تولیدشده باید validate و برای clientهای Kotlin/TypeScript آزموده شود. TypeScript از JSON دریافت‌شده به‌تنهایی اعتبارسنجی runtime نمی‌سازد؛ boundary validation برای response حساس لازم است.

### ۷.۲ WebSocket

فقط برای eventهای نیازمند latency کم:

- تکمیل پردازش پست؛
- تغییر محدودیت محتوا؛
- وضعیت صف matching؛
- signaling سطح application در صورت نیاز؛
- اعلان داخل برنامه.

WebSocket منبع حقیقت نیست؛ پس از reconnect، client state را با API reconciliation می‌کند. محتوای صوتی ضبط‌شده از WebSocket عبور نمی‌کند.

اجرای انتخابی با Django Channels روی ASGI و `channels-redis` برای broadcast چند process است. auth، origin، expiry و مجوز هر subscription بررسی می‌شوند؛ تأیید اتصال اولیه مجوز همیشگی برای هر event نیست. disconnect یا از‌دست‌رفتن event با fetch مجدد state بازیابی می‌شود. برای MVP ساده، polling محدودِ وضعیت پردازش می‌تواند پیش از افزودن WebSocket استفاده شود.

## ۸. مدل دادهٔ سطح بالا

موجودیت‌های اصلی:

```text
Account --1:1--> Profile
Account --N:M--> Account (Follow)
Account --N:M--> Account (Block)
Profile --1:N--> Post
Post --1:1--> AudioTitleAsset
Post --1:1--> AudioBodyAsset
Post --N:M--> Topic
Post --1:N--> ModerationDecision
Post --1:N--> Report
MediaAsset --1:N--> MediaVariant
Post --1:1--> HiddenTranscript
HiddenTranscript --1:N--> SearchEmbedding
Account --1:N--> ConsentRecord
Account --1:N--> Enforcement
MatchSession --N:2--> Account
```

### قواعد پایگاه داده

- رابطه‌های هویتی، اجتماعی، گزارش و enforcement در ستون‌ها و tableهای relational؛
- foreign key، unique constraint و check constraint واقعی؛
- `jsonb` فقط برای metadata کم‌ساختار مانند نتیجهٔ خام provider یا تنظیمات نسخه‌دار؛
- فیلدهایی که query، constraint یا گزارش عملیاتی می‌خواهند از JSON خارج شوند؛
- UUIDv7 یا شناسهٔ sortable opaque پس از ارزیابی کتابخانه؛
- migration فقط با Django Migrations؛ فایل تولیدشده توسط AI یا `makemigrations` پیش از اجرا بازبینی شود و تغییر داده/schema پرخطر به الگوی expand–migrate–contract تقسیم شود؛
- زمان‌ها UTC و نمایش بر اساس locale؛
- soft delete تنها جایی که نیاز audit دارد؛ حذف حریم خصوصی workflow جدا دارد.

### داده‌های حساس جدا

- age assurance evidence؛
- رونوشت و safety score؛
- report narrative؛
- admin audit؛
- token و session.

دسترسی این داده‌ها با role و purpose محدود می‌شود. «قرارداشتن در همان database» به معنی دسترسی یکسان نیست.

فیلتر queryset، permission object، service command و serializer چهار مرز جدا هستند. endpoint عمومی نباید همهٔ مدل را export کند و client حق تصمیم‌گیری نهایی دربارهٔ مجوز، سن یا حذف را ندارد.

## ۹. جریان انتشار صوت

```mermaid
sequenceDiagram
    participant C as Android Client
    participant A as API
    participant O as Object Storage
    participant Q as Job Queue
    participant M as Media Worker
    participant S as STT/Safety

    C->>A: Create draft + metadata + idempotency key
    A-->>C: Draft ID + signed multipart upload
    C->>O: Upload encrypted-in-transit chunks
    C->>A: Finalize upload (object key, checksum)
    A->>O: Verify object, size and checksum
    A->>Q: MediaProcessingRequested via outbox
    Q->>M: Process quarantined asset
    M->>M: Probe, validate, transcode, normalize
    M->>O: Write playback variants
    M->>S: Speech-to-text and safety analysis
    S-->>M: Transcript + confidence + signals
    M->>A: Processing result
    A->>A: Apply policy / moderation state
    A-->>C: Ready, review-needed or rejected event
```

### state machine پیشنهادی

`DRAFT → UPLOADING → UPLOADED → QUARANTINED → PROCESSING → REVIEW_PENDING/READY → PUBLISHED`

حالت‌های پایانی/جانبی:

`FAILED_RETRYABLE`، `FAILED_FINAL`، `REJECTED`، `UNPUBLISHED`، `DELETED`، `LEGAL_HOLD`.

Client هیچ‌گاه صرف دریافت HTTP 200 برای upload را «منتشر شد» اعلام نمی‌کند.

## ۱۰. خط لولهٔ media

### ۱۰.۱ اعتبارسنجی

- بررسی magic bytes با ابزار probe، نه extension؛
- محدودیت اندازه و مدت بر اساس policy؛
- رد container یا stream غیرمنتظره؛
- حذف metadata غیرضروری دستگاه/مکان؛
- scan امنیتی و اجرای worker در sandbox؛
- checksum و ثبت lineage asset؛
- جلوگیری از decompression bomb و parser abuse.

### ۱۰.۲ مشتق‌های پخش

پیشنهاد MVP پس از benchmark:

- نگه‌داری original به‌صورت private و با retention مشخص؛
- variant پایه AAC-LC در M4A برای سازگاری گستردهٔ Android/web؛
- variant Opus برای clientهای پشتیبانی‌شده در صورت صرفهٔ پهنای باند؛
- HTTP range از CDN برای پست‌های کوتاه؛
- HLS فقط اگر طول محتوا، adaptive delivery یا عملیات مقیاس آن را توجیه کند؛
- waveform عددی کم‌دقت فقط برای navigation، نه تصویر اجتماعی؛
- loudness normalization غیرمخرب بر اساس تست؛ هدف اولیه‌ای مانند حدود ‎-16 LUFS صرفاً نقطهٔ آزمایش است، نه عدد مقدس؛
- true-peak limiting محافظه‌کارانه؛
- profile جدا برای گفتار و موسیقی.

از re-encode زنجیره‌ای جلوگیری می‌شود؛ همهٔ variantها از منبع معتبر ساخته می‌شوند.

## ۱۱. STT، جست‌وجو و AI

### ۱۱.۱ adapter قابل‌تعویض

interface داخلی باید provider-agnostic باشد:

```text
transcribe(asset, languageHint, contentType)
  -> segments[startMs, endMs, text, confidence, language]
```

provider نباید مستقیماً تصمیم enforcement بگیرد. خروجی آن یک signal با confidence و provenance است.

### ۱۱.۲ فارسی

خط لولهٔ index می‌تواند:

- «ی/ي» و «ک/ك» را در نسخهٔ جست‌وجو نرمال کند؛
- نیم‌فاصله و فاصله را برای matching مدیریت کند؛
- متن اصلی provider را برای audit جدا نگه دارد؛
- code-switching فارسی/انگلیسی را ثبت کند؛
- کیفیت را به تفکیک لهجه، جنس صدا، نویز و نوع محتوا بسنجد؛
- برای آواز confidence پایین‌تر را انتظار داشته باشد.

### ۱۱.۳ جست‌وجو

نسخهٔ اول:

- PostgreSQL full-text/trigram برای handle، topic و متن نرمال‌شده؛
- pgvector برای similarity معنایی محدود؛
- filter relational برای سن، visibility، block و moderation **پیش یا همراه retrieval**؛
- ranking ترکیبی lexical، semantic، تازگی و کیفیت؛
- index async با version و امکان حذف فوری.

وقتی corpus، latency، facet، typo tolerance یا عملیات ranking فراتر رفت، OpenSearch/Elasticsearch یا موتور تخصصی ارزیابی می‌شود. انتقال زودهنگام پیچیدگی عملیاتی غیرضروری است.

### ۱۱.۴ حریم خصوصی AI

- اطلاع‌رسانی روشن دربارهٔ تولید رونوشت مخفی؛
- قرارداد عدم آموزش provider بر دادهٔ کاربر در صورت استفادهٔ ابری؛
- region و retention قابل‌انتخاب؛
- عدم log متن کامل؛
- حذف transcript و embedding همراه با حذف محتوا، مگر الزام قانونی مستند؛
- human review برای enforcement شدید؛
- benchmark مستقل پیش از تعویض مدل.

## ۱۲. فید

فید در شروع یک سرویس ساده در monolith است:

1. candidate از follow، topic، editorial و exploration؛
2. حذف block، محدودیت سن، enforcement و محتوای شنیده‌شدهٔ نزدیک؛
3. scoring چندهدفه؛
4. diversity pass؛
5. cursor و explanation code داخلی.

مدل ML سنگین برای MVP لازم نیست. rule-based ranking قابل‌توضیح، آزمایش A/B محدود و guardrail ایمنی مناسب‌تر است. featureهای حساس وارد مدل نمی‌شوند.

## ۱۳. تماس زنده و matching

### ۱۳.۱ LiveKit/WebRTC

برای MVP تماس، LiveKit Cloud یا deployment مدیریت‌شده ترجیح دارد:

- SDK Android و JavaScript؛
- SFU، WebRTC و مدیریت TURN؛
- telemetry کیفیت تماس؛
- room و participant primitives؛
- امکان self-host در آینده.

LiveKit مسئول business rule نیست. backend همچنان این موارد را کنترل می‌کند:

- eligibility سنی؛
- matching؛
- block و enforcement؛
- صدور token کوتاه‌عمر با room دقیق؛
- consent؛
- report و retention؛
- feature flag و kill switch.

### ۱۳.۲ جریان matching

```mermaid
sequenceDiagram
    participant U as User
    participant A as Backend
    participant R as Redis Queue
    participant L as LiveKit

    U->>A: Join queue(topic, language, mode)
    A->>A: Verify 18+, consent, enforcement, limits
    A->>R: Add ephemeral request with expiry
    A->>R: Atomic compatible match
    R-->>A: Pair
    A->>L: Create/reuse private room
    A-->>U: Match proposal (microphone still off)
    U->>A: Accept
    A-->>U: Short-lived scoped token
    U->>L: Connect WebRTC
```

نیازهای شبکه:

- STUN برای کشف مسیر؛
- TURN برای شبکه‌هایی که اتصال مستقیم ممکن نیست؛
- فرض هزینهٔ relay در مدل مالی؛
- adaptive bitrate، jitter buffer و packet loss metric؛
- region نزدیک بازار هدف؛
- token غیرقابل‌استفاده برای room دیگر.

ضبط تماس پیش‌فرض نیست. اگر برای ایمنی نمونه‌برداری یا evidence لازم شد، رضایت، قانون محلی، رمزگذاری، دسترسی و retention باید پیش از پیاده‌سازی تعیین شوند.

## ۱۴. امنیت

### کنترل‌های پایه

- TLS همه‌جا و encryption at rest در storage managed؛
- OAuth/OIDC یا سامانهٔ احراز هویت استاندارد؛ عدم ساخت primitive رمزنگاری؛
- refresh token rotation و revoke؛
- MFA اجباری برای admin و moderator؛
- RBAC/ABAC با least privilege؛
- rate limit بر account، device signal، IP و action با رعایت false positive؛
- signed upload محدود به object key، اندازه، content type و زمان؛
- signed playback کوتاه‌عمر؛
- WAF و bot protection قابل‌دسترسی؛
- dependency scanning، SAST، secret scanning و SBOM؛
- audit append-oriented برای اقدامات حساس؛
- backup رمزگذاری‌شده و restore drill.

کنترل‌های مخصوص Django/DRF:

- `DEBUG=False`، `ALLOWED_HOSTS` محدود، secret خارج از repository و `check --deploy` با تنظیمات production؛ `runserver` برای production نیست.
- وب same-origin با cookie امن/HttpOnly و CSRF متناسب طراحی شود؛ CORS محدود، جای CSRF یا authorization نیست.
- در وب، proxy/BFF فقط انتقال درخواست و مدیریت امن session است؛ قواعد دامنه در Django باقی می‌مانند. auth موبایل از provider/کتابخانهٔ استاندارد با expiry و revoke استفاده می‌کند.
- نرخ‌محدودسازی DRF به‌تنهایی دفاع کامل DoS یا سقف دقیق هم‌زمانی نیست؛ gateway و کنترل atomic عملیات پرخطر نیز لازم‌اند.
- در Django Admin، staff/superuser پیش‌فرض نقش‌های دقیق safety و MFA را خودکار ایجاد نمی‌کنند؛ دسترسی کمینه، audit اختصاصی و service-based action لازم است.
- ORM raw query، HTML سفارشی و URL فایل همچنان باید امن استفاده شوند؛ داشتن Django تضمین حذف همهٔ injection یا نشت داده نیست.

### تهدیدهای خاص صوت

- فایل مخرب یا parser exploit؛
- prompt injection در transcript برای ابزارهای AI؛
- voice cloning و جعل هویت؛
- replay یک صدای رضایت یا age check؛
- استخراج انبوه فایل از CDN؛
- تشخیص هویت زیستی از صدای «ناشناس»؛
- covert channel در metadata؛
- آزار لحظه‌ای در تماس.

مدل تهدید در سند ایمنی تکمیل می‌شود. هیچ خروجی مدل یا transcript به‌عنوان command اجرایی اعتماد نمی‌شود.

## ۱۵. مشاهده‌پذیری

### telemetry فنی

- trace از finalize upload تا publish؛
- queue lag و retry؛
- زمان transcoding و STT؛
- CDN hit، startup latency و playback error؛
- call setup، RTT، jitter، packet loss و TURN ratio؛
- database latency و pool saturation؛
- error budget برای API و media pipeline.

### قواعد log

- correlation ID و شناسهٔ opaque؛
- عدم ثبت token، URL امضاشده، transcript، متن گزارش یا صدای کاربر؛
- redaction خودکار و آزمون آن؛
- دسترسی log نقش‌محور و retention کوتاه؛
- metric با cardinality کنترل‌شده؛
- alert بر نشانهٔ کاربرمحور، نه هر exception منفرد.

OpenTelemetry برای trace/metric/log correlation توصیه می‌شود و backend vendor می‌تواند بعداً انتخاب شود.

## ۱۶. استقرار و محیط‌ها

محیط‌های جدا:

- local با asset مصنوعی؛
- test/CI؛
- staging بدون دادهٔ production؛
- production؛
- محیط امن moderation در صورت نیاز.

پیشنهاد شروع:

- containerهای immutable؛
- managed PostgreSQL و object storage؛
- Infrastructure as Code؛
- migration با راهبرد expand–contract، backup و مسیر بازگشت برنامه؛ downgrade خودکار داده همیشه امن یا ممکن نیست؛
- blue/green یا canary برای تغییر پرریسک؛
- feature flag server-side برای matching و AI؛
- secret manager؛
- region اولیه نزدیک کاربران پس از بررسی حقوق داده.

API/Channels با ASGI server production-ready مانند Uvicorn و replica/processهای اندازه‌گیری‌شده اجرا می‌شوند؛ CRUDهای sync DRF همچنان sync هستند. Celery workerها deploy/process جدا دارند و jobهای طولانی رسانه از اعلان‌های کوتاه جدا route می‌شوند. resource limit برای FFmpeg و inference لازم است. Redis، RabbitMQ و PostgreSQL credential و شبکهٔ دسترسی محدود دارند.

Kubernetes برای MVP الزام نیست. یک platform managed یا container service ساده‌تر می‌تواند هزینهٔ عملیاتی را کاهش دهد.

## ۱۷. مقیاس‌پذیری و زمان جداسازی سرویس

ماژول فقط وقتی جدا می‌شود که شواهدی مانند موارد زیر وجود داشته باشد:

- نیاز scaling مستقل پایدار؛
- blast radius نامناسب؛
- الزامات امنیتی/داده‌ای متفاوت؛
- cadence استقرار مستقل تیم مالک؛
- runtime متفاوت ضروری؛
- گلوگاه اندازه‌گیری‌شده که در monolith حل نمی‌شود.

اولین نامزدهای احتمالی جداسازی:

1. media worker؛ از ابتدا process جداست؛
2. notification delivery؛
3. search indexing؛
4. feed generation؛
5. matching/realtime.

Identity، safety و core transaction بدون دلیل قوی نباید زود تقسیم شوند.

## ۱۸. هزینه‌های اصلی

هزینه باید بر واحدهای زیر اندازه‌گیری شود:

- دقیقهٔ صوت ذخیره‌شده؛
- دقیقهٔ صوت منتقل‌شده از CDN؛
- دقیقهٔ STT؛
- دقیقهٔ تماس و درصد TURN relay؛
- زمان human moderation؛
- embedding و index؛
- backup و egress؛
- اعلان و verification حساب.

ابزار هزینه باید تفاوت گفتار کوتاه، موسیقی با bitrate بالاتر و تماس زنده را نشان دهد. قیمت providerها در سند ثابت نمی‌شود چون تغییرپذیر است.

## ۱۹. تست معماری

- unit برای domain rule و eligibility؛
- architecture test برای مرز moduleها؛
- contract test OpenAPI؛
- integration با PostgreSQL/Redis/object emulator از طریق Testcontainers؛
- property test برای state machine و idempotency؛
- media corpus سالم و مخرب؛
- load test upload finalize، feed و signed URL؛
- network shaping برای player و WebRTC؛
- chaos محدود برای worker retry و provider outage؛
- restore test و CDN purge test؛
- accessibility test مستقل در client.

ابزارهای کیفیت پایه:

- Python: pytest/pytest-django و DRF test client؛ Ruff برای lint/format و mypy برای type checking؛ type stub یا استثناهای محدود و مستند برای ORM.
- integration: PostgreSQL واقعی در CI و Testcontainers Python یا service container؛ SQLite جای آزمون constraint/vector/search PostgreSQL نیست.
- task: تست unit و تست با broker/worker واقعی؛ حالت eager Celery رفتار قطع process و redelivery را اثبات نمی‌کند.
- وب: TypeScript strict، lint، unit component و Playwright برای مسیرهای اصلی و keyboard.
- Android: Gradle build، unit و instrumentation/Compose semantics؛ TalkBack، Bluetooth و lifecycle روی دستگاه واقعی.
- قرارداد: validation و diff OpenAPI، regenerate client با generator pinشده و تست فیلدهای حساس/مجوز.

فرمان و quality gate هر task در [روش توسعه با AI](09-ai-assisted-development.md) تعریف می‌شود. خروجی تست هنوز وجود ندارد؛ این سند برنامهٔ آزمون است، نه گزارش قبولی برنامه.

## ۲۰. تصمیم‌های فنی باز

- provider cloud و region؛
- روش احراز هویت اصلی بازار فارسی؛
- provider مدیریت‌شدهٔ RabbitMQ و تنظیمات retry/ack بر اساس workload؛ ابزار migration با Django تثبیت شده است؛
- LiveKit Cloud یا deployment مدیریت‌شدهٔ دیگر؛
- STT ابری، self-hosted یا ترکیبی؛
- profile دقیق codec/bitrate؛
- retention original و transcript؛
- موتور جست‌وجوی اختصاصی در چه آستانه‌ای؛
- ابزار feature flag و observability؛
- age assurance provider برای بازارهای عرضه.

هر انتخاب باید با ADR، threat/privacy review، هزینه و مسیر خروج از vendor ثبت شود.

## ۲۱. اصولی که نباید شکسته شوند

- client مرجع مجوز سنی نیست.
- Redis منبع حقیقت حساب، پست یا enforcement نیست.
- URL دائمی عمومی برای فایل خصوصی صادر نمی‌شود.
- transcript در log یا API عمومی قرار نمی‌گیرد.
- فایل قبل از quarantine و processing منتشر نمی‌شود.
- تماس بدون token کوتاه‌عمر و eligibility server-side آغاز نمی‌شود.
- block فقط فیلتر UI نیست؛ در query، feed، search و matching اعمال می‌شود.
- microservice جای مرزبندی دامنه را نمی‌گیرد.
- AI تصمیم نهایی enforcement شدید را بدون مسیر human review نمی‌گیرد.

## ۲۲. منابع مرتبط

مستندات رسمی Django/DRF، async و deployment، Celery، Channels، Android Architecture، Media3، Compose Accessibility، PostgreSQL، pgvector، WebRTC و LiveKit در [فهرست منابع](references.md) آمده‌اند. انتخاب قبلی Spring Boot تنها برای سابقهٔ مقایسه نگه‌داری شده است.
