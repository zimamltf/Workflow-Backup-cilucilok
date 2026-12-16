# Ops: Guard, Heartbeat, Sweep, Akun, Pengirim, SLA, Reply-Watch

## Guard (tiap 1 jam, shift 1 jam)
Refill-first, floor 13 worker, checkpoint banking ±15 mnt, kandidat LAPOR-DULU, cek error + perbaiki shift sama, IMPROVEMENT terfile. Guard timeout = unit dilanjut/di-refill 5 menit pertama shift berikut.

## Heartbeat (tiap 1 jam, jendela 06:30–21:30 WIB)
Satu pesan angka-dulu: roster nyata X/13 + cilok, leg diputuskan, CONFIRMED/PAYOUT/PAID, slot singkat, Belajar (bahasa polos + tes penentu), Peta, pengingat kandidat + pending. Di luar jendela diam. Read-only: tidak dispatch/filing/email.
Notify rule: kandidat, vonis, kirim/parkir, payout, keputusan user = wajib kabar. Sweep/rolling rutin = diam.

## Sweep (tiap 15 mnt, read-only)
Sensus program self-hosted baru (Web2/Web3/form): sumber resmi SECURITY.md/security.txt/halaman bounty, kanal email/form/GitHub private, band, scope, gerbang bayar/KYC, bukti hidup + tanggal. Anti-dupe vs lane FINDINGS. Lapor hanya program baru meyakinkan belum ber-lane, pemicu parkir nyala, tenggat <72 jam. Selain itu diam. Sweep tidak membaca Gmail.

## Akun uji
- Dibuat sendiri dari akun yang tersedia (A/B/C), paling lancar, BUKAN email kampus untuk test account. Google bila ditawarkan kecuali native; password standar sama (di Secure Vault, tidak pernah ditulis/dicetak); kode verifikasi dicek sendiri dari mailbox.
- Kredensial hanya di lane accounts.json mode 600.
- "Blocked on account" tanpa bukti 2 rute registrasi = laporan cacat. Captcha/Turnstile: wall protocol 2 rute/±15 mnt, lalu blocker bernama + opener terbank untuk sitting browser parent. Tidak menawarkan browser takeover ke user (phone-only).

## Pengirim email
- Prioritas: email kampus > zmmlutfi > zimamltf, kecuali user memerintah eksplisit per kiriman (termasuk lutfiizimam/cilubejo bila user menunjuk).
- zimamlutfi07 dihindari (delay/block), cilubejo pernah mendarat spam — dipakai hanya atas kata user.
- Approval satu aksi satu kartu. Timeout kirim = outcome unknown: SENT-check dulu sebelum retry, jangan resend buta. Delay notification ≠ bounce: Gmail retry otomatis, jangan resend (dobel); angka hanya dikurang bila bounce final terbukti.
- Subject jelas deskriptif profesional, lampiran terpisah tanpa zip, English, tanpa klaim severity, tanda tangan nama legal.

## SLA & reply-watch
- Pantau balasan vendor (fokus zmmlutfi + kampus, plus thread pengirim lain yang aktif), hemat limit Gmail: cek terarah, bukan polling membabi buta. Kabari segera ada reply/payout.
- High/Critical lewat SLA vendor tanpa balasan = ingatkan user untuk reach-out, draft saja, jangan kirim sendiri.
- SLA dihitung dari email benar-benar sampai; email yang masih retry delay belum memulai jam SLA.
- Payout hanya dihitung saat uang diterima; janji vendor = pending. Watch on-chain read-only untuk payout crypto yang dijanjikan, eskalasi sekali pada tanggal yang disepakati (draft follow-up, kirim hanya atas kata user).
- Vendor bounce/delay/block/not-found ditandai dan tidak diaudit lagi; buka hanya kanal resmi pengganti terverifikasi + kata user.

## Standing arithmetic
CONFIRMED = send-readiness/terkirim internal, bukan validasi vendor. Laporan keluar standing bila closed Informative/duplicate/rejected/ineligible atau bounce final terbukti. PAID naik hanya uang masuk. Kualitas tidak pernah dilonggarkan demi angka.
