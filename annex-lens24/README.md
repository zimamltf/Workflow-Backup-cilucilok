# Paket Lengkap Skill Bug Bounty Research

Paket ini berisi seluruh berkas skill riset bug bounty yang diberikan, disalin utuh agar bisa disimpan dan dibaca mandiri. Dokumen teknis sumber tetap dalam bahasa Inggris supaya istilah keamanan, nama kerentanan, dan instruksi aslinya tidak berubah.

## Isi paket

- `SKILL.md` — tujuan, alur kerja inti, aturan keselamatan, dan peta referensi.
- `references/methodology.md` — cara membangun threat model, meninjau kode/arsitektur, menguji alur identitas dan logika bisnis, memvalidasi temuan dengan aman, menilai tingkat dampak, memeriksa duplikasi, serta menulis laporan.
- `references/web2.md` — katalog keluarga risiko Web2: identitas dan otorisasi, injeksi, web/browser, API/protokol, logika bisnis, aplikasi klien, cloud/rantai pasok, privasi, kasus tepi, dan pemeriksaan kebocoran data/API.
- `references/web3.md` — katalog risiko smart contract, EVM/account abstraction, Starknet/Cairo, Solana dan runtime lain, DeFi, wallet, bridge/cross-chain, node/konsensus/kriptografi/ZK, serta validasi aman.
- `BUG-BOUNTY-RESEARCH-COMPLETE.md` — seluruh empat dokumen di atas dalam satu berkas Markdown untuk dibaca atau dicari dengan mudah.

## Cara memakai

Mulai dengan `SKILL.md`: pastikan program mengizinkan pengujian dan pahami aset, versi, batas, serta metode yang diperbolehkan. Setelah memetakan sistem, buka referensi yang sesuai—Web2, Web3, dan/atau metodologi. Katalog adalah daftar cakupan untuk membantu berpikir, bukan daftar yang harus diuji membabi buta; sebuah kategori baru menjadi temuan setelah kontrol penyerang, batas keamanan yang dilanggar, dan dampak aman terbukti.

Prioritaskan validasi dengan kode, pengujian lokal, mock, fork lokal, testnet, atau staging yang disetujui. Jangan melampaui ruang lingkup, menyentuh dana/pengguna lain, membebani layanan, atau mengirim laporan maupun melakukan transaksi tanpa otorisasi yang jelas.
