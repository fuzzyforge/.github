# Contributing to FuzzyForge

Thank you for considering contributing to a **[FuzzyForge](https://fuzzyforge.org/)** project!  
This guide covers our engineering standards, visual identity, documentation conventions, and release practices across all repositories in the `@fuzzyforge` organization.

---

## 1. Engineering Principles

Every FuzzyForge project follows the same core principles:

- **Lightweight & self-hostable** — Applications should run comfortably on modest hardware (down to a **Raspberry Pi 3 B+** with 1 GB RAM) with multi-arch OCI images (`linux/amd64`, `linux/arm64`).
- **Pertinent open-source bricks** — Use proven foundations (**Apache Camel**, **Apache Lucene**, **Yupiik Fusion**, **PostgreSQL**, **React PWA**) where they genuinely solve a real need — never over-engineered.
- **Privacy-first** — Zero telemetry, zero vendor lock-in, standard **OIDC + Passkeys** authentication (Pocket ID / Keycloak) with a local zero-auth dev mode.
- **Open Source** — All contributions are licensed under the **Apache License 2.0** (include the Apache 2.0 header in new source files).

---

## 2. Visual Identity & UI Skin (Dark-First)

All FuzzyForge web apps, landing pages, and documentation sites share a unified **dark-first** palette matching **[fuzzyforge.org](https://fuzzyforge.org/)**:

| Token | Value | Usage |
| --- | --- | --- |
| `--bg` | `#0a0a0f` | Main page background |
| `--surface` | `#13131a` | Cards, panels, modals |
| `--surface-2` | `#1b1b25` | Secondary blocks, inputs, tags |
| `--border` | `#272734` | Default borders (`#3a3a4d` strong) |
| `--text` | `#f4f4f6` | Primary text |
| `--muted` | `#a1a1b0` | Secondary / helper text |
| `--amber` / `--amber-bright` | `#f59e0b` / `#fbbf24` | Primary CTAs, active tabs, hover accents |
| `--sky` | `#38bdf8` | Links, secondary accents, source badges |
| `--violet` | `#a78bfa` | Tertiary gradient & accent |

- **Typography**: `Inter` (UI/body) + `JetBrains Mono` (code, badges, technical metadata).
- **Signature effects**: subtle fixed cosmic eclipse `radial-gradient` backdrop (amber / sky / violet), sticky translucent header (`rgba(10, 10, 15, 0.8)` + `backdrop-filter: blur(14px)`), amber hover borders on cards.
- **Light mode**: optional toggle is welcome (with clean contrast), but **dark mode must be the default**.

---

## 3. Code & Architecture Guidelines

### Backend (Java 21 · Yupiik Fusion · Apache)
- Target **Java 21** and compile-time dependency injection with **Yupiik Fusion** (`@ApplicationScoped`, `@RootConfiguration`, `@HttpMatcher`, `@JsonModel`).
- **Fusion proxy guard**: Fusion generates `$FusionSubclass` proxies calling `super(null, ...)` — any `@ApplicationScoped` constructor that dereferences injected dependencies or starts background resources (Camel context, Lucene writer, DB tables) **must guard against `null` arguments** and have a unit test covering it.
- Keep SQL direct and clean (`ContextLessDatabase` + `TransactionManager`), with automatic `CREATE TABLE IF NOT EXISTS` and indexes.
- Write **JUnit 5** unit tests for parsers, rule/business logic, search indexes, and security checks.

### Frontend (React 19 · TypeScript · Vite PWA)
- Keep bundles lean (use `React.lazy` for heavy views) and ensure `npm run build` (`tsc -b && vite build`) passes cleanly with zero TypeScript errors.
- Avoid committing build outputs (`dist/`, `target/`, `node_modules/`, `*.tsbuildinfo`).

---

## 4. Bilingual Documentation (`*-doc/` & READMEs)

Every user-facing feature or architecture change must update:
1. Both **`README.md` (EN)** and **`README.fr.md` (FR)**.
2. The project's **Yupiik Minisite** documentation (`<project>-doc/`):
   - Reference the shared theme hosted at **[https://theme.fuzzyforge.org/](https://theme.fuzzyforge.org/)** ([`fuzzyforge/theme`](https://github.com/fuzzyforge/theme)) in `pom.xml` (zero CSS/JS duplication across repos):
     ```xml
     <customHead><![CDATA[<link rel="stylesheet" href="https://theme.fuzzyforge.org/minisite.css">]]></customHead>
     <customScripts><![CDATA[<script src="https://theme.fuzzyforge.org/minisite-lang-switch.js"></script>]]></customScripts>
     ```
   - Include a link back to `https://fuzzyforge.org/` in the header and footer.

---

## 5. CI/CD, Domains & Publishing a New Project

When initializing a new repository under `@fuzzyforge`:

1. **Maven Central resilience in GitHub Actions**:
   - Include `.github/maven-ci-settings.xml` (Google Maven Central mirror) and pass `-Daether.connector.http.retryHandler.count=5` to avoid transient `429 Too Many Requests` errors.
2. **Multi-arch OCI images (`docker.yml`)**:
   - Backend: build & push `amd64` + `arm64` via Jib using **`package jib:build -DskipTests`** (after running `test`).
   - Frontend: build & push `amd64` + `arm64` via Docker Buildx to `ghcr.io/fuzzyforge/<project>-web:latest`.
3. **Documentation subdomain (`<project>.fuzzyforge.org`)**:
   - In GitHub repository **Settings → Pages**, set **Source** to **GitHub Actions** and attach Custom domain `<project>.fuzzyforge.org` with **Enforce HTTPS**.
   - The `fuzzyforge.org` DNS zone is managed by the organization maintainer (`@lobtx`): open an issue or ping `@lobtx` on the PR to provision the `<project> → fuzzyforge.github.io` `CNAME` record (contributors can always test and deploy forks on their own `*.github.io` or custom domain).
   - In `.github/workflows/docs.yml`, always force `https://` on `BASE_URL` before running Maven to prevent Mixed Content issues:
     ```bash
     BASE_URL="${{ steps.pages.outputs.base_url }}"
     BASE_URL="${BASE_URL/#http:\/\//https:\/\/}"
     BASE_URL="${BASE_URL%/}"
     ```
4. **Showcase**:
   - Add the new project to [`fuzzyforge/website`](https://github.com/fuzzyforge/website) (`fuzzyforge.org`) and [`fuzzyforge/.github/profile/README.md`](https://github.com/fuzzyforge/.github/blob/main/profile/README.md).

---

## 6. Pull Request Checklist

- [ ] Open an issue first for major features or architectural changes.
- [ ] Keep PRs focused, clean, and free of secrets or `.env` files.
- [ ] All backend unit tests (`mvn test`) and frontend builds (`npm run build`) pass.
- [ ] Documentation (`README.md`, `README.fr.md`, and `*-doc/` if applicable) is updated.
- [ ] Use clear commit messages (Conventional Commits style: `feat:`, `fix:`, `docs:`, `ci:`, `refactor:`).
