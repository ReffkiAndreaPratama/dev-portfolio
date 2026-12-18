# Kumpulan Project Rust & Portfolio

Repositori ini berisi kumpulan project latihan dan portfolio yang saya bangun sendiri, mulai dari ratusan project kecil Rust sampai aplikasi full-stack.

## Isi repositori

| Folder | Isi | Teknologi |
|---|---|---|
| [`rust-projects/`](rust-projects/) | **254 project Rust** (CLI + GUI) plus library bersama `shared/` | Rust (standard library saja) |
| [`professional-projects-expert/`](professional-projects-expert/) | **6 project portfolio tingkat expert**: distributed task queue, AI content platform, RTS multiplayer, anomaly detection, encrypted messaging, micro-services | Go, Next.js, Godot, Python, React, Docker |
| [`beres-rs/`](beres-rs/) | **Beres** - CLI Rust untuk statistik folder, cari duplikat, rapikan dan bersihkan folder | Rust (standard library saja) |
| [`saas-i18n-template/`](saas-i18n-template/) | Template SaaS multi-bahasa siap produksi | Next.js, TypeScript, Tailwind, next-intl |

## Prasyarat

- **Rust** (toolchain stable) - untuk `rust-projects` dan `beres-rs`
- **Node.js 18+** - untuk `professional-projects-expert/project-2`, `project-5`, dan `saas-i18n-template`
- **Go** - untuk `professional-projects-expert/project-1`
- **Python 3** - untuk `professional-projects-expert/project-4`

## Build cepat

```powershell
# Rust workspace (254 project)
cd rust-projects
cargo test --workspace
cargo build --release

# Beres
cd beres-rs
cargo build --release

# SaaS template
cd saas-i18n-template
npm install
npm run dev
```

Setiap folder punya README sendiri dengan petunjuk lengkap.

## Lisensi

[MIT](LICENSE) © 2026 Reffki Andrea Pratama
