# Awesome Laravel Rust

A curated list of crates, tools and articles for Laravel Rust, the Rust web framework from Laravel announced on 1 December 2026. The list covers third-party crates that depend on the `laravel-rust` crate, plus the official projects. Entries are grouped by what a developer looks for and sorted alphabetically inside each group. No entry is ranked or recommended over another. Descriptions are taken from each crate's own description. To add a crate, see [CONTRIBUTING.md](CONTRIBUTING.md).

Not affiliated with or endorsed by Laravel. Laravel is a trademark of Laravel Holdings Inc.

## Contents

- [Official](#official)
- [Mail](#mail)
- [Notifications and messaging](#notifications-and-messaging)
- [Database and models](#database-and-models)
- [Auth and security](#auth-and-security)
- [Payments](#payments)
- [Media and files](#media-and-files)
- [Admin and UI](#admin-and-ui)
- [Deployment and hosting](#deployment-and-hosting)
- [Developer tools and testing](#developer-tools-and-testing)
- [Observability](#observability)
- [Other](#other)
- [Articles and announcements](#articles-and-announcements)

## Official

- [Laravel Rust framework](https://crates.io/crates/laravel-rust) - The `laravel-rust` crate: a full-stack Rust web framework. Source: [laravel/rust-framework](https://github.com/laravel/rust-framework).
- [Starter application](https://github.com/laravel/rust) - Laravel Rust starter application.
- [Flux React starter kit](https://github.com/laravel/laravel-rust-flux-react) - A Laravel Rust and Flux React skeleton with authentication.
- [Laravel Cloud starter for Rust](https://github.com/laravel/cloud-starter-laravel-rust) - Laravel Cloud starter repository for a Laravel Rust application.
- [Laravel CLI](https://laravel.com/rust/docs/installation) - Installation instructions for the Laravel CLI, used to create a Laravel Rust application.
- [Documentation](https://laravel.com/rust/docs) - Official Laravel Rust documentation.
- [Laravel Cloud for Rust](https://laravel.com/cloud/rust) - Laravel Cloud page for Rust applications.
- [inertia-laravel-rust](https://crates.io/crates/inertia-laravel-rust) - The Inertia.js server-side protocol for Rust, with a framework-agnostic core and an Axum adapter. Source: [inertiajs/inertia-laravel-rust](https://github.com/inertiajs/inertia-laravel-rust).
- [laravel-vite-rust](https://crates.io/crates/laravel-vite-rust) - Vite asset tags for server-rendered HTML, from the dev server or the build manifest. Source: [laravel/vite-rust](https://github.com/laravel/vite-rust).

## Mail

### Any mail server

- [laravel-mailbox-sync](https://crates.io/crates/laravel-mailbox-sync) - Fetches mail from IMAP mailboxes and hands it to laravel-mailbox's routes. [Repository](https://github.com/riseno/laravel-mailbox-sync). By riseno.
- [laravel-mailing-list](https://crates.io/crates/laravel-mailing-list) - Mailing lists for Laravel Rust: double opt-in, campaigns from your own app, one-click unsubscribe, or Mailchimp behind the same API. [Repository](https://github.com/axvilab/laravel-mailing-list-rs). By axvilab.
- [smtp-for-laravel](https://crates.io/crates/smtp-for-laravel) - SMTP mail transport: send through any SMTP server. [Repository](https://github.com/teneo-be/smtp-for-laravel). By teneo-be.

### Provider drivers

- [bento-laravel](https://crates.io/crates/bento-laravel) - Bento SDK: send transactional email through Bento, track events, and manage subscribers. [Repository](https://github.com/bentonow/bento-laravel-rust-sdk). By bentonow.
- [laravel-mailbox](https://crates.io/crates/laravel-mailbox) - Receives inbound email from Mailgun, Postmark, Amazon SES, SendGrid and Resend webhooks, and routes it to handlers. [Repository](https://github.com/riseno/laravel-mailbox). By riseno.
- [laravel-mailers](https://crates.io/crates/laravel-mailers) - Mandrill, Mailjet, MailerSend and Mailtrap mail transports over each service's HTTPS API, with verified webhooks dispatched as delivery, bounce, open, click and other events. [Repository](https://github.com/riseno/laravel-mailers). By riseno.
- [lettermint-laravel](https://crates.io/crates/lettermint-laravel) - Lettermint driver: send email, use the Lettermint API and receive verified webhooks. [Repository](https://github.com/lettermint/lettermint-laravel-rust). By lettermint.
- [postshiba-laravel](https://crates.io/crates/postshiba-laravel) - PostShiba mail driver: send email through PostShiba, call the API, and receive verified delivery webhooks. [Repository](https://github.com/postshiba/postshiba-laravel-rust). By postshiba.
- [spatie-laravel-mailcoach-mailer](https://crates.io/crates/spatie-laravel-mailcoach-mailer) - Send transactional email using Mailcoach. [Repository](https://github.com/spatie/laravel-mailcoach-mailer-rust). By spatie.
- [spatie-laravel-mailcoach-sdk](https://crates.io/crates/spatie-laravel-mailcoach-sdk) - Work with the Mailcoach API. [Repository](https://github.com/spatie/laravel-mailcoach-sdk-rust). By spatie.
- [teneo-laravel](https://crates.io/crates/teneo-laravel) - Teneo for Laravel Rust: send email through the Teneo SMTP relay and receive verified delivery events. [Repository](https://github.com/teneo-be/teneo-laravel-rust). By teneo-be.

## Notifications and messaging

- [activitysmith-laravel](https://crates.io/crates/activitysmith-laravel) - ActivitySmith: send Push Notifications and Live Activities to your iPhone from Laravel notifications, jobs, and handlers. [Repository](https://github.com/ActivitySmithHQ/activitysmith-rust). By ActivitySmithHQ.
- [hibira-laravel-rust](https://crates.io/crates/hibira-laravel-rust) - Hibira for Laravel Rust (Preview): chat stored in your own database, with Hibira carrying only realtime hints. [Repository](https://github.com/hibira-io/laravel-rust). By hibira-io.
- [inertiaui-notifications](https://crates.io/crates/inertiaui-notifications) - Toasts, a notification center, preferences and Web Push for Inertia apps. [Repository](https://github.com/inertiaui/notifications). By inertiaui.
- [laravel-chat](https://crates.io/crates/laravel-chat) - Conversations: threads with their own members, idempotent messages, replies, reactions, read cursors and catch-up by sequence. [Repository](https://github.com/riseno/laravel-chat). By riseno.
- [laravel-database-notifications](https://crates.io/crates/laravel-database-notifications) - The database notification channel: a notifications table with read and unread, mark as read, pruning and an Inertia prop for the bell. [Repository](https://github.com/riseno/laravel-database-notifications). By riseno.
- [laravel-push-notifications](https://crates.io/crates/laravel-push-notifications) - Push notifications: an APNs notification channel over HTTP/2 with a message builder, a device registry, queued retries and an APNs fake for tests. [Repository](https://github.com/riseno/laravel-push-notifications). By riseno.
- [laravel-slack](https://crates.io/crates/laravel-slack) - Interactive Slack apps: slash commands, events, modals, shortcuts, App Home, OAuth and Socket Mode. [Repository](https://github.com/riseno/laravel-slack). By riseno.
- [laravel-sns-channel](https://crates.io/crates/laravel-sns-channel) - Amazon SNS notification channel: text messages, topics and mobile push. [Repository](https://github.com/riseno/laravel-sns-channel). By riseno.
- [laravel-template-engine](https://crates.io/crates/laravel-template-engine) - Templates for emails, documents and notifications that your team edits, stored in the database. [Repository](https://github.com/axvilab/laravel-template-engine-rs). By axvilab.
- [spatie-laravel-webhook-client](https://crates.io/crates/spatie-laravel-webhook-client) - Receive webhooks. [Repository](https://github.com/spatie/laravel-webhook-client-rust). By spatie.
- [spatie-laravel-webhook-server](https://crates.io/crates/spatie-laravel-webhook-server) - Send signed webhooks. [Repository](https://github.com/spatie/laravel-webhook-server-rust). By spatie.
- [turbo-laravel-rust](https://crates.io/crates/turbo-laravel-rust) - Hotwire Turbo: Turbo Streams, Frames, Drive helpers, and Reverb broadcasting. [Repository](https://github.com/gianargamosa/turbo-laravel-rust). By gianargamosa.

## Database and models

- [laravel-activitylog](https://crates.io/crates/laravel-activitylog) - Log the activity of your users and models: a port of spatie/laravel-activitylog. [Repository](https://github.com/rivervo/laravel-activitylog). By rivervo.
- [laravel-approvals](https://crates.io/crates/laravel-approvals) - Approval workflows for models: capture a pending change, gate it behind N approvers and disapprovers, and apply the diff once approved. [Repository](https://github.com/reynotech/laravel-approvals-rust). By reynotech.
- [laravel-audit-chain](https://crates.io/crates/laravel-audit-chain) - A tamper-evident audit log: append-only events in one hash chain per organization and one for the application, with verify, anchors, exports and sinks such as Elastic. [Repository](https://github.com/riseno/laravel-audit-chain). By riseno.
- [laravel-backup](https://crates.io/crates/laravel-backup) - Back up the files and databases of your application: a port of spatie/laravel-backup. [Repository](https://github.com/rivervo/laravel-backup). By rivervo.
- [laravel-casts](https://crates.io/crates/laravel-casts) - Eloquent-style attribute casts for models: DateCast and DateTimeCast read, write and serialize a date column in a PHP format. [Repository](https://github.com/reynotech/laravel-casts-rust). By reynotech.
- [laravel-clickhouse](https://crates.io/crates/laravel-clickhouse) - ClickHouse: connections from the environment, typed queries, models, inserts and migrations. [Repository](https://github.com/riseno/laravel-clickhouse). By riseno.
- [laravel-comments](https://crates.io/crates/laravel-comments) - Comments for Laravel Rust models: threaded replies, moderation, reactions, and events, without N+1 queries. [Repository](https://github.com/axvilab/laravel-comments-rs). By axvilab.
- [laravel-cross-model-search](https://crates.io/crates/laravel-cross-model-search) - Search several models at once and get one ordered, paginated list of mixed models. [Repository](https://github.com/protonemedia/laravel-rust-cross-model-search). By protonemedia.
- [laravel-money](https://crates.io/crates/laravel-money) - A currency-safe Money type with database columns, validation and template formatting. [Repository](https://github.com/RanaMoizHaider/laravel-money). By RanaMoizHaider.
- [laravel-mongodb](https://crates.io/crates/laravel-mongodb) - MongoDB documents, a typed query builder, and cache, session, queue, auth and validation drivers. [Repository](https://github.com/lewislewin/laravel-mongodb). By lewislewin.
- [laravel-nestedset](https://crates.io/crates/laravel-nestedset) - Nested set trees for Laravel Rust models: fast subtree and ancestor queries, safe under concurrent writes. [Repository](https://github.com/axvilab/laravel-nestedset-rs). By axvilab.
- [laravel-organization](https://crates.io/crates/laravel-organization) - SaaS accounts and tenancy: organizations, projects, roles, invitations, and models scoped to the current tenant. [Repository](https://github.com/riseno/laravel-organization). By riseno.
- [laravel-rust-event-sourcing](https://crates.io/crates/laravel-rust-event-sourcing) - Event sourcing and CQRS: aggregate roots, event store, projections, reactors, snapshots, upcasting, and deterministic state replay. [Repository](https://github.com/n7olkachev/laravel-rust-event-sourcing). By n7olkachev.
- [laravel-rust-tenancy](https://crates.io/crates/laravel-rust-tenancy) - An unofficial multi-tenancy package: a PostgreSQL database per tenant, checked on every query, failing closed. [Repository](https://github.com/jonobuilds/laravel-rust-tenancy). By jonobuilds.
- [laravel-schemaless-attributes](https://crates.io/crates/laravel-schemaless-attributes) - A Rust port of spatie/laravel-schemaless-attributes: a JSON column you read and write with dot paths. [Repository](https://github.com/reynotech/laravel-schemaless-attributes-rust). By reynotech.
- [redhaven-conveyance](https://crates.io/crates/redhaven-conveyance) - Declared, checkpointed syncs into the models of Laravel for Rust. [Repository](https://github.com/redhaven-oss/conveyance). By redhaven-oss.
- [redhaven-sourcery](https://crates.io/crates/redhaven-sourcery) - Event sourcing for Laravel for Rust. [Repository](https://github.com/redhaven-oss/sourcery). By redhaven-oss.
- [redhaven-tenantry](https://crates.io/crates/redhaven-tenantry) - Multi-tenancy: finds the tenant of each request and runs the request as that tenant, with the tenant's data in shared tables, a database of its own, or both. [Repository](https://github.com/redhaven-oss/tenantry). By redhaven-oss.
- [reynotech-laravel-query-builder-custom](https://crates.io/crates/reynotech-laravel-query-builder-custom) - Advanced string, number, date and select filters, boolean expressions and select helpers on top of spatie-laravel-query-builder. [Repository](https://github.com/reynotech/laravel-query-builder-custom-rust). By reynotech.
- [spatie-laravel-activitylog](https://crates.io/crates/spatie-laravel-activitylog) - Record application activities and model changes. [Repository](https://github.com/spatie/laravel-activitylog-rust). By spatie.
- [spatie-laravel-backup](https://crates.io/crates/spatie-laravel-backup) - Back up application files and databases, clean old backups and monitor their health. [Repository](https://github.com/spatie/laravel-backup-rust). By spatie.
- [spatie-laravel-query-builder](https://crates.io/crates/spatie-laravel-query-builder) - Allowlisted request filters, sorts, includes and sparse fields for relational models. [Repository](https://github.com/spatie/laravel-query-builder-rust). By spatie.
- [spatie-laravel-tags](https://crates.io/crates/spatie-laravel-tags) - Add tags to your models. [Repository](https://github.com/spatie/laravel-tags-rust). By spatie.
- [spatie-laravel-translatable](https://crates.io/crates/spatie-laravel-translatable) - JSON-backed model translations. [Repository](https://github.com/spatie/laravel-translatable-rust). By spatie.
- [tenancy-laravel-rust](https://crates.io/crates/tenancy-laravel-rust) - Multi-tenancy for Laravel Rust applications. [Repository](https://github.com/sitefinitysteve/tenancy-laravel-rust). By sitefinitysteve.

## Auth and security

- [laravel-cloudflare-zero-trust](https://crates.io/crates/laravel-cloudflare-zero-trust) - Cloudflare Access (Zero Trust) authentication. [Repository](https://github.com/returnearly/laravel-rust-cloudflare-zero-trust). By returnearly.
- [laravel-device-pairing](https://crates.io/crates/laravel-device-pairing) - Pair a device to an account with a short single-use code or QR from a signed-in phone, and a device token with a guard and abilities. [Repository](https://github.com/riseno/laravel-device-pairing). By riseno.
- [laravel-fortify](https://crates.io/crates/laravel-fortify) - Frontend agnostic authentication backend: a port of Laravel Fortify. [Repository](https://github.com/rivervo/laravel-fortify). By rivervo.
- [laravel-mfa](https://crates.io/crates/laravel-mfa) - Multi-factor sign-in: TOTP with a QR code, recovery codes, email codes and passkeys, with a policy, step-up and remembered devices. [Repository](https://github.com/riseno/laravel-mfa). By riseno.
- [laravel-passkeys-rust](https://crates.io/crates/laravel-passkeys-rust) - Passkey login without passwords or usernames. [Repository](https://github.com/mischasigtermans/laravel-passkeys-rust). By mischasigtermans.
- [laravel-permission](https://crates.io/crates/laravel-permission) - Roles and permissions: a port of spatie/laravel-permission. [Repository](https://github.com/rivervo/laravel-permission). By rivervo.
- [laravel-phone-auth](https://crates.io/crates/laravel-phone-auth) - Sign in with a mobile number and a one-time SMS code, through Twilio Verify, AWS Notify, Laravel's SMS or the log, with number checks and throttles. [Repository](https://github.com/riseno/laravel-phone-auth). By riseno.
- [laravel-rust-disposable-email](https://crates.io/crates/laravel-rust-disposable-email) - Detect and block disposable email addresses. [Repository](https://github.com/eramitgupta/laravel-rust-disposable-email). By eramitgupta.
- [laravel-rust-pbac](https://crates.io/crates/laravel-rust-pbac) - Policy-based access control: roles, permissions, organisation-scoped authorization and decision traces. [Repository](https://github.com/kirchDev/laravel-rust-pbac). By kirchDev.
- [laravel-sanctum](https://crates.io/crates/laravel-sanctum) - API tokens and SPA cookie authentication: a port of Laravel Sanctum. [Repository](https://github.com/rivervo/laravel-sanctum). By rivervo.
- [laravel-scim](https://crates.io/crates/laravel-scim) - A SCIM 2.0 server: Okta, Microsoft Entra ID, Google Workspace, OneLogin and JumpCloud provision users and groups into laravel-organization's organizations, each through its own token. [Repository](https://github.com/riseno/laravel-scim). By riseno.
- [laravel-socialite-apple](https://crates.io/crates/laravel-socialite-apple) - Sign in with Apple driver for social login. [Repository](https://github.com/riseno/laravel-socialite-apple). By riseno.
- [laravel-socialite-bitbucket](https://crates.io/crates/laravel-socialite-bitbucket) - Bitbucket Cloud sign-in for social login. [Repository](https://github.com/riseno/laravel-socialite-bitbucket). By riseno.
- [laravel-sso](https://crates.io/crates/laravel-sso) - Single sign-on set up by each tenant at runtime: OpenID Connect with discovery and verified ID tokens, and a SAML 2.0 service provider. [Repository](https://github.com/riseno/laravel-sso). By riseno.
- [laravel-two-factor-rust](https://crates.io/crates/laravel-two-factor-rust) - Two-factor authentication with one-time codes from an authenticator app. [Repository](https://github.com/mischasigtermans/laravel-two-factor-rust). By mischasigtermans.
- [laravel-workos](https://crates.io/crates/laravel-workos) - WorkOS: AuthKit sign-in and sessions, SSO, Directory Sync, verified and queued webhooks, the Admin Portal, a fake for tests, and laravel-organization's organizations kept in sync. [Repository](https://github.com/riseno/laravel-workos). By riseno.
- [laravel-xss-protection](https://crates.io/crates/laravel-xss-protection) - Middleware that sanitizes request input against cross-site scripting. [Repository](https://github.com/protonemedia/laravel-rust-xss-protection). By protonemedia.
- [oauth-provider-laravel](https://crates.io/crates/oauth-provider-laravel) - An OAuth 2.1 authorization server: MCP authorization, consent, tokens and a request guard, on oauth-provider. [Repository](https://github.com/DocSpring/oauth-provider-laravel-rs). By DocSpring.
- [redhaven-secret-loader](https://crates.io/crates/redhaven-secret-loader) - Load secrets into Laravel for Rust, with SecretSpec. [Repository](https://github.com/redhaven-oss/secret-loader). By redhaven-oss.
- [spatie-laravel-honeypot](https://crates.io/crates/spatie-laravel-honeypot) - Prevent spam submitted through forms. [Repository](https://github.com/spatie/laravel-honeypot-rust). By spatie.
- [spatie-laravel-permission](https://crates.io/crates/spatie-laravel-permission) - Associate users with roles and permissions. [Repository](https://github.com/spatie/laravel-permission-rust). By spatie.
- [spatie-laravel-suspicious-login](https://crates.io/crates/spatie-laravel-suspicious-login) - Detect unusual logins and warn your users. [Repository](https://github.com/spatie/laravel-suspicious-login-rust). By spatie.

## Payments

- [facturx-laravel-rust](https://crates.io/crates/facturx-laravel-rust) - French e-invoicing: Factur-X PDF/A-3 invoices checked against EN 16931 and the French rules, sent through a plateforme agréée (AFNOR XP Z12-013), with e-reporting and life-cycle statuses. [Repository](https://github.com/Antoine-Collard/facturx-laravel-rust). By Antoine-Collard.
- [laravel-cart](https://crates.io/crates/laravel-cart) - Shopping carts: a guest's cart by session and a user's by login, merged once on login, with stock holds, discount codes and shipping quotes. [Repository](https://github.com/riseno/laravel-cart). By riseno.
- [laravel-cashier](https://crates.io/crates/laravel-cashier) - Cashier for Stripe, ported to Laravel Rust: subscriptions, payment methods, Checkout, charges, invoices, and webhooks. [Repository](https://github.com/rivervo/laravel-cashier). By rivervo.
- [laravel-cashier-paddle](https://crates.io/crates/laravel-cashier-paddle) - Paddle Billing subscriptions, checkouts, and webhooks: a port of Laravel Cashier Paddle. [Repository](https://github.com/rivervo/laravel-cashier-paddle). By rivervo.
- [laravel-currency](https://crates.io/crates/laravel-currency) - Currencies, money and exchange rates: an exact Money type in integer minor units, model columns, validation, locale formatting, stored exchange rates, price lists, the visitor's currency and Stripe amounts. [Repository](https://github.com/riseno/laravel-currency). By riseno.
- [laravel-discount](https://crates.io/crates/laravel-discount) - Discount codes and automatic discounts: amount or percent off, free shipping and buy X get Y, with usage limits that hold across servers. [Repository](https://github.com/riseno/laravel-discount). By riseno.
- [laravel-invoices](https://crates.io/crates/laravel-invoices) - Invoices: gap-free numbering across servers, line items with discounts and taxes, totals per rate, credit notes, and HTML and PDF output that never changes after issue. [Repository](https://github.com/riseno/laravel-invoices). By riseno.
- [laravel-orders](https://crates.io/crates/laravel-orders) - Orders: a checked-out cart becomes an order with its lines and totals kept, then paid, fulfilled, cancelled and refunded through one state machine. [Repository](https://github.com/riseno/laravel-orders). By riseno.
- [laravel-shipping-calculator](https://crates.io/crates/laravel-shipping-calculator) - Shipping costs: your own rates by zone, weight or price, and live carrier quotes from Shippo or your own provider, cached, with fallback to your rates. [Repository](https://github.com/riseno/laravel-shipping-calculator). By riseno.
- [laravel-shop](https://crates.io/crates/laravel-shop) - An online shop: one provider for the store crates, and checkout through Stripe Checkout with Stripe Tax, its webhook and refunds. [Repository](https://github.com/riseno/laravel-shop). By riseno.
- [spatie-laravel-stripe-webhooks](https://crates.io/crates/spatie-laravel-stripe-webhooks) - Handle Stripe webhooks. [Repository](https://github.com/spatie/laravel-stripe-webhooks-rust). By spatie.
- [vatly-laravel-rust](https://crates.io/crates/vatly-laravel-rust) - Vatly billing: a service provider, database-backed billing records, a verified webhook route and a Billable trait. [Repository](https://github.com/vatly/vatly-rust). By vatly.

## Media and files

- [kolay-xlsx-stream-laravel](https://crates.io/crates/kolay-xlsx-stream-laravel) - Integration for kolay-xlsx-stream: stream XLSX exports as downloads or to a disk (S3 multipart), constant memory. [Repository](https://github.com/turgutahmet/kolay-xlsx-stream-rs). By turgutahmet.
- [laravel-excel](https://crates.io/crates/laravel-excel) - Excel, CSV and ODS exports and imports: a port of Laravel Excel (maatwebsite/excel). [Repository](https://github.com/rivervo/laravel-excel). By rivervo.
- [laravel-ffmpeg](https://crates.io/crates/laravel-ffmpeg) - FFmpeg with FFprobe support. [Repository](https://github.com/protonemedia/laravel-rust-ffmpeg). By protonemedia.
- [laravel-image-rust](https://crates.io/crates/laravel-image-rust) - Image resizing, cropping and encoding, with a signed URL route. [Repository](https://github.com/mischasigtermans/laravel-image-rust). By mischasigtermans.
- [laravel-pdf-merger](https://crates.io/crates/laravel-pdf-merger) - Merges PDF files from storage disks, uploads and bytes. [Repository](https://github.com/riseno/laravel-pdf-merger). By riseno.
- [spatie-laravel-medialibrary](https://crates.io/crates/spatie-laravel-medialibrary) - Associate files and image conversions with application models. [Repository](https://github.com/spatie/laravel-medialibrary-rust). By spatie.
- [spatie-laravel-og-image](https://crates.io/crates/spatie-laravel-og-image) - Generate Open Graph images from HTML templates. [Repository](https://github.com/spatie/laravel-og-image-rust). By spatie.
- [spatie-laravel-pdf](https://crates.io/crates/spatie-laravel-pdf) - Create PDFs from HTML and application views. [Repository](https://github.com/spatie/laravel-pdf-rust). By spatie.
- [typst-laravel](https://crates.io/crates/typst-laravel) - Typst PDFs and images rendered in-process, without Chrome. [Repository](https://github.com/doganarif/typst-laravel). By doganarif.

## Admin and UI

- [april-ui-rust](https://crates.io/crates/april-ui-rust) - April UI components for Laravel Rust and MiniJinja. [Repository](https://github.com/yungifez/april-ui-rust). By yungifez.
- [backroom](https://crates.io/crates/backroom) - Agent-native admin panel for Laravel Rust: one resource definition, six interfaces (web SPA, portals, AI assistant, JSON API, MCP, CLI). [Repository](https://github.com/tevkert/backroom). By tevkert.
- [halogen](https://crates.io/crates/halogen) - Type-safe admin panel framework for Laravel for Rust. [Repository](https://github.com/halogenhq/halogen). By halogenhq.
- [inertiaui-modal](https://crates.io/crates/inertiaui-modal) - Open routes in Vue and React modals and slideovers, with a base URL for direct visits. [Repository](https://github.com/inertiaui/modal). By inertiaui.
- [laravel-rust-admin](https://crates.io/crates/laravel-rust-admin) - Admin panel framework: auto-generated CRUD tables, forms, actions, and dashboard widgets from your models. [Repository](https://github.com/n7olkachev/laravel-rust-admin). By n7olkachev.
- [laravel-rust-tauri](https://crates.io/crates/laravel-rust-tauri) - Build native desktop applications with Laravel Rust and Tauri v2: native windows, tray, menus, dialogs and notifications. [Repository](https://github.com/n7olkachev/laravel-rust-tauri). By n7olkachev.
- [laravel-rust-ziggy](https://crates.io/crates/laravel-rust-ziggy) - Shares an app's routes with its JavaScript frontend, like Ziggy does for Laravel: a typed route() helper for Inertia apps. [Repository](https://github.com/WentTheFox/laravel-rust-ziggy). By WentTheFox.
- [laravel-timezones](https://crates.io/crates/laravel-timezones) - Timezone dropdowns: DST-aware timezone lists grouped by continent, a select view, and validation rules. [Repository](https://github.com/Baspa/laravel-timezones-rs). By Baspa.
- [navis](https://crates.io/crates/navis) - An admin panel for Laravel Rust: tables, forms, filters and actions from your models. [Repository](https://github.com/axvilab/navis-rs). By axvilab.
- [oxleaf](https://crates.io/crates/oxleaf) - An agent-first CMS for Laravel Rust. [Repository](https://github.com/oxleaf/cms). By oxleaf.
- [prezet](https://crates.io/crates/prezet) - Typed collections of MDX pages for Laravel Rust applications. By benbjurstrom.
- [shortcodes-for-laravel-rust](https://crates.io/crates/shortcodes-for-laravel-rust) - Shortcodes: let editors place galleries, forms and other blocks in CMS content with tags. [Repository](https://github.com/rustavel-cms/shortcodes-for-laravel-rust). By rustavel-cms.
- [spatie-laravel-markdown](https://crates.io/crates/spatie-laravel-markdown) - Render Markdown with heading anchors and highlighted code. [Repository](https://github.com/spatie/laravel-markdown-rust). By spatie.
- [unicon-laravel](https://crates.io/crates/unicon-laravel) - Universal icon component for Laravel Rust. [Repository](https://github.com/unicon-rocks/unicon-laravel). By unicon-rocks.

## Deployment and hosting

- [brewless-laravel](https://crates.io/crates/brewless-laravel) - Runs a Laravel Rust application on Brewless: release, schedule and queue routes, trust in the edge, edge caching and mail over SMTP. [Repository](https://github.com/brewless/laravel-rust). By brewless.
- [laravel-maintenance](https://crates.io/crates/laravel-maintenance) - Database-driven maintenance mode for Laravel Rust: IP whitelist, bypass tokens, scheduled end, 503 page. [Repository](https://github.com/axvilab/laravel-maintenance-rs). By axvilab.
- [oxidize-laravel](https://crates.io/crates/oxidize-laravel) - Run a Laravel PHP app and a Laravel Rust app side by side, and move routes to Rust one at a time. [Repository](https://github.com/jakub-lipinski/oxidize-for-laravel). By jakub-lipinski.

## Developer tools and testing

- [cargo-crucible](https://crates.io/crates/cargo-crucible) - One agent-first loop for Laravel for Rust: tests, framework analysis, one report. [Repository](https://github.com/cruciblerust/crucible). By cruciblerust.
- [fusion-stack-laravel-rust](https://crates.io/crates/fusion-stack-laravel-rust) - Fusion Stack: versioned, documented JSON APIs with standard errors. [Repository](https://github.com/fusion-stack/framework). By fusion-stack.
- [laravel-brain](https://crates.io/crates/laravel-brain) - Laravel Brain's interactive architecture viewer with a Rust source-code analyzer. [Repository](https://github.com/jyoungblood/laravel-brain-rust). By jyoungblood.
- [laravel-docs](https://crates.io/crates/laravel-docs) - A documentation site and API reference: Markdown guides, an OpenAPI document built from your routes, and plain-text pages for AI agents. [Repository](https://github.com/RanaMoizHaider/laravel-docs). By RanaMoizHaider.
- [laravel-mail-css-inliner](https://crates.io/crates/laravel-mail-css-inliner) - Inlines the CSS of every HTML email the application sends. [Repository](https://github.com/riseno/laravel-mail-css-inliner). By riseno.
- [laravel-mcp](https://crates.io/crates/laravel-mcp) - Model Context Protocol servers for Laravel Rust applications: a port of Laravel MCP. [Repository](https://github.com/rivervo/laravel-mcp). By rivervo.
- [laravel-rust-debugbar](https://crates.io/crates/laravel-rust-debugbar) - A debug bar: requests, queries, logs, timeline, and Inertia visits. [Repository](https://github.com/eznix86/laravel-rust-debugbar). By eznix86.
- [laravel-rust-lens](https://crates.io/crates/laravel-rust-lens) - Extensible developer inspector toolbar. [Repository](https://github.com/CodeWithDennis/laravel-rust-lens). By CodeWithDennis.
- [laravel-rust-studio](https://crates.io/crates/laravel-rust-studio) - See what a running application did: requests with their queries, errors with their source lines, mail, queued jobs, and durable workflows. In the browser, and for coding agents over MCP. [Repository](https://github.com/n7olkachev/laravel-rust-studio). By n7olkachev.
- [laravel-testimony](https://crates.io/crates/laravel-testimony) - Records a Laravel Rust app's real API traffic while its tests run, for Testimony's API docs page and `cargo testimony check`. [Repository](https://github.com/BleonaHalimi/testimony). By BleonaHalimi.
- [prybox](https://crates.io/crates/prybox) - An interactive REPL and production scripting console (QuickJS) for Laravel for Rust applications. [Repository](https://github.com/tevkert/prybox). By tevkert.
- [snapshot-testing-laravel](https://crates.io/crates/snapshot-testing-laravel) - Snapshot testing: browser screenshots plus HTML, JSON and text snapshots, with optional VisualCI review. [Repository](https://github.com/DocSpring/snapshot-testing-laravel-rs). By DocSpring.
- [spatie-laravel-package-tools](https://crates.io/crates/spatie-laravel-package-tools) - Tools for creating Laravel Rust packages. [Repository](https://github.com/spatie/laravel-package-tools-rust). By spatie.

## Observability

- [flareapp](https://crates.io/crates/flareapp) - Report errors, logs and traces from Rust applications to Flare. [Repository](https://github.com/spatie/flare-client-rust). By spatie.
- [flareapp-laravel](https://crates.io/crates/flareapp-laravel) - Connects Flare to Laravel Rust: errors, logs and traces. [Repository](https://github.com/spatie/flare-client-rust). By spatie.
- [laravel-health](https://crates.io/crates/laravel-health) - Monitor the health of your application: a port of spatie/laravel-health. [Repository](https://github.com/rivervo/laravel-health). By rivervo.
- [laravel-log-viewer](https://crates.io/crates/laravel-log-viewer) - A log viewer. [Repository](https://github.com/RanaMoizHaider/laravel-log-viewer). By RanaMoizHaider.
- [laravel-queue-dashboard](https://crates.io/crates/laravel-queue-dashboard) - A dashboard for queues: throughput, run times, failed jobs, retries and workers, on every queue driver. [Repository](https://github.com/MeysamRezazadeh/laravel-queue-dashboard). By MeysamRezazadeh.
- [laravel-sentry](https://crates.io/crates/laravel-sentry) - Sentry error reporting. [Repository](https://github.com/riseno/laravel-sentry). By riseno.
- [laravel-server-timing](https://crates.io/crates/laravel-server-timing) - A Server-Timing header: where each request's time went, in the browser's devtools. [Repository](https://github.com/riseno/laravel-server-timing). By riseno.
- [laravel-uptime](https://crates.io/crates/laravel-uptime) - Uptime tracking and a status page: probes, incidents, maintenance windows, uptime history, badges and a feed. [Repository](https://github.com/riseno/laravel-uptime). By riseno.
- [simplestats-laravel-rust-client](https://crates.io/crates/simplestats-laravel-rust-client) - Server-side SimpleStats analytics: visitors, registrations, logins, payments and page views. [Repository](https://github.com/simplestats-io/laravel-rust-client). By simplestats-io.
- [spatie-laravel-analytics](https://crates.io/crates/spatie-laravel-analytics) - Retrieve Google Analytics data. [Repository](https://github.com/spatie/laravel-analytics-rust). By spatie.
- [spatie-laravel-health](https://crates.io/crates/spatie-laravel-health) - Application health checks, history, notifications and monitoring endpoints. [Repository](https://github.com/spatie/laravel-health-rust). By spatie.
- [spatie-laravel-schedule-monitor](https://crates.io/crates/spatie-laravel-schedule-monitor) - Monitor scheduled tasks. [Repository](https://github.com/spatie/laravel-schedule-monitor-rust). By spatie.
- [tailcove](https://crates.io/crates/tailcove) - Send your app's logs to Tailcove: a tracing layer that batches lines and ships them in the background, with a service provider for Laravel Rust. [Repository](https://github.com/tailcove/rust). By tailcove.

## Other

- [atoms-callbacks](https://crates.io/crates/atoms-callbacks) - Signed Atoms callbacks, nonce storage and typed jobs. [Repository](https://github.com/AtomsPHP/atoms). By AtomsPHP.
- [atoms-laravel](https://crates.io/crates/atoms-laravel) - Atoms service provider and HTTP transport. [Repository](https://github.com/AtomsPHP/atoms). By AtomsPHP.
- [durable-workflow-laravel](https://crates.io/crates/durable-workflow-laravel) - Integration for the Durable Workflow Rust SDK. [Repository](https://github.com/durable-workflow/sdk-rust). By durable-workflow.
- [embed-kit](https://crates.io/crates/embed-kit) - Get the information of any web page (oEmbed, Open Graph, Twitter Cards, JSON-LD, HTML), on its own or in Laravel Rust. A port of php-embed/Embed 4.8.0. [Repository](https://github.com/php-embed/embed-rs). By php-embed.
- [laracrust-rut](https://crates.io/crates/laracrust-rut) - Tools to parse, validate and generate Chilean RUT. [Repository](https://github.com/Laracrust/Rut). By Laracrust.
- [laraindexnow](https://crates.io/crates/laraindexnow) - IndexNow: tell Bing, Yandex and other search engines a URL changed, the moment it changes. [Repository](https://github.com/edulazaro/laraindexnow-rust). By edulazaro.
- [laravel-aws](https://crates.io/crates/laravel-aws) - AWS SDK for Rust clients, configured from the application's environment. [Repository](https://github.com/riseno/laravel-aws). By riseno.
- [laravel-azure](https://crates.io/crates/laravel-azure) - Azure SDK for Rust clients, configured from the application's environment. [Repository](https://github.com/riseno/laravel-azure). By riseno.
- [laravel-bangladesh-geocode](https://crates.io/crates/laravel-bangladesh-geocode) - Bangladesh administrative divisions and post offices. By devfaysal.
- [laravel-calendar](https://crates.io/crates/laravel-calendar) - Calendars: iCalendar feeds people subscribe to, private signed feed links, email invites with updates and cancellations, and add-to-calendar links for Google, Outlook, Microsoft 365, Yahoo and .ics. [Repository](https://github.com/riseno/laravel-calendar). By riseno.
- [laravel-codicefiscale](https://crates.io/crates/laravel-codicefiscale) - Adapter for the codicefiscale crate. [Repository](https://github.com/robertogallea/laravel-codicefiscale-rs). By robertogallea.
- [laravel-game-server](https://crates.io/crates/laravel-game-server) - Dedicated match servers: fleets defined in code, server registration and heartbeats, slot allocation across app servers, signed join tokens and match results. [Repository](https://github.com/riseno/laravel-game-server). By riseno.
- [laravel-gcp](https://crates.io/crates/laravel-gcp) - Google Cloud client libraries for Rust, configured from the application's environment. [Repository](https://github.com/riseno/laravel-gcp). By riseno.
- [laravel-idempotency](https://crates.io/crates/laravel-idempotency) - Idempotency keys for Laravel Rust: a repeated POST gets the first answer back instead of running twice. [Repository](https://github.com/axvilab/laravel-idempotency-rs). By axvilab.
- [laravel-inventory](https://crates.io/crates/laravel-inventory) - Products, options, variants and stock: holds that never oversell across servers and expire by the database clock, adjustments in an append-only movement log, and stock events through an outbox. [Repository](https://github.com/riseno/laravel-inventory). By riseno.
- [laravel-leaderboard](https://crates.io/crates/laravel-leaderboard) - Leaderboards: boards defined in code, best, latest or summed scores, ranks, the players around you, friends-only boards and seasons that reset on a schedule. [Repository](https://github.com/riseno/laravel-leaderboard). By riseno.
- [laravel-localization](https://crates.io/crates/laravel-localization) - Translations, ICU plural rules, locale detection, localized validation messages and translated routes. [Repository](https://github.com/RanaMoizHaider/laravel-localization). By RanaMoizHaider.
- [laravel-matchmaking](https://crates.io/crates/laravel-matchmaking) - Matchmaking: queues defined in code, players and parties matched by skill rating and region with widening rules, and Glicko-2, Elo or Weng-Lin ratings. [Repository](https://github.com/riseno/laravel-matchmaking). By riseno.
- [laravel-phone-rust](https://crates.io/crates/laravel-phone-rust) - Phone number validation, formatting and database columns. [Repository](https://github.com/mischasigtermans/laravel-phone-rust). By mischasigtermans.
- [laravel-rewards](https://crates.io/crates/laravel-rewards) - Loyalty points: an append-only ledger that stays exact across servers, earning rules, FIFO expiry, refunds that take points back, tiers with perks, and a rewards catalog that never oversells. [Repository](https://github.com/riseno/laravel-rewards). By riseno.
- [laravel-rota](https://crates.io/crates/laravel-rota) - Rotas: who has it when, from a repeating cycle of days with handovers at a time of day, confirmed swaps and changes, and a history. [Repository](https://github.com/riseno/laravel-rota). By riseno.
- [laravel-rust-i18n](https://crates.io/crates/laravel-rust-i18n) - ICU MessageFormat localization: JSON catalogs, CLDR plurals, Accept-Language negotiation and a converter for Laravel PHP lang files. [Repository](https://github.com/WentTheFox/laravel-rust-i18n). By WentTheFox.
- [laravel-sitemap](https://crates.io/crates/laravel-sitemap) - Create sitemaps and sitemap indexes: a port of spatie/laravel-sitemap. [Repository](https://github.com/rivervo/laravel-sitemap). By rivervo.
- [laravel-ticketing](https://crates.io/crates/laravel-ticketing) - Ticketing: events and ticket types, reserved seating, a waiting room for rushes, race-free holds across servers, Stripe checkout, signed QR tickets, check-in, refunds and a waitlist. [Repository](https://github.com/riseno/laravel-ticketing). By riseno.
- [laravel-toon-rust](https://crates.io/crates/laravel-toon-rust) - Encode and decode TOON (Token-Oriented Object Notation) v4.1, a compact alternative to JSON. [Repository](https://github.com/mischasigtermans/laravel-toon-rust). By mischasigtermans.
- [laravel-user-agent-rust](https://crates.io/crates/laravel-user-agent-rust) - Browser, platform, device and robot detection from the user agent. [Repository](https://github.com/mischasigtermans/laravel-user-agent-rust). By mischasigtermans.
- [spatie-laravel-feed](https://crates.io/crates/spatie-laravel-feed) - Generate Atom, RSS and JSON feeds. [Repository](https://github.com/spatie/laravel-feed-rust). By spatie.
- [spatie-laravel-missing-page-redirector](https://crates.io/crates/spatie-laravel-missing-page-redirector) - Redirect missing pages. [Repository](https://github.com/spatie/laravel-missing-page-redirector-rust). By spatie.
- [spatie-laravel-responsecache](https://crates.io/crates/spatie-laravel-responsecache) - Cache HTTP responses with configurable profiles. [Repository](https://github.com/spatie/laravel-responsecache-rust). By spatie.
- [spatie-laravel-site-search](https://crates.io/crates/spatie-laravel-site-search) - Search the rendered pages of your site. [Repository](https://github.com/spatie/laravel-site-search-rust). By spatie.
- [spatie-laravel-sitemap](https://crates.io/crates/spatie-laravel-sitemap) - Create and generate XML sitemaps. [Repository](https://github.com/spatie/laravel-sitemap-rust). By spatie.

## Articles and announcements

- [Introducing Laravel Rust](https://laravel.com/blog/introducing-laravel-for-rust) - Laravel Blog, 1 December 2026.
- [Laravel Rust and Laravel Cloud for every framework](https://laravel.com/blog/laravel-rust-and-laravel-cloud-for-every-framework) - Laravel Blog.
- [Laravel Rust benchmark](https://laravel.com/blog/laravel-rust-benchmark) - Laravel Blog.
- [Laravel Rust: A New Rust Web Framework From Laravel](https://laravel-news.com/laravel-rust) - Laravel News.
- [We've brought our packages to Rust](https://spatie.be/blog/weve-brought-our-packages-to-rust) - Spatie.
- [Laravel Rust support in Flare](https://flareapp.io/blog/laravel-rust-support-in-flare) - Flare.
- [Factures électroniques depuis Laravel Rust : jusqu'à la plateforme agréée, testé en vrai](https://dev.to/antoinecollard/factures-electroniques-depuis-laravel-rust-jusqua-la-plateforme-agreee-teste-en-vrai-4md5) - DEV Community, 3 December 2026 (in French).
- [Laravel Rust benchmarks: every public test, side by side](https://rustlaravel.com/benchmarks/) - rustlaravel.com, updated 5 December 2026.
- [My blog runs on Laravel for Rust, and it still feels like Laravel](https://mischa.sigtermans.me/thought/my-blog-runs-on-laravel-for-rust) - Mischa Sigtermans, 7 December 2026.
- [13 years of Laravel, zero Rust: why I'm rewriting an app with AI agents](https://laravelrustdeveloper.com/blog/why-im-rewriting-an-app-in-laravel-rust/) - Josip Codes, 7 December 2026.
- [Laravel Rust stats: downloads, GitHub stars and releases](https://rustlaravel.com/stats/) - rustlaravel.com, updated twice a day.
- [Laravel Rust vs Loco vs Larust](https://rustlaravel.com/posts/laravel-rust-vs-loco-vs-larust/) - rustlaravel.com, 8 December 2026.
- [What keeps a Laravel Cloud app awake](https://oxleaf.dev/blog/laravel-cloud-scale-to-zero) - Oxleaf, 13 December 2026.
- [The admin panel is dead. Long live the admin panel!](https://tevkert.dev/blog/the-admin-panel-is-dead) - tevkert.dev, 25 December 2026.

---

Maintained by [Teneo](https://www.teneo.be/?utm_source=github&utm_medium=readme&utm_campaign=awesome-laravel-rust).
