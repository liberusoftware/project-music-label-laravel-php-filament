# project-music-label-laravel-php-filament

Liberu Music Label — Laravel 13 + PHP 8.5 + Filament 5 + Livewire 4 record label operations, catalog, rights, royalties, and distribution host.

> **Status:** Provisioned application host repository. Liberu Music Label is an independent record label & rights/royalty management platform that complements [Liberu Music DAW](https://github.com/liberusoftware/documentation/blob/main/projects/music/README.md) via explicit release-handoff contracts without modifying the DAW.

## Host References
- **Boilerplate foundation:** [`project-boilerplate-laravel-php-filament`](https://github.com/liberusoftware/project-boilerplate-laravel-php-filament)
- **Technology specification:** [Wayfinder / Technology Spec](https://github.com/liberusoftware/documentation/blob/main/projects/music-label/TECHNOLOGY-IMPLEMENTATION.md)

## Documentation & Specifications
- [Liberu Music Label Overview](https://github.com/liberusoftware/documentation/blob/main/projects/music-label/README.md)
- [Product & Functional Scope](https://github.com/liberusoftware/documentation/blob/main/projects/music-label/MUSIC-LABEL.md)
- [Architecture & Domain Boundaries](https://github.com/liberusoftware/documentation/blob/main/projects/music-label/ARCHITECTURE.md)
- [Module Reuse & Contract Extensions](https://github.com/liberusoftware/documentation/blob/main/projects/music-label/REUSE-AND-CONTRACTS.md)
- [Technology Implementation Specifications](https://github.com/liberusoftware/documentation/blob/main/projects/music-label/TECHNOLOGY-IMPLEMENTATION.md)
- [Implementation Roadmap](https://github.com/liberusoftware/documentation/blob/main/projects/music-label/IMPLEMENTATION-PLAN.md)
- [All Liberu Products & Technologies](https://github.com/liberusoftware/documentation/blob/main/TECHNOLOGIES.md)

## Liberu Music Label Technology Repositories

| Technology | Repository | Role |
| --- | --- | --- |
| Laravel Php Filament | [`project-music-label-laravel-php-filament`](https://github.com/liberusoftware/project-music-label-laravel-php-filament) | Laravel 13 + PHP 8.5 + Filament 5 + Livewire 4 record label operations, catalog, rights, royalties, and distribution host. |
| Laravel Api | [`project-music-label-laravel-api`](https://github.com/liberusoftware/project-music-label-laravel-api) | Laravel 13 + PHP 8.5 shared OpenAPI 3.1 API backend for label, artist, A&R, and distribution clients. |
| Laravel Inertia React | [`project-music-label-laravel-inertia-react`](https://github.com/liberusoftware/project-music-label-laravel-inertia-react) | Laravel + Inertia 3 + React 19.2 label operations and artist workspace. |
| Laravel Inertia Vue | [`project-music-label-laravel-inertia-vue`](https://github.com/liberusoftware/project-music-label-laravel-inertia-vue) | Laravel + Inertia 3 + Vue 3 label operations and artist workspace. |
| Laravel Rust | [`project-music-label-laravel-rust`](https://github.com/liberusoftware/project-music-label-laravel-rust) | Full-stack Laravel Rust (Axum/Tokio/SQLx + Filament + Inertia 3) record label host. |
| Laravel Go | [`project-music-label-laravel-go`](https://github.com/liberusoftware/project-music-label-laravel-go) | Full-stack Laravel Go (net/http/Chi/pgx + Filament + Inertia 3) record label host. |
| Next React | [`project-music-label-next-react`](https://github.com/liberusoftware/project-music-label-next-react) | Independent Next.js + React web application for label storefronts, artist portals, and press kits. |
| Nuxt Vue | [`project-music-label-nuxt-vue`](https://github.com/liberusoftware/project-music-label-nuxt-vue) | Independent Nuxt 4 + Vue SSR web application for label storefronts and artist portals. |
| Mobile React | [`project-music-label-mobile-react`](https://github.com/liberusoftware/project-music-label-mobile-react) | React Native + Expo iOS/Android client for artists, managers, and A&R. |
| Mobile Flutter | [`project-music-label-mobile-flutter`](https://github.com/liberusoftware/project-music-label-mobile-flutter) | Flutter + Dart iOS/Android client for artists, managers, and A&R. |
| Dart Mobile | [`project-music-label-dart-mobile`](https://github.com/liberusoftware/project-music-label-dart-mobile) | Separately versioned Dart mobile host consuming Liberu Music Label APIs. |
| Dart Desktop | [`project-music-label-dart-desktop`](https://github.com/liberusoftware/project-music-label-dart-desktop) | Dart desktop catalog, DDEX delivery, and royalty operations workstation. |

<!-- presentation-family:begin -->
## Project family and presentation options

This repository hosts **Music Label with Laravel and Filament**. A&R, catalog/ISRC/UPC, rights/splits, DDEX distribution, sync publishing and royalties. Its existing installation instructions and manifests govern this application. The other presentations are independent skeletons derived from their matching Boilerplate foundation; repository availability does not establish product feature parity.

### Other Laravel and Filament projects

| Project | Scope |
| --- | --- |
| [Boilerplate](https://github.com/liberusoftware/project-boilerplate-laravel-php-filament) | Shared application foundation and module composition |
| [Accounting ERP](https://github.com/liberusoftware/project-accounting-erp-laravel-php-filament) | Ledgers, tax, reporting and finance workflows |
| [Automation](https://github.com/liberusoftware/project-automation-laravel-php-filament) | AI gateways, approvals, rules and integrations |
| [Billing](https://github.com/liberusoftware/project-billing-laravel-php-filament) | Subscriptions, pricing, payments and provisioning |
| [Browser Game](https://github.com/liberusoftware/project-browser-game-laravel-php-filament) | Game worlds, players and community workflows |
| [CMS](https://github.com/liberusoftware/project-cms-laravel-php-filament) | Content authoring, publishing and delivery |
| [Control Panel](https://github.com/liberusoftware/project-control-panel-laravel-php-filament) | Infrastructure and hosting operations |
| [CRM](https://github.com/liberusoftware/project-crm-laravel-php-filament) | Relationships, sales pipelines and customer service |
| [Ecommerce](https://github.com/liberusoftware/project-ecommerce-laravel-php-filament) | Catalogs, checkout, orders and fulfillment |
| [Enterprise SAP](https://github.com/liberusoftware/project-enterprise-sap-laravel-php-filament) | Enterprise workspace and cross-product orchestration |
| [Genealogy](https://github.com/liberusoftware/project-genealogy-laravel-php-filament) | Family trees, research, evidence and collaboration |
| [Healthcare (Liberu Health)](https://github.com/liberusoftware/project-healthcare-laravel-php-filament) | Clinical, hospital, pharmacy, laboratory, pharma, patient, doctor and health ERP workflows |
| [Liberu Platform](https://github.com/liberusoftware/project-liberu-official-laravel-php-filament) | Official sites, staff applications and platform composition |
| [Maintenance](https://github.com/liberusoftware/project-maintenance-laravel-php-filament) | Assets, work orders, schedules and field operations |
| [Music DAW](https://github.com/liberusoftware/project-music-daw-laravel-php-filament) | Composition, recording, sequencing and audio production |
| [Real Estate](https://github.com/liberusoftware/project-real-estate-laravel-php-filament) | Listings, sales, lettings and agency operations |
| [Social Network](https://github.com/liberusoftware/project-social-network-laravel-php-filament) | Profiles, feeds, communities and moderation |

### Other presentations for Music Label

- [Laravel · API](https://github.com/liberusoftware/project-music-label-laravel-api): Shared OpenAPI 3.1 HTTP backend for independently deployed web, mobile and desktop clients.
- [Laravel · Inertia · Vue](https://github.com/liberusoftware/project-music-label-laravel-inertia-vue): Laravel routes and sessions with Vue pages over the Inertia protocol.
- [Laravel · Inertia · React](https://github.com/liberusoftware/project-music-label-laravel-inertia-react): Laravel routes and sessions with React pages over the Inertia protocol.
- [Laravel · Rust](https://github.com/liberusoftware/project-music-label-laravel-rust): Full-stack Rust (`laravel-rust` / Axum / Tokio / SQLx) with Filament Rust and Inertia 3 React reuse.
- [Laravel · Go](https://github.com/liberusoftware/project-music-label-laravel-go): Full-stack Go (`go.laravel.com` / Chi / pgx) with Filament Go and Inertia 3 React reuse.
- [Nuxt · Vue](https://github.com/liberusoftware/project-music-label-nuxt-vue): Independent Vue application with Nuxt server rendering and reviewed API integration.
- [Next.js · React](https://github.com/liberusoftware/project-music-label-next-react): Independent React application with explicit Next.js server/client boundaries.
- [React Native · Expo](https://github.com/liberusoftware/project-music-label-mobile-react): Native iOS/Android application using React Native and Expo.
- [Flutter · Mobile](https://github.com/liberusoftware/project-music-label-mobile-flutter): Flutter iOS/Android application using Dart and mobile widgets.
- [Dart · Desktop](https://github.com/liberusoftware/project-music-label-dart-desktop): Dedicated Dart desktop application with a Flutter host for Linux, macOS and Windows.
- [Dart · Mobile](https://github.com/liberusoftware/project-music-label-dart-mobile): Separate Dart mobile application with a Flutter host for iOS and Android.

Use the [presentation implementation guides](https://github.com/liberusoftware/documentation/blob/main/guides/presentation/README.md) and [product documentation](https://github.com/liberusoftware/documentation/blob/main/projects/music-label/README.md) to select compatible modules, reviewed contracts and the correct deployment boundary. Laravel (or the approved Rust/Go host) remains authoritative for domain rules and tenant authorization across all clients.
<!-- presentation-family:end -->
