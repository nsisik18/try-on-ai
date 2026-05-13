# Wdrobe — AI-Powered Virtual Wardrobe & Fashion Try-On Platform

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.2-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter_3-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Python](https://img.shields.io/badge/Python_3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-008CDD?style=for-the-badge&logo=stripe&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)

> A production-grade, full-stack AI fashion platform built across three independent services: a **Java/Spring Boot REST API** (749 Java source files), a **Flutter mobile app** (iOS & Android, 273 Dart files), and a **Python/FastAPI meteorological microservice**. Users build a digital wardrobe, receive AI-generated outfit combinations, perform AI-driven colour and body-shape analysis, virtually try on clothes against their own photo, explore a social wardrobe feed, manage in-app credits and subscriptions, and receive weather-contextual outfit suggestions backed by ECMWF IFS HRES global forecast data.

---

## Table of Contents

- [Platform Overview](#platform-overview)
- [System Architecture](#system-architecture)
- [Repository Structure](#repository-structure)
- [Backend — Try-On AI API](#backend--try-on-ai-api)
  - [Tech Stack](#backend-tech-stack)
  - [Domain Modules](#domain-modules)
  - [Cross-Cutting Concerns](#cross-cutting-concerns)
  - [Backoffice Panel](#backoffice-panel)
- [Weather Forecast Microservice](#weather-forecast-microservice)
  - [Tech Stack](#weather-tech-stack)
  - [Engineering Highlights](#engineering-highlights)
- [Mobile App — Flutter](#mobile-app--flutter)
  - [Tech Stack](#mobile-tech-stack)
  - [Architecture](#mobile-architecture)
  - [Key Features & Screens](#key-features--screens)
- [Infrastructure & DevOps](#infrastructure--devops)
- [Source Code](#source-code)

---

## Platform Overview

Wdrobe solves the everyday friction of deciding what to wear by bringing production-grade AI directly into the wardrobe. The core product pillars are:

- **Virtual Try-On** — upload a body photo and any clothing image; a custom model hosted on Google Vertex AI renders the garment on the user's figure with photorealistic accuracy.
- **AI Style Analysis** — Gemini-powered colour analysis (seasonal palette profiling) and body-shape analysis deliver personalised style guidance with exportable PDF reports generated via a Thymeleaf → HTML → PDF pipeline.
- **Smart Outfit Generation** — Gemini generates complete outfit combinations from a user's existing wardrobe items, with Cloud Vision handling automatic garment classification at upload time.
- **Weather-Driven Recommendations** — a dedicated ECMWF-backed microservice returns 10-day hourly forecasts at 0.1° resolution, which the backend uses to surface weather-appropriate outfit suggestions for the user's device location.
- **Social Wardrobe Feed** — users can publish their wardrobes, follow each other, discover trending outfits, and interact with combinations through likes, saves, and shares.
- **Monetisation Engine** — a hybrid model combining Stripe one-time credit purchases, RevenueCat mobile subscriptions (App Store & Google Play), and a virtual credit economy that gates AI operations on a per-feature basis.

---

## System Architecture

```mermaid
graph TB
    subgraph Client["Client Layer"]
        IOS["iOS App (Flutter 3)"]
        AND["Android App (Flutter 3)"]
    end

    subgraph TryOnAPI["Try-On AI Backend · Spring Boot 3.2 · Java 17  (749 source files)"]
        direction TB

        subgraph Controllers["Controller Layer"]
            APP_C["App Controllers\nWardrobe · Combinations · AI Analysis\nSocial · Credits · Store · Auth · Notifications"]
            BO_C["Backoffice Controllers\nUser Management · Statistics\nBanners · FAQs · Support · Webhook Replay"]
            GUEST_C["Guest Controllers\nUnauthenticated browsing & wardrobe discovery"]
            WH_C["Webhook Controller\nRevenueCat IAP lifecycle events"]
        end

        subgraph Middleware["Cross-Cutting Concerns (AOP)"]
            JWT["JWT Auth Filter\nFirebase · Google OAuth · Apple Sign-In\nTOTP 2FA · Nano ID"]
            RL["Bucket4j Rate Limiter\nAOP token bucket — 150 req / 30 s per IP"]
            WRAP["Response Wrapping Aspect\nUniform ResponseSuccess envelope"]
            SCHED["ShedLock Distributed Scheduler\nJDBC-backed cluster-safe batch jobs"]
            LOG["LLM Call Logger\nPer-call cost & latency tracking"]
        end

        subgraph Services["Service Layer  (150+ services · 44 Flyway migrations)"]
            AI_SVC["AI Services\nGemini 2.5 Flash / Flash-Lite / Pro Image\nVertex AI · Vision · Fal.ai · Replicate · OpenAI Mod"]
            MEDIA["Media Pipeline\nS3 · CloudFront · GCS\nImage crop · EXIF · HTML→PNG→PDF export"]
            NOTIF["Notification Services\nFCM push · SES v2 email · Twilio SMS OTP"]
            PAYMENT["Payment Services\nStripe · RevenueCat · Google Play Verif."]
            GEO["Geocoding & Location\nHERE API · Hibernate Spatial · JTS geometry"]
        end

        PG[("PostgreSQL\n+ Hibernate Spatial\n+ Flyway · 44 migrations")]
    end

    subgraph WeatherAPI["Weather Microservice · FastAPI · Python 3.11"]
        ECMWF_DL["ECMWF Open Data Client\nIFS HRES GRIB2 · 10-day · 0.1° resolution"]
        CFGRIB["cfgrib + xarray + numpy\nGRIB2 binary parsing — pure array indexing"]
        PHYSICS["Physics Engine\nMagnus formula (RH) · BOM formula (feels-like)\nStep-delta precip · Snowfall detection"]
        CACHE["Atomic GRIB2 Cache\n~311 MB · refreshed every 6 h\nasyncio.Lock prevents duplicate downloads"]
    end

    subgraph GCP["Google Cloud Platform"]
        GEMINI["Gemini API  (google-genai 1.15)\ngemini-2.5-flash / flash-lite / pro-image\nOutfit gen · Style analysis · Feature extraction"]
        VISION["Cloud Vision API  (3.11)\nAuto garment classification & tagging"]
        VERTEX["Vertex AI  (aiplatform)\nVirtual try-on model serving"]
        GCS_B["Cloud Storage\nAI-generated result assets"]
    end

    subgraph AWS["Amazon Web Services"]
        S3["S3 — clothing images & media"]
        CF["CloudFront CDN — image delivery"]
        SES["SES v2 — transactional email"]
    end

    subgraph ThirdParty["Third-Party Services"]
        FCM["Firebase — Auth · FCM · Analytics"]
        STRIPE["Stripe (stripe-java 28.3) — credit packages"]
        RC["RevenueCat — subscriptions & IAP webhooks"]
        TWILIO["Twilio 8.8 — SMS OTP delivery"]
        HERE["HERE Geocoding API — reverse geocoding"]
    end

    IOS & AND -->|"HTTPS REST"| TryOnAPI
    IOS & AND -->|"HTTPS REST"| WeatherAPI
    TryOnAPI --> GCP
    TryOnAPI --> AWS
    TryOnAPI --> ThirdParty
    TryOnAPI <--> PG
    WeatherAPI --> ECMWF_DL
    ECMWF_DL --> CACHE --> CFGRIB --> PHYSICS
    RC -->|"Webhooks"| WH_C
```

---

## Repository Structure

| Repository | Language / Framework | Lines of Code | Role |
|---|---|---|---|
| `try-on-ai-backend` | Java 17 / Spring Boot 3.2 | 749 `.java` files | Core platform REST API — business logic, AI integrations, payments, social graph, backoffice |
| `try-on-ai-mobile` | Dart / Flutter 3 (v1.2.4+35) | 273 `.dart` files | Cross-platform iOS & Android mobile client |
| `wdrobe-weather-api` | Python 3.11 / FastAPI | ~500 lines | Standalone ECMWF weather forecast microservice |

---

## Backend — Try-On AI API

### Backend Tech Stack

| Category | Libraries & Versions |
|---|---|
| **Core** | Spring Boot 3.2.2 · Java 17 · Spring Web MVC · Spring WebFlux (async AI calls) · Spring Security · Spring Data JPA · Spring Validation |
| **Database** | PostgreSQL · Hibernate Spatial (JTS `jts-core` 1.18.2) · Flyway (44 versioned migrations) |
| **Auth** | JJWT 0.11.5 · `java-jwt` 4.2.1 · Firebase Admin SDK 9.4.2 · `google-auth-library-oauth2-http` 1.23.0 · `sign_in_with_apple` flow · TOTP (`googleauth` 1.5.0) · `jnanoid` 2.0.0 |
| **AI / ML** | `google-genai` 1.15.0 (Gemini 2.5 Flash, Flash-Lite, Pro Image) · `google-cloud-vision` 3.11.0 · `google-cloud-aiplatform` (Vertex AI) · Fal.ai REST client · Replicate REST client · OpenAI Moderation API |
| **Cloud Storage** | AWS SDK 1.11 (S3) · AWS CloudFront SDK 2.20 · AWS SES v2 SDK 2.20 · Google Cloud Storage (GCS) |
| **Payments** | `stripe-java` 28.3.0 · RevenueCat webhooks · `google-api-services-androidpublisher` v3 (Google Play purchase verification) |
| **Messaging** | Twilio 8.8.0 (SMS OTP) · Firebase Cloud Messaging (push notifications) |
| **Rate Limiting** | Bucket4j 8.1.0 — AOP-driven per-IP token bucket (150 req / 30 s) |
| **Distributed Scheduling** | ShedLock 5.2.0 — JDBC-backed distributed lock for cluster-safe AI batch jobs |
| **PDF / HTML rendering** | OpenHTMLtoPDF 1.0.10 + PDFBox · Thymeleaf templates · jsoup 1.18.1 |
| **Media** | `metadata-extractor` (image EXIF) · ZXing `javase` (QR/barcode) · custom image crop & resize utilities |
| **Geocoding** | HERE Geocoding API (`HereApiService`) · Hibernate Spatial for geo queries · rate-limited API usage tracking (`GeocodingRateLimitService`) |
| **API Docs** | SpringDoc OpenAPI 2.2.0 (Swagger UI) |
| **Utilities** | Lombok · ModelMapper 3.1.1 · `jnanoid` · Apache Commons CSV & Text · Jackson JSR-310 |

### Domain Modules

**Authentication & Identity**

Multi-provider auth stack: JWT session tokens (JJWT + `java-jwt`), Firebase-backed social login (Google, Apple), phone OTP via Twilio SMS, and TOTP two-factor authentication. The `jnanoid` library generates short nano IDs alongside internal UUIDs for user-facing identifiers. A two-stage security filter chain (`JwtAuthenticationFilter` + `ExceptionHandlerFilter`) handles token validation and structured error propagation before any controller logic executes.

**Wardrobe & Item Management**

`WardrobeItem` and `GuestWardrobeItem` entities model garments with AI-classified metadata — category, colour, season, formality, occasion, and pattern — populated automatically at upload time via Google Cloud Vision. Filtering is implemented with JPA Specifications for composable, type-safe dynamic queries. A `FavoriteItem` system lets users bookmark items across public wardrobes. `GuestService` enables full wardrobe browsing for unauthenticated users before account creation.

**AI Outfit Combinations**

`CombinationGenerationService` assembles multi-image prompts and calls Gemini 2.5 Flash to produce complete outfit suggestions from a user's wardrobe items. Generated combinations are stored with item references (`CombinationItem`) and a rendered composite image written to GCS. Social interactions — likes (`CombinationLike`), saves, reports (`CombinationReport`), and shares — are tracked as first-class activity entities for analytics and moderation. `CombinationPlan` enables calendar-based outfit scheduling. `CombinationRecommendationService` runs background AI recommendation tasks gated by ShedLock.

**AI Analysis Pipeline**

Three distinct Gemini-backed analysis flows share a common image preparation and `LlmCallLog` pipeline:

- **Colour Analysis** — seasonal palette classification (Spring / Summer / Autumn / Winter subtypes) annotated with recommended colours, metals, jewellery, and pattern guidance. Results are persisted as `ColorAnalysis` entities and exportable to PDF via a Thymeleaf → HTML → PDFBox rendering pipeline with embedded colour swatches loaded from `/resources/analysis/color/`.
- **Body Shape Analysis** — a multi-image Gemini prompt determines body shape category and returns tailored style recommendations. Exportable to PDF via `BodyShapeAnalysisExportService`.
- **Feature Extraction** — clothing metadata (fabric, pattern, formality, occasion) inferred by Gemini at item-upload time to enrich wardrobe search and filter metadata.

**Virtual Try-On**

`BasePhoto` entities store user body photos processed through `BasePhotoImageService`. `VertexAiService` calls a custom try-on model deployed on Google Vertex AI, submitting the base photo and garment image as a structured `PredictRequest` and writing the composited result to GCS. Multiple AI model backends are wired in parallel — Vertex AI, Fal.ai (`FalAiService`), and Replicate (`ReplicateService`) — allowing the system to route try-on requests based on availability or per-user feature flags.

**Social Graph**

`FollowService` manages a directed follow graph with follow-request gating for private accounts (`AppUserFollowRequest`). `DiscoverService` powers a paginated discovery feed. `PublicProfileService` exposes wardrobe and combination data for public profiles. `ReportBlockService` handles user safety (content reports and blocks). `ContentModerationService` orchestrates image moderation (Google Vision Safe Search via `GoogleVisionModerationService`) and text moderation (OpenAI Moderation API via `OpenAIModerationService`).

**Credit & Subscription Economy**

A dual-monetisation model operating in parallel:

- **Credits** — `AppUserCredit` / `CreditTransaction` entities track a per-user virtual credit balance. `CreditController` handles Stripe purchases and AI operation deductions. `Bucket4j` enforces per-IP rate limits independently of credit balance.
- **Subscriptions** — `RevenueCatWebhookController` processes App Store and Google Play subscription lifecycle events (purchase, renewal, cancellation, refund) and reconciles them with `AppUserSubscription` state. Stripe (`stripe-java` 28.3) handles direct credit package purchases. Google Play purchase tokens are server-side verified via `google-api-services-androidpublisher`.
- **Extra Rights** — `ExtraRight` / `ExtraRightTransaction` provides a separate entitlement layer for feature-gated capabilities beyond the base subscription tier.

**Weather-Driven Outfit Suggestions**

`WeatherFetchService` and `WeatherApiClient` call the dedicated weather microservice with the user's coordinates. The backend stores `WeatherGridPoint` and `GridPointForecast` entities to cache forecast data at the ECMWF grid-point level, reducing redundant downstream calls for nearby users.

**Notification System**

`AppNotification` entities are created by `AppNotificationService` on social events (new follower, combination like, follow request accepted). `SocialNotificationService` resolves notification content and routes delivery to FCM push, SES v2 email, or no-op based on per-user `AppUserNotificationPreference`. Notification images are resolved and cached by `NotificationImageService`.

### Cross-Cutting Concerns

- **AOP Rate Limiting** — `RateLimiterAspect` intercepts all controller methods via a `@Before` pointcut, maintaining a per-IP `ConcurrentHashMap<String, Bucket>` with zero controller-level boilerplate.
- **Uniform Response Envelope** — `ResponseWrappingAspect` wraps all controller return values in a `ResponseSuccess<T>` envelope automatically; individual endpoints opt out with `@SkipWrapResponse`.
- **Distributed Scheduling** — ShedLock JDBC provider ensures `AiBackfillService` and `ImageDimensionBackfillService` run exactly once across horizontally scaled pods, preventing duplicate AI credit expenditure.
- **LLM Call Logging** — every Gemini invocation is persisted in `LlmCallLog` with model name, call type, and timing — enabling per-feature cost attribution and debugging.
- **Multi-Stage Docker Build** — `eclipse-temurin:17` builder + JRE runtime; `dependency:go-offline` pre-caches Maven dependencies; JVM flags `(-XX:+UseContainerSupport -Xmx300m)` for predictable container memory behaviour.

### Backoffice Panel

A separate controller namespace (`/backoffice/**`) serves an authenticated admin API covering: full user management and activity history, manual subscription overrides, banner and carousel content management, FAQ and support form administration, S3 asset operations, RevenueCat webhook event replay (`RevenueCatWebhookReplayController`), and platform-wide statistics endpoints.

---

## Weather Forecast Microservice

### Weather Tech Stack

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python_3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)

| Layer | Technology |
|---|---|
| **Framework** | FastAPI + Uvicorn (ASGI) |
| **Data source** | ECMWF Open Data (`ecmwf-opendata`) — IFS HRES global model, 0.1° resolution, 10-day horizon |
| **GRIB2 parsing** | `cfgrib` + `xarray` + `numpy` |
| **Response models** | Pydantic v2 — `WeatherResponse` / `HourlyForecast` / `CacheStatus` |
| **Auth** | `X-API-Key` header via FastAPI `APIKeyHeader`; multi-key support through `API_KEYS` env var |
| **Deployment** | Docker multi-stage (`python:3.11-slim` + `libeccodes`) · Railway (`railway.json`) |

### Engineering Highlights

**Single-file GRIB2 cache strategy** — the ECMWF IFS HRES model publishes a ~311 MB GRIB2 file every 6 hours covering all surface parameters globally at 0.1° grid resolution. The service downloads this file once per model run into a persistent cache directory. Every API request for any location then becomes a pure `xarray` array nearest-neighbour lookup — zero per-request network I/O regardless of request volume. This makes the service trivially scalable to arbitrary concurrent location queries.

```mermaid
sequenceDiagram
    participant App as Flutter App
    participant API as FastAPI Service
    participant Cache as GRIB2 Cache (~311 MB)
    participant ECMWF as ECMWF Open Data

    Note over API,ECMWF: Every 6 hours (background task)
    API->>ECMWF: Download IFS HRES run (18Z/12Z/6Z/0Z fallback)
    ECMWF-->>API: GRIB2 file → .tmp path
    API->>Cache: os.replace() atomic swap

    Note over App,Cache: Per location request (zero I/O)
    App->>API: GET /weather?lat=41.01&lon=28.97
    API->>Cache: xarray nearest-point index
    Cache-->>API: 10-day hourly arrays
    API-->>App: WeatherResponse JSON (144+ steps)
```

**Atomic cache swap** — the new GRIB2 file is downloaded to a `.tmp` path and swapped into place with `os.replace()`, ensuring the live file remains readable throughout the download window.

**Async download lock** — a single `asyncio.Lock` prevents concurrent downloads in multi-worker deployments. The first request after startup blocks on the lock; all subsequent requests are served from the in-place file instantly.

**Candidate run fallback** — the download logic probes ECMWF run candidates newest-first (today 18Z → 12Z → 6Z → 0Z → yesterday 18Z), automatically recovering from delayed model publication without operator intervention.

**Computed output variables** — the `/weather` endpoint returns: 2 m temperature (°C, Kelvin conversion), feels-like temperature (Australian BOM formula: `AT = Ta + 0.33·e − 0.70·ws − 4.00`), relative humidity (Magnus formula from dew-point), 10 m wind speed (u/v vector magnitude), total cloud cover (%), step-delta precipitation (mm, accumulated field differencing), and boolean snowfall detection (sf > 0.1 mm threshold).

---

## Mobile App — Flutter

### Mobile Tech Stack

![Flutter](https://img.shields.io/badge/Flutter_3-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=apple&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![RevenueCat](https://img.shields.io/badge/RevenueCat-F50057?style=for-the-badge&logoColor=white)

| Category | Packages |
|---|---|
| **State management** | `provider` 6.1.2 · `get_it` 8.0.3 (compile-time safe DI) |
| **Networking** | `dio` 5.8.0 (JWT interceptor + token refresh) · `jwt_decoder` · `flutter_secure_storage` 9.2.4 |
| **Auth** | `google_sign_in` · `sign_in_with_apple` · `firebase_core` · `firebase_messaging` · `firebase_analytics` |
| **IAP** | `in_app_purchase` · `in_app_purchase_storekit` · `purchases_flutter` 9.10.1 · `purchases_ui_flutter` (RevenueCat Paywall UI) |
| **Media** | `image_picker` · custom-forked `image_cropper` (ardatiftikci fork) · `gal` (gallery save) · `share_plus` · `fullscreen_image_viewer` · `video_player` · `palette_generator` · `flutter_cache_manager` |
| **Charts** | `fl_chart` 0.69.0 — wardrobe analytics & seasonal breakdown |
| **UI / Layout** | `flutter_staggered_grid_view` · `flutter_masonry_view` (Pinterest-style grid) · `carousel_slider` · `flutter_svg` · `google_fonts` · `lottie` 3.3.2 (AI loading animations) · `cached_network_image` |
| **Deep Linking** | `app_links` 6.3.2 — universal links & custom URI scheme |
| **PDF** | `flutter_pdfview` — in-app AI analysis report viewing |
| **Ads & ATT** | `google_mobile_ads` 7.0.0 · `app_tracking_transparency` (iOS ATT prompt) |
| **Localisation** | Flutter ARB-based l10n + `intl` — 6 languages (EN, TR, DE, FR, ES, RU) |
| **Utilities** | `in_app_review` · `package_info_plus` · `device_info_plus` · `webview_flutter` · `timezone` + `flutter_timezone` |

### Mobile Architecture

```mermaid
graph TD
    subgraph View["View Layer  (273 Dart files)"]
        AUTH["Auth Screens\nOnboarding · Email / Social login · Create Profile\nOTP verification · 2FA setup"]
        HOME["Home Feed\nBanner carousel · Discover · Weather outfit banner"]
        WARDROBE["Wardrobe\nMasonry grid · Multi-filter · Item detail\nAdd item with AI classification"]
        COMBO["Combinations\nAI generation wizard · Social feed\nLike · Save · Share · Report"]
        PLANNER["Outfit Planner\nCalendar-based daily scheduling\nCombinationPlan CRUD"]
        PROFILE["Profile\nPublic profile · Follow graph · Stats\nColour & body shape analysis\nSubscription & credits management"]
    end

    subgraph VM["ViewModel Layer  (Provider — 17 ViewModels)"]
        UVM["UserViewModel"]
        WVM["WardrobeViewModel"]
        CVM["CombinationViewModel"]
        BPVM["BasePhotoViewModel"]
        DSCVM["DiscoverViewModel"]
        STVM["StoreViewModel"]
        CRVM["CreditViewModel"]
    end

    subgraph Repo["Repository Layer  (21 Repositories)"]
        WREPO["WardrobeRepository"]
        CREPO["CombinationRepository"]
        BREPO["BasePhotoRepository"]
        LREPO["LocationRepository"]
        UREPO["UserRepository"]
    end

    subgraph Services["Service / Manager Layer"]
        DIO["Dio HTTP Client\nJWT interceptor · silent token refresh"]
        ADM["AdManager\nGoogle Mobile Ads lifecycle"]
    end

    View --> VM
    VM --> Repo
    Repo --> Services
    Services -->|"HTTPS REST"| API["Try-On AI Backend"]
    Services -->|"HTTPS REST"| WEATHER["Weather Microservice"]
```

The app follows MVVM with a Manager layer sitting between repositories and ViewModels for complex business orchestration (e.g., coordinating IAP purchase flow with credit balance refresh and RevenueCat state sync). `GetIt` provides compile-time-safe singleton and factory dependency injection across service and repository layers. All HTTP calls flow through a `Dio` instance with a JWT bearer-token interceptor that silently refreshes tokens on 401 responses.

### Key Features & Screens

- **Virtual Try-On Flow** — multi-step wizard: base photo selection with custom-forked cropper → wardrobe item selection → Lottie AI processing animation → full-screen result display with save-to-gallery and share actions.
- **Colour Analysis** — guided portrait capture → Gemini analysis → seasonal palette result screen with colour swatch grid, recommended metals, jewellery patterns, and in-app PDF export viewer.
- **Body Shape Analysis** — multi-photo submission flow → Gemini analysis → result screen with body-shape category, proportional style tips, and PDF export.
- **Masonry Wardrobe Grid** — `flutter_staggered_grid_view` / `flutter_masonry_view` Pinterest-style layout with composable multi-filter support (category, season, colour, occasion). Custom-forked `image_cropper` ensures standardised garment thumbnails.
- **Outfit Planner** — calendar-based `CombinationPlan` scheduling view with daily outfit assignment and overview.
- **Discovery Feed** — `DiscoverViewModel` drives a paginated feed of public combinations with real-time follow/unfollow graph updates.
- **In-App Purchases** — RevenueCat Paywall UI (`purchases_ui_flutter`) for subscription upgrade flows + native `in_app_purchase` for credit package purchases. Post-transaction state is reconciled with the backend via authenticated API calls.
- **Deep Linking** — `app_links` handles incoming universal links and custom URI scheme routing for shared combinations and public profiles.
- **Multi-Language** — ARB files for EN, TR, DE, FR, ES, RU with `flutter_localizations` runtime switching.

---

## Infrastructure & DevOps

```mermaid
graph LR
    subgraph BuildAndDeploy["Build & Deployment"]
        BE["Spring Boot JAR\neclipse-temurin:17-jre\nMulti-stage Docker build\nAWS EB / ECS + nginx reverse proxy"]
        WA["FastAPI + Uvicorn\npython:3.11-slim + libeccodes\nMulti-stage Docker build\nRailway deployment"]
        MOB["Flutter build\nApp Store (iOS) · Google Play (Android)"]
    end

    subgraph DataLayer["Data Layer"]
        PG2[("PostgreSQL\nHibernate Spatial · JTS geometry\nFlyway — 44 versioned migrations")]
        S3S["AWS S3 + CloudFront CDN\nClothing images · media assets"]
        GCS2["Google Cloud Storage\nAI-generated result assets"]
    end

    subgraph Observability["Observability & Ops"]
        ACT["Spring Actuator\nHealth · metrics endpoints"]
        LLMLOG["LLM Call Log table\nPer-call model · type · latency · cost"]
        SHEDLOCK["ShedLock\nDistributed job coordination"]
        WCACHE["Weather GRIB2 Cache\n/cache · /health · /cache/refresh endpoints"]
    end

    BE & WA --> DataLayer
    BE & WA --> Observability
```

- **Multi-stage Docker builds** across both backend services minimise final image size and separate build-time toolchains from runtime.
- **Flyway** manages 44 incremental SQL migrations with full history, enabling zero-downtime schema evolution.
- **Nginx configuration** (`.platform/nginx/`) is included for AWS Elastic Beanstalk platform hooks.
- **ShedLock** prevents duplicate AI batch-job execution in horizontally scaled backend deployments.
- **Spring Actuator** exposes `/actuator/health` and metrics endpoints. The weather microservice independently exposes `/health`, `/cache`, and `/cache/refresh` operational endpoints.
- **LLM cost attribution** — `LlmCallLog` persists every Gemini call with model name, `LlmCallType` enum, and timing, enabling per-feature AI cost tracking without third-party APM tooling.

---

## Source Code

Source code is proprietary and not publicly available. Commercial rights are retained by the original commissioning company. This repository documents the system architecture, technology decisions, and feature scope for portfolio purposes.

---

<p align="center">
  Built with Java · Dart · Python &nbsp;·&nbsp;
  Powered by Google Gemini 2.5, Vertex AI, Cloud Vision, ECMWF IFS HRES &nbsp;·&nbsp;
  Deployed on AWS & Railway
</p>
