# Remainder Workflow

Remainder = leg/surface yang belum tuntas dengan blocker bernama. Remainder bukan kabur dan bukan clean.

## Aturan dasar
- Tiap remainder dinamai (ID + lane + leg penentu), blocker class ditulis, bukti percobaan dicatat.
- Blocker sah hanya: cloud/bot-wall persisten sesudah wall protocol (2 rute/±15 mnt), akun uji benar-benar tak terobtainable (bukti 2 rute registrasi), uang/KYC/deposit, device/emulator tak tersedia, seat/egress mati.
- "Susah/lambat/antre" bukan blocker. Kehalang dinyatakan hanya sesudah mencoba berbagai cara: ganti rute, ganti vantage (VM/box/crawler), improvisasi ke bukti yang sama lebih murah.
- Stall trigger: satu pendekatan ±15 mnt tanpa progres = ganti rute atau lapor, jangan grinding.
- Seat-blocked remainder dicoba dari vantage lain sebelum diparkir; terblokir di kedua vantage = parkir wall-named.
- Remainder yang matang (trigger nyala: egress pulih, akun tersedia, versi baru, deployment terbukti) naik ke depan antrean — depth sebelum program baru.
- Leg penentu remainder didahulukan dari Pass-1 program baru. Brief tanpa leg eksekusi fence = cacat.
- Needs-validation tidak boleh menumpuk: tiap kandidat punya leg penentu + owner; gate-lolos, deadend, atau blocker bernama — tidak ada status menggantung tanpa nama.
- Remainder terputuskan (deadend/SENT/parkir user) tidak dihidupkan lagi tanpa trigger bernama + kata user.

## Banking
- Hasil dibank per section di FINDINGS.md lane sebelum slot dilepas; checkpoint guard tiap ±15 mnt supaya timeout tidak menghapus pekerjaan.
- Completion wajib: FINDINGS section + verbatim deciding line + SKILLS + IMPROVEMENT.
- Klaim tanpa artefak yang selamat = unverified, dilabeli gap-nya.
- Lane file menang atas ringkasan/handoff/log. Baca tail lane + mtime work-dir sebelum spawn; scaffold §0 + rig aktif = lane terpakai.
