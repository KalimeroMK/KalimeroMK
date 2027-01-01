<div align="center">

# Hi there, I'm Zoran Bogoevski! 👋

### **Software Architect & Technical Lead | Modern PHP — Laravel, Yii & Symfony | Member of [Yii Software](https://github.com/orgs/yiisoft/people)**
An accomplished Software Architect based in **Skopje**, with over **15 years of experience** bridging the gap between legacy stability and bleeding-edge innovation. I design high-performance, scalable SaaS solutions — and I believe **quality speeds up delivery**.

</div>

---

### 👨‍💻 About Me

- 🏗️ **Currently:** Leading the architecture of a large-scale BI platform handling **90M+ records** — Domain-Driven Modular Monolith, 100% test coverage (Pest), strictly typed.
- 💻 **Core Focus:** High-performance backend systems with **Modern PHP, Laravel**, Elasticsearch and Redis.
- 📐 **Technical Strategy:** Breaking down complex business requirements into modular, maintainable architectures (DDD, Actions, DTOs).
- ⚡ **Performance Engineering:** Scaling applications on AWS and Docker, optimizing queries for massive datasets.
- 👥 **Leadership:** Agile Team Lead fostering mentorship culture — setting standards (CI/CD, Static Analysis) that elevate the whole team's output.
- 🎯 **Open to:** Principal Software Developer or Senior Architect roles.

---

### 📦 Packages

