# Improvisasi & Improvement

## Brief = goal, bukan resep
- Worker brief membawa GOAL + evidence bar, bukan langkah kaku. Mandat improvisasi eksplisit: jalur bernama lambat/terblokir = cari rute lebih murah ke bukti yang SAMA, laporkan yang diubah.
- Stall ±15 mnt tanpa progres = ganti rute atau lapor balik, jangan grinding (pelajaran: census brute-force 49 mnt padahal populasi kecil, targeted read cukup).
- Worker mengeksekusi huruf brief; brief yang buruk menghasilkan kerja yang buruk — brief wajib amunisi lengkap (lensa, teknik, skill stack) supaya improvisasi tetap di dalam standar.

## Pecut v2 — improve & report
- Tiap run meninggalkan sistem lebih baik: record terkoreksi, script/harness reusable, catatan method lebih tajam, perbaikan antrean/tooling, pelajaran terfile.
- Completion wajib baris IMPROVEMENT: apa yang membaik + di mana artefaknya. "No improvement — karena X" jujur boleh, diam tidak boleh.
- Improvement yang durable dipromosikan turn itu juga (AGENTS.md / skill audit / memory).

## Contoh improvisasi yang sah
- Egress VM mati: crawler/fetch GET-only adalah vantage berbeda; box eksternal bukan vantage independen bila jalur keluarnya sama.
- Rig lokal kelas vendor asli menggantikan live leg yang terblokir, dengan batas jujur ditulis (yang belum terbukti dinamai, bukan diklaim).
- Targeted read menggantikan scan massal; model/harness menggantikan device yang tak ada, remainder device dinamai.
- Encoder/args diverifikasi sebelum sim (address-encoder untuk uint = qty 0); sim value-0 tidak membuktikan gratis bila fee gas-price-dependent — re-sim dengan gasPrice realistis.
- Hardlink untuk clone besar, jangan edit in-place file hardlinked (tulis temp + replace); /tmp tidak selamat dari restart — work dir persisten.
