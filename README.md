# Indodax Screener

Dashboard screener kripto untuk pasar Indodax: daftar semua pasangan IDR dengan harga, perubahan 24 jam, volume, serta halaman detail tiap pasangan berisi order book dan transaksi terakhir. Tampilan gelap bergaya terminal trading, warna hijau/merah untuk naik/turun.

Situs: https://indodax-screener.netlify.app

## Fitur

- **Ringkasan pasar**: total volume 24 jam, kenaikan tertinggi, dan penurunan terbesar.
- **Tabel pasangan**: harga (IDR), perubahan 24 jam, tertinggi/terendah 24 jam, volume; bisa dicari (BTC, ETH, ...) dan ditampilkan per halaman.
- **Detail pasangan**: order book (bid/ask) dan riwayat transaksi terbaru.
- **Muat ulang** data sesuai kebutuhan.

Data diambil dari API publik Indodax (`/api/summaries`, `/api/ticker_all`, `/api/pairs`, `/api/depth/{pair}`, `/api/trades/{pair}`). Tidak perlu akun atau kunci API.

## Teknologi

| Bagian | Isi |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, komponen shadcn/ui (`src/frontend`) |
| Backend | Motoko di Internet Computer (`src/backend`), awalnya dibuat dengan Caffeine |
| Deploy | Netlify (frontend statis) |

Rancangan visual dijelaskan di [DESIGN.md](DESIGN.md); panduan untuk agen AI di [AGENTS.md](AGENTS.md).

## Menjalankan lokal

Butuh Node.js 16+ dan pnpm.

```bash
pnpm install
pnpm --filter @caffeine/template-frontend dev     # server pengembangan
pnpm build                                        # build semua paket -> src/frontend/dist
```

Folder `src/frontend/dist/` tidak disimpan di repo; buat ulang dengan `pnpm build`.

## Kontribusi

Lihat [CONTRIBUTING.md](CONTRIBUTING.md), [Kode Etik](CODE_OF_CONDUCT.md), dan [Kebijakan keamanan](SECURITY.md).

## Lisensi

Berlisensi [MIT](LICENSE): bebas dipakai, diubah, dan dibagikan, termasuk untuk keperluan komersial, asalkan pemberitahuan hak cipta dan lisensi tetap disertakan.

Data pasar milik Indodax. Aplikasi ini bukan produk resmi Indodax dan bukan saran investasi.
