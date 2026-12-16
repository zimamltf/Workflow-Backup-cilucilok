# Konsistensi Fleet

Drift adalah musuh: aturan yang berubah di chat harus tertanam fleet-wide di turn yang sama.

## Sumber kebenaran
- Body guard = sumber kebenaran tunggal operasional; konflik lama vs body = body menang.
- Koreksi user diterapkan ke semua tempat sekaligus: guard, heartbeat, sweep, memory topics, brief worker berjalan (steer turn itu juga) — user tidak boleh mengulang aturan yang sudah ditanam.
- Stempel angka (CONFIRMED/PAYOUT/PAID), formasi, daftar SENT-jangan-resend, kandidat gate-lolos, parkir, vendor bounce: diperbarui di semua body sesudah tiap kiriman/vonis, diverifikasi readback.
- Angka basi dilarang: penyebut target lama, formasi lama, aturan kit lama (satu-zip) tidak boleh muncul lagi sesudah superseded.

## Formasi & refill
- 13 worker + cilok = 14: 10 audit self-hosted + 3 sensus (Web2/Web3/form). Sensus maks 3, audit prioritas.
- Refill-first 5 menit pertama shift guard: roster segar + dispatch paralel semua slot bolong sebelum kerja lain.
- Slot selesai = refill menit yang sama. Conveyor tidak pernah idle selama unit dispatchable/remainder/ADMIT ada.
- Klaim formasi hanya dari roster segar + timestamp; stale >20 mnt = zombie, tutup/steer + refill shift sama. Bolong disebut bolong + slot + sebab bernama.
- Kandidat gate-lolos LAPOR-DULU shift itu juga, tidak ditahan di checkpoint guard.

## Klaim lane
- Klaim atomik dikunci ke NAMA LANE: `mkdir ~/workspace/bugbounty/<lane>/.claim-slot` sebelum kerja apa pun. Work-dir bernama sendiri bukan klaim.
- Gagal klaim = langsung ganti lane, dilarang banking di lane itu. Satu lane satu worker.
- Klaim dilepas sesudah banking; klaim yatim dari worker timeout dibersihkan guard dengan bukti umur.

## Rolling
- Rolling hanya audit menyeluruh selesai atau kehalang tak teratasi sesudah berbagai cara. Worker yang progres tidak dipotong, tidak ada batas unit/menit.
- Audit menyeluruh semua battery; leg akun self-serve ditembak; remainder bukan alasan rolling sebelum leg akun dicoba.
- Depth sebelum breadth: remainder matang/leg penentu dulu, Pass-1 baru hanya bila tidak ada depth work.

## Cek error tiap shift (sesudah refill)
Roster bolong/stale/zombie, timeout belum dilanjut, sensus karangan/mendominasi, kandidat tertahan, angka basi, deadend/parkir hidup lagi, brief kurang amunisi, remainder menggantung, worker platform. Error diperbaiki shift yang sama.