- [yiisoft/scheduler](https://github.com/yiisoft/scheduler) — Recurring tasks and cron-style scheduling for PHP: one cron entry or a long-running worker runs the due tasks, with missed-run catch-up, overlap prevention and failure handling. Written by me and adopted by the Yii organization.

---

### 🌍 Last Open Source Contributions

- [symfony/symfony#67981](https://github.com/symfony/symfony/pull/67981) — [SecurityBundle] Add reusable token handlers under `security.token_handlers`, so several `access_token` firewalls can reference one handler by name, each with its own `audience`
- [symfony/symfony#67608](https://github.com/symfony/symfony/pull/67608) — [Scheduler] Add `isolated` and `timeout` options to `#[AsCronTask]` and `#[AsPeriodicTask]`, so a scheduled command can run in its own PHP process and a hanging one no longer holds up the other tasks on the worker
- [yiisoft/db-mysql#496](https://github.com/yiisoft/db-mysql/pull/496) — Load `CHECK` constraints from `information_schema` in `getTableChecks()` and `getSchemaChecks()`, which used to throw `NotSupportedException`, on MariaDB and MySQL 8.0.16+
- [symfony/symfony#67908](https://github.com/symfony/symfony/pull/67908) — [Filesystem] Add `Filesystem::tempDir()` to create a unique temporary directory in one step, without the race between `unlink()` and `mkdir()` that the usual `tempnam()` workaround has
- [yiisoft/cache#170](https://github.com/yiisoft/cache/pull/170) — Fix `PrefixedCache::getMultiple()` returning prefixed keys, which made `Cache::psr()->getMultiple()` return the default for every key and a `TagDependency` always read as changed when `PrefixedCache` was the handler
- [yiisoft/db-mysql#491](https://github.com/yiisoft/db-mysql/pull/491) — Support `$cascade` in `Command::dropTable()`, which used to throw `NotSupportedException`: the table is dropped, then the foreign keys of other tables that still reference it
- [yiisoft/db-mysql#478](https://github.com/yiisoft/db-mysql/pull/478) — Fix HY093 in `loadTableForeignKeys()` when prepare emulation is off
- [yiisoft/active-record#598](https://github.com/yiisoft/active-record/pull/598) — Reset a relation named as a property when the property is unset
- [symfony/symfony#67696](https://github.com/symfony/symfony/pull/67696) — [Form] Add an `inherit_required` option to `CollectionType` and `PolymorphicCollectionType`, so a collection with `required => false` no longer forces every entry and the prototype to be optional too
- [symfony/symfony#68665](https://github.com/symfony/symfony/pull/68665) — [FrameworkBundle][HttpKernel][Serializer] Add a `serializer` option to `#[MapRequestPayload]`, `#[MapQueryString]` and `#[Serialize]`, so a single controller or argument can use a named serializer instead of the application default
- [symfony/symfony#67963](https://github.com/symfony/symfony/pull/67963) — [SecurityBundle] Default the OIDC and OAuth2 token handlers' audience to the URL configured as `resource_metadata.resource`, avoiding duplicate configuration
- [symfony/symfony#67962](https://github.com/symfony/symfony/pull/67962) — [Form] Review and correct Macedonian (mk) translations
- [symfony/symfony#67944](https://github.com/symfony/symfony/pull/67944) — [HttpKernel] Release the cache lock when a revalidated response is not stored, which in a long-running worker kept the lock until a restart and answered every other worker with a 503
- [laravel/framework#62345](https://github.com/laravel/framework/pull/62345) — Respect `Model::preventLazyLoading()` when streaming models with `cursor()`, which used to let strict mode slip
- [symfony/symfony#67915](https://github.com/symfony/symfony/pull/67915) — [Finder] Fix three bracket expressions `Glob::toRegex()` got wrong, two of which compiled to a regex PCRE refuses
- [symfony/symfony#67865](https://github.com/symfony/symfony/pull/67865) — [Form] Only skip the constraints when a `validation_groups` callable returns `false`, so a child whose transformation failed still reports its error
- [symfony/symfony#67201](https://github.com/symfony/symfony/pull/67201) — [ErrorHandler] Report attributes whose class does not exist in or below the namespace they are used in, so a forgotten `use` statement no longer leaves the attribute silently doing nothing
- [symfony/symfony#66870](https://github.com/symfony/symfony/pull/66870) — [Messenger] Add `--stop-when-empty` to `messenger:consume`, so a worker handles the queued messages and exits instead of waiting for new ones
- [yiisoft/active-record#591](https://github.com/yiisoft/active-record/pull/591) — Add `LazyLoadGuard` and `LazyLoadGuardTrait` to detect N+1 queries: a relation lazy-loaded by a second record of the same result set is logged, or throws in strict mode, naming the relation to eager load
- [symfony/symfony#66797](https://github.com/symfony/symfony/pull/66797) — [Scheduler] Add `ExcludeTimeOfDayTrigger`, so a recurring task can skip a daily time window such as a nightly maintenance or backup window
- [symfony/symfony#66782](https://github.com/symfony/symfony/pull/66782) — [Scheduler] Add a `stamps` option to `#[AsCronTask]` and `#[AsPeriodicTask]`, so a scheduled task can carry Messenger stamps
- [symfony/symfony#66781](https://github.com/symfony/symfony/pull/66781) — [Scheduler] Look inside the `Envelope` when describing a task, so a wrapped message can use hashed cron expressions and `debug:scheduler` names the task
- [symfony/symfony#66696](https://github.com/symfony/symfony/pull/66696) — [Process] Don't let inherited `SYMFONY_DOTENV_VARS` override explicitly passed env vars
- [symfony/symfony#66622](https://github.com/symfony/symfony/pull/66622) — [Console] Support lists of backed enums in `#[Argument]` and `#[Option]` via variadic parameters and `list<Enum>` PHPDoc types
- [symfony/symfony#66620](https://github.com/symfony/symfony/pull/66620) — [Process] Fix `waitUntil()` missing output read by `isRunning()` on Windows
- [symfony/symfony#66211](https://github.com/symfony/symfony/pull/66211) — [KeyManagement] Let `store.max_age` express "never rotate" with `null`
- [symfony/symfony#66205](https://github.com/symfony/symfony/pull/66205) — Review Macedonian (mk) translations for Validator, Form and Security
- [php/frankenphp#2615](https://github.com/php/frankenphp/pull/2615) — Official [Yii 3 page](https://frankenphp.dev/docs/yii3/) for the FrankenPHP docs: Docker image, local Caddyfile setup and worker mode via `yiisoft/yii-runner-frankenphp`
- [yiisoft/db#1199](https://github.com/yiisoft/db/pull/1199) — Add `UuidValue` for portable UUID binding, with driver builders in [db-mysql#482](https://github.com/yiisoft/db-mysql/pull/482), [db-sqlite#432](https://github.com/yiisoft/db-sqlite/pull/432) and [db-oracle#411](https://github.com/yiisoft/db-oracle/pull/411)
- [yiisoft/router#296](https://github.com/yiisoft/router/pull/296) — Allow backed enumerations as route name in `Route::name()`
- [yiisoft/db#1196](https://github.com/yiisoft/db/pull/1196) — Add `SerializationFailureException` for SQLSTATE 40001
- [yiisoft/http-middleware#31](https://github.com/yiisoft/http-middleware/pull/31) — Add ETag value normalization to `HttpCacheMiddleware`
- [laravel/framework#61285](https://github.com/laravel/framework/pull/61285) — Fix route name lost when `RouteRegistrar` action is not callable (Laravel 13)
- [yiisoft/db#1190](https://github.com/yiisoft/db/pull/1190) — Index schema metadata by table name
- [yiisoft/yii-sentry#52](https://github.com/yiisoft/yii-sentry/pull/52) — Sentry cron monitoring via check-ins
- [yiisoft/db-migration#356](https://github.com/yiisoft/db-migration/pull/356) — Friendly error with ready-to-use `cp` command when running `yii-db-migration` without config

---

### 🧰 My Starter Kits

- [Modular-Yii3](https://github.com/KalimeroMK/Modular-Yii3) — Yii3 starter with a modular, service-oriented layout: describe a module in `modules.yaml` and one command writes the model, repository, service, DTOs, HTTP actions, routes, DI wiring, migration and tests
- [Modular-Laravel](https://github.com/KalimeroMK/Modular-Laravel) — Laravel modular architecture & SOA starter for API-first applications
- [Slim4MVC](https://github.com/KalimeroMK/Slim4MVC) — Slim 4 MVC starter: Docker setup, Illuminate Database migrations, JWT, PHPStan clean

---

### 🔧 Technologies I Work With:

| | |
|---|---|
| **Backend** | <img src="https://img.shields.io/badge/-PHP-333333?style=for-the-badge&logo=php" alt="PHP" /> <img src="https://img.shields.io/badge/-Laravel-333333?style=for-the-badge&logo=laravel" alt="Laravel" /> <img src="https://img.shields.io/badge/-Yii-333333?style=for-the-badge&logo=yii" alt="Yii" /> <img src="https://img.shields.io/badge/-Symfony-333333?style=for-the-badge&logo=symfony" alt="Symfony" /> <img src="https://img.shields.io/badge/-Slim_4-333333?style=for-the-badge&logo=php" alt="Slim 4" /> |
| **Architecture** | <img src="https://img.shields.io/badge/-DDD-333333?style=for-the-badge" alt="DDD" /> <img src="https://img.shields.io/badge/-Modular_Monolith-333333?style=for-the-badge" alt="Modular Monolith" /> <img src="https://img.shields.io/badge/-SOLID-333333?style=for-the-badge" alt="SOLID" /> <img src="https://img.shields.io/badge/-REST-333333?style=for-the-badge&logo=openapiinitiative" alt="REST" /> <img src="https://img.shields.io/badge/-GraphQL-333333?style=for-the-badge&logo=graphql" alt="GraphQL" /> <img src="https://img.shields.io/badge/-Microservices-333333?style=for-the-badge" alt="Microservices" /> |
| **Data** | <img src="https://img.shields.io/badge/-MySQL-333333?style=for-the-badge&logo=mysql" alt="MySQL" /> <img src="https://img.shields.io/badge/-MongoDB-333333?style=for-the-badge&logo=mongodb" alt="MongoDB" /> <img src="https://img.shields.io/badge/-Redis-333333?style=for-the-badge&logo=redis" alt="Redis" /> <img src="https://img.shields.io/badge/-Elasticsearch-333333?style=for-the-badge&logo=elasticsearch" alt="Elasticsearch" /> |
| **Quality** | <img src="https://img.shields.io/badge/-Pest-333333?style=for-the-badge" alt="Pest" /> <img src="https://img.shields.io/badge/-PHPUnit-333333?style=for-the-badge" alt="PHPUnit" /> <img src="https://img.shields.io/badge/-PHPStan-333333?style=for-the-badge" alt="PHPStan" /> <img src="https://img.shields.io/badge/-Laravel_Pint-333333?style=for-the-badge" alt="Laravel Pint" /> <img src="https://img.shields.io/badge/-Rector-333333?style=for-the-badge" alt="Rector" /> |
| **DevOps** | <img src="https://img.shields.io/badge/-Docker-333333?style=for-the-badge&logo=docker" alt="Docker" /> <img src="https://img.shields.io/badge/-GitHub_Actions-333333?style=for-the-badge&logo=githubactions" alt="GitHub Actions" /> <img src="https://img.shields.io/badge/-Jenkins-333333?style=for-the-badge&logo=jenkins" alt="Jenkins" /> <img src="https://img.shields.io/badge/-AWS-333333?style=for-the-badge" alt="AWS" /> <img src="https://img.shields.io/badge/-Nginx-333333?style=for-the-badge&logo=nginx" alt="Nginx" /> <img src="https://img.shields.io/badge/-Apache-333333?style=for-the-badge&logo=apache" alt="Apache" /> <img src="https://img.shields.io/badge/-Linux-333333?style=for-the-badge&logo=linux" alt="Linux" /> |
| **Integrations** | <img src="https://img.shields.io/badge/-Stripe-333333?style=for-the-badge&logo=stripe" alt="Stripe" /> <img src="https://img.shields.io/badge/-PayPal-333333?style=for-the-badge&logo=paypal" alt="PayPal" /> <img src="https://img.shields.io/badge/-Casys-333333?style=for-the-badge" alt="Casys" /> <img src="https://img.shields.io/badge/-Halkbank-333333?style=for-the-badge" alt="Halkbank" /> |
---

### 🏆 Top Contributions
<div align="center">
<img src="profile-summary-card-output/dark/0-profile-details.svg" width="100%" alt="Profile Details" />
<img src="profile-summary-card-output/dark/1-repos-per-language.svg" width="49%" alt="Repos per Language" />
<img src="profile-summary-card-output/dark/2-most-commit-language.svg" width="49%" alt="Most Commit Language" />
<img src="profile-summary-card-output/dark/3-stats.svg" width="49%" alt="Stats" />
<img src="profile-summary-card-output/dark/4-productive-time.svg" width="49%" alt="Productive Time" />
</div>

---

### 📫 Get in Touch:

<div align="center">

Feel free to connect with me and explore my projects. Let's code something awesome together! 🚀

<a href="https://zorandev.info">
  <img src="https://img.shields.io/badge/zorandev.info-%23000000.svg?logo=googlechrome&logoColor=white" alt="Website" />
</a>
<a href="https://www.linkedin.com/in/zoran-bogoevski/">
  <img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="mailto:zbogoevski@gmail.com">
  <img src="https://img.shields.io/badge/Email-D14836.svg?logo=gmail&logoColor=white" alt="Email" />
</a>

</div>
