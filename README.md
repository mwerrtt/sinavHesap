<p align="center"><img src="assets/banner.svg" width="100%" alt="SınavHesap: What do I need on the final? / Finalden kaç almam lazım?"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js_15-0a0f24?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 15">
  <img src="https://img.shields.io/badge/TypeScript_5-0a0f24?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5">
  <img src="https://img.shields.io/badge/Tailwind_CSS_4-0a0f24?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4">
  <img src="https://img.shields.io/badge/PostgreSQL_16-0a0f24?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 16">
  <img src="https://img.shields.io/badge/Prisma_6-0a0f24?style=flat-square&logo=prisma&logoColor=white" alt="Prisma 6">
  <img src="https://img.shields.io/badge/Docker_Compose-0a0f24?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose">
</p>

<p align="center">
  <a href="#features">Features</a> · <a href="#calculation">Calculation</a> · <a href="#getting-started">Getting started</a> · <a href="#admin-area">Admin</a> · <a href="#architecture">Architecture</a> · <a href="#türkçe">Türkçe</a>
</p>

SınavHesap is a full-stack exam grade calculator designed for Computer Programming students at İzmir University of Economics. Enter a midterm score, a project score and a target grade, and calculate the final exam score needed based on the selected course's assessment weights.

The application interface is in Turkish. Its admin area manages courses and displays recorded calculation history.

<p align="center">
  <img src="assets/screenshots/calculator.webp" width="66%" alt="Calculator with midterm 50, project 70 and target 60; the result says at least 60.00 is needed on the final">
  <img src="assets/screenshots/mobile.webp" width="29%" alt="The same calculation on a phone">
</p>

## Features



- Weighted final score calculation with two-decimal rounding.
- Result classification: feasible, already safe, or impossible to reach.
- Configurable course assessment weights and active course selection.
- Server-side input validation with Zod (scores from 0 to 100; weights totaling 100%).
- Admin authentication using JWT sessions and bcrypt password hashing.
- Persistent course and calculation records using Prisma and PostgreSQL.
- Local Docker Compose configuration with migrations and seed data.

## Calculation

The required final score is calculated using fractional weights:

```text
Required final = (target − project × project weight − midterm × midterm weight)
                 / final weight
```

### Default seeded courses

| Course | Project | Midterm | Final |
| --- | ---: | ---: | ---: |
| Object-Oriented Programming | 30% | 30% | 40% |
| Visual Programming | 30% | 30% | 40% |
| Database | 35% | 25% | 40% |

### Example

For a midterm score of 50, project score of 70 and target grade of 60, with weights of 30%, 30% and 40%:

`(60 − 50 × 0.30 − 70 × 0.30) / 0.40 = 60.00`

| Status | Meaning |
| --- | --- |
| `ALREADY_SAFE` | Required score ≤ 0 |
| `CAN_PASS` | Required score > 0 and ≤ 100 |
| `IMPOSSIBLE` | Required score > 100 |

> [!NOTE]
> This is an independent educational calculator, not an official university grade system. Confirm current course weights, minimum final exam requirements, rounding and other passing rules with your instructor. The current implementation assumes a positive final weight; zero-weight courses need additional validation before use.

## Getting started

### Docker Compose

```bash
git clone https://github.com/mwerrtt/sinavHesap.git
cd sinavHesap
docker compose up --build
```

Open <http://localhost:3000>. The app entrypoint applies migrations and seeds initial records.

### Without Docker for the app

Requirements: Node.js 20+, npm, PostgreSQL 16 (or Docker for the database).

```bash
git clone https://github.com/mwerrtt/sinavHesap.git
cd sinavHesap
npm ci
cp .env.example .env
docker compose up -d postgres
```

When using the Compose database from your host, set the port in `.env`'s `DATABASE_URL` to **5433**, not 5432. For a separately installed database, use its actual connection details. Replace `JWT_SECRET` with a strong random value.

```bash
npm run db:migrate:deploy
npm run db:seed
npm run dev
```

Open <http://localhost:3000>.

## Admin area

<p align="center"><img src="assets/screenshots/admin.webp" width="100%" alt="Admin dashboard with course weights and the latest calculations"></p>

The admin login is at `/admin/login`. The seed script (`prisma/seed.ts`) creates a known local demo account. Use it only in a disposable local environment.

> [!WARNING]
> Do not expose the default Compose configuration to the public internet. Replace the hard-coded seed password, existing seeded account credentials, database credentials and JWT secret before deployment. The seed script does not reset an existing user's password. Calculation records are stored in the database; avoid entering sensitive data. Review authentication, authorization and deployment security before public use.

## Architecture

```mermaid
flowchart LR
    U[Student interface] --> A[Next.js API routes]
    D[Admin interface] --> H[JWT authentication]
    H --> A
    A --> V[Zod validation]
    V --> G[Grade calculator]
    V --> P[Prisma ORM]
    G --> P
    P --> DB[(PostgreSQL)]
```

| Layer | Technology |
| --- | --- |
| Web framework | Next.js 15 / React 19 |
| Language | TypeScript 5 |
| Styling | Tailwind CSS 4 |
| Database | PostgreSQL 16 / Prisma 6 |
| Validation | Zod |
| Authentication | jose / bcryptjs |
| Local orchestration | Docker Compose |

<details>
<summary><b>Pages and API</b></summary>

| Route | Purpose |
| --- | --- |
| `/` | Grade calculator |
| `/about` | Project information |
| `/admin/login` | Admin sign-in |
| `/admin` | Admin dashboard |
| `/admin/courses` | Course management |
| `/admin/calculations` | Calculation history |
| `GET /api/courses` | Active courses |
| `POST /api/calculate` | Calculate and save a result |
| `/api/admin/*` | Admin course and calculation endpoints |
| `/api/auth/login`, `/api/auth/logout` | Authentication endpoints |

</details>

<details>
<summary><b>Repository structure</b></summary>

```text
sinavHesap/
├── src/
│   ├── app/                 # Pages, admin panel and API routes
│   ├── components/          # Calculator, admin and UI components
│   ├── lib/                 # Calculation, validation and authentication
│   └── styles/              # Global styling
├── prisma/                  # Schema, migrations and seed data
├── assets/                  # README banner and screenshots
├── docker-compose.yml
├── Dockerfile
└── README.md
```

</details>

## Development

```bash
npm run build
npm run db:generate
npm run db:migrate
npm run db:migrate:deploy
npm run db:seed
```

There’s no automated test suite yet. The screenshots show the app running locally with the seeded courses.

## Türkçe

**Finalden kaç alman gerektiğini sınavdan önce öğren.**

SınavHesap, İzmir Ekonomi Üniversitesi Bilgisayar Programcılığı öğrencileri için geliştirilmiş eğitim amaçlı bir not hesaplama uygulamasıdır. Vize, proje ve hedef notunu kullanarak seçilen dersin değerlendirme ağırlıklarına göre gereken final puanını hesaplar. Yönetim panelinden dersler ve değerlendirme oranları düzenlenebilir; hesaplama geçmişi PostgreSQL'de saklanır.

Yerelde çalıştırmak için Docker Compose kurulu olduğunda `docker compose up --build` komutunu kullan. Uygulama `http://localhost:3000` adresinde açılır. Manuel kurulumda Docker veritabanı için `.env` dosyasında 5433 portunu kullan. Varsayılan demo hesabı ve sırlar yalnızca yerel geliştirme içindir; canlı ortamda kullanılmamalıdır.

Sonuçlar resmî geçme garantisi değildir. Güncel ders ağırlıklarını, final alt sınırını ve üniversitenin değerlendirme kurallarını ayrıca doğrula.
