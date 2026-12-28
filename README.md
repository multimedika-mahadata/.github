<div align="center">
  <h1>PT Multi Medika Mahadata</h1>

  <p>
    Membangun ekosistem teknologi pendidikan, operasional internal, &amp; layanan kesehatan digital di Indonesia.<br />
    Berfokus pada edukasi kedokteran, persiapan ujian nasional &amp; ASN kesehatan, PPDS/PPDGS, rekam medis elektronik, dan sistem ERP.
  </p>

  <p>
    <img src="https://img.shields.io/badge/Laravel-12-ff2d20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel 12" />
    <img src="https://img.shields.io/badge/Filament-v4-fdae4b?style=for-the-badge" alt="Filament v4" />
    <img src="https://img.shields.io/badge/React-19-61dafb?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
    <img src="https://img.shields.io/badge/TanStack-Start_%26_Router-ef4444?style=for-the-badge&logo=react&logoColor=white" alt="TanStack" />
    <img src="https://img.shields.io/badge/TypeScript-5-3178c6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Bun-Runtime-000000?style=for-the-badge&logo=bun&logoColor=white" alt="Bun" />
  </p>
</div>

---

## Tentang Kami

**PT Multi Medika Mahadata** adalah perusahaan teknologi kesehatan yang menaungi berbagai platform edukasi kedokteran, persiapan karier medis, solusi digital klinik, serta sistem operasional internal perusahaan di Indonesia.

## Ekosistem Produk

| Brand / Unit | Deskripsi | Website |
| --- | --- | --- |
| **Multimedika** | Portal utama & profil perusahaan PT Multi Medika Mahadata yang memayungi seluruh lini bisnis dan produk kesehatan digital. | [multimedika.id](https://multimedika.id) |
| **DokterPost** | Platform workshop, webinar, baksos, bundling, membership, dan blog edukasi kedokteran. | [dokterpost.com](https://dokterpost.com) |
| **DokterCares** | Platform bimbingan belajar, try out, webinar, rekomendasi PPDS/PPDGS, & layanan persiapan karier dokter spesialis. | [doktercares.com](https://doktercares.com) |
| **DokterTKHI** | Bimbingan belajar, simulasi CAT, webinar interaktif, dan latihan per topik seleksi Tenaga Kesehatan Haji Indonesia. | [doktertkhi.com](https://doktertkhi.com) |
| **DokterPNS** | Platform persiapan seleksi ASN (CPNS & PPPK) untuk dokter & tenaga kesehatan lengkap dengan info formasi SSCASN. | [dokterpns.com](https://dokterpns.com) |
| **UKOMNAS** | Platform persiapan Ujian Kompetensi Nasional dengan simulasi CBT, pembahasan interaktif, dan fitur AI. | [ukomnas.com](https://ukomnas.com) |
| **DokterEMR** | Rekam Medis Elektronik terintegrasi **SATUSEHAT** untuk praktik mandiri dan klinik. | [dokteremr.com](https://dokteremr.com) |
| **ERP Multimedika** | Sistem Enterprise Resource Planning internal untuk operasional, keuangan, SDM, dan manajemen lintas brand. | Internal |

## Peta Repository Utama

| Repository | Peran | Stack |
| --- | --- | --- |
| [`workspace-dokterpost`](https://github.com/multimedika-mahadata/workspace-dokterpost) | Backend multi-brand, panel admin terpusat, API blog lintas brand, & MCP Server (OAuth 2.1) | Laravel 12 · Filament v4 · PostgreSQL · Redis · FrankenPHP |
| [`workshopdokterpost-tanstack-frontend`](https://github.com/multimedika-mahadata/workshopdokterpost-tanstack-frontend) | Frontend katalog workshop, webinar, membership & blog DokterPost | TanStack Start · React 19 · Bun · Tailwind v4 |
| [`doktertkhi-tanstack-frontend`](https://github.com/multimedika-mahadata/doktertkhi-tanstack-frontend) | Frontend bimbingan belajar, kuis, & latihan topik DokterTKHI | React 19 · TanStack Router · Bun · Tailwind v4 |
| [`dokterpns-tanstack-frontend`](https://github.com/multimedika-mahadata/dokterpns-tanstack-frontend) | Frontend persiapan CPNS/PPPK, formasi SSCASN & analitik DokterPNS | TanStack Start · React 19 · Bun · Tailwind v4 |
| [`ukomnas-tanstack-start-frontend`](https://github.com/multimedika-mahadata/ukomnas-tanstack-start-frontend) | Frontend simulasi CBT, pembahasan & AI UKOMNAS | TanStack Start · React 19 · Bun · Tailwind v4 |
| `backend-doktercares` | Backend, panel admin, API, & MCP User Lookup DokterCares | Laravel 12 · Filament v4 · Laravel MCP · Passport |
| `doktercares-tanstack-start` | Frontend utama platform DokterCares | TanStack Start · React 19 · Bun · Tailwind v4 |
| `doktercares-website-rekomendasi-ppds-ppdgs` | Website rekomendasi PPDS/PPDGS DokterCares | Frontend Web |
| `dokteremr-nextjs-frontend` | Landing site & blog resmi DokterEMR | TanStack Start · React 19 · Bun · Tailwind v4 |
| `erp` *(internal)* | Sistem ERP internal PT Multi Medika Mahadata | Internal Web App |
| `multimedika` *(internal)* | Website profil perusahaan PT Multi Medika Mahadata | Company Profile Web |

## Tech Stack Standar

- **Backend:** PHP 8.3+, Laravel 12, Filament v4, Laravel Octane (FrankenPHP), PostgreSQL (multi-DB per brand), Redis, Google Cloud Storage, Laravel MCP
- **Frontend:** React 19, TypeScript, TanStack Start / Router, TanStack Query, Tailwind CSS v4, Bun
- **Auth & Integrasi:** Sanctum, Passport, OAuth 2.1 (PKCE), Better Auth, Midtrans, Doku, Sentry
- **Code Quality:** Biome, ESLint, `oxlint`, `knip`, `react-doctor`, Conventional Commits

## Standar Pengembangan & Kontribusi

1. **Branching:** selalu buat branch baru dari `development` (misal `feat/<nama>` atau `fix/<nama>`).
2. **Commit Message:** gunakan format [Conventional Commits](https://www.conventionalcommits.org/).
3. **Dokumentasi:** simpan seluruh dokumentasi arsitektur, API, operasional, dan keamanan di folder `docs/` pada masing-masing repository.
4. **Quality Gate:** pastikan `build`, `lint`, dan `typecheck` (atau `php -l` untuk PHP) lolos sebelum membuka Pull Request.

---

<div align="center">
  <sub>&copy; 2026 PT Multi Medika Mahadata · Surabaya, Indonesia</sub>
</div>
