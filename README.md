# Workflow Backup — Bug Bounty Fleet

Backup pribadi alur kerja, amunisi audit, dan gerbang valid. Tanpa kredensial/password/token.

## Formasi (2026-12-17)
- 13 worker + cilok = 14 total: 10 audit self-hosted + 3 sensus self-hosted (Web2, Web3, form-based).
- Self-hosted saja: email / form / GitHub private report. Platform hanya bila user menunjuk langsung.
- Rolling hanya saat audit menyeluruh selesai atau kehalang tak teratasi sesudah berbagai cara. Worker yang masih progres tidak dipotong.
- Klaim lane atomik per nama lane (`.claim-slot`), satu lane satu worker.
- Akun uji dibuat sendiri dari akun yang tersedia, kode verifikasi dicek sendiri.
- Lapor dulu: temuan lolos gate dan temuan butuh validasi dilaporkan ke user untuk dicek bersama; kit/kirim hanya atas kata user.
- Kandidat gate-lolos diingatkan sampai terkirim atau user parkir.

## Standar audit tiap program
DEEPSCAN TAJAM + LENSA FULL 1–24 cross-check + TEKNIK FULL + skill stack + BOMBARDIR executed fence + VALID + executed depth.
- Read-level (R) clean = provisional, bukan final. Fence vendor ditembak di rig sendiri sampai verdict (E) atau blocker bernama.
- Audit menyeluruh semua battery, leg akun self-serve ditembak beneran, remainder bukan alasan kabur.
- Anti-skip: hanya 3 pengecualian bernama — cloud/bot-wall persisten sesudah wall protocol (2 rute/±15 mnt), akun uji benar-benar tak terobtainable (bukti 2 rute registrasi), uang/KYC.
- Vendor bounce/delay/block/not-found tidak diaudit lagi.

## Lensa 1–24 (cross-checking stack)
Lensa dijalankan saling memeriksa, bukan checklist: keberatan satu lensa jadi checkpoint dengan tes penentu.
Inti: pikir seperti manusia logis-empatik (asumsi desainer vs perilaku nyata + jalan pintas nekat), Faktor U (Uang·Usaha·Usia·Untung), business-logic-first (money logic sub-famili di dalamnya), TIME, AI-gap, Lensa Kunci Ibu (terlihat tapi tak terlihat), nilai peluang pakai angka, rantai celah kecil diuji kombinasi, tiap temuan wajib fix konkret, blackhat mainnet di-flag dengan angka kerusakan — informasikan, jangan eksekusi.
Detail: `docs/bounty-doctrine.md`.

## Teknik full (three-state accounting)
Tiap kelas: fired executed / tidak relevan dengan alasan permukaan / kehalang blocker sah bernama.
Kelas: XSS, injection (SQL/command/template), auth + OAuth/2FA flow bypass, CORS, data leakage, IDOR/BAC, SSRF, upload/file, race, missing re-authentication, dan 7 logic families: authorization · sharing/permission-propagation · money · recovery/identity-binding · state-machine · quota/tier-boundary · time.
Detail amunisi: `skills/security-audit-methodology/SKILL.md` (TEKNIK FULL) + `skills/bug_bounty_audit/SKILL.md`.

## Skill stack wajib
security-audit-methodology, bug_bounty_audit, differential-review, false-positive-check, live-path-verification, forefy-audit-framework, fork-poc-discipline, manual-repro-evidence, client-code-auditor, invariant-fuzz-campaign, property-based-testing, graphify-codebase-mapping, web3-hunt-checklists, pashov-audit-agents, fleet_guard_checkpointing, test_account_provisioning.
Completion report wajib baris SKILLS (skill mana dipakai, di mana menggigit; "read, no bite" sah) + IMPROVEMENT + kutipan FINDINGS section + verbatim deciding line.

## Gerbang VALID-VALID-VALID
No slop, no halu, no false positive. In scope saja.
1. Cek dupe total: issue tracker, PR, audit terbit, CVE, changelog, tracker publik; residu privat tak terlihat dinamai jujur.
2. Mekanisme dieksekusi + negative control.
3. Luka nyata pada korban nyata, lewat guard terakhir / consumer terbukti.
4. PoC reproducible siapa pun dari kit.
5. Refutasi 3× (3 sudut independen, satu kill = mati) + reproduksi 3× sebelum CONFIRMED.
6. Lantai filing minimum Low luka nyata tak terbantahkan; Low luka kecil = deadend; lantai realistis Informative = deadend langsung.
7. Cacat desain / self-pwnage bukan bug — bilang "bukan bug".
8. Verify before stated: klaim faktual diverifikasi ke sumbernya; tak terverifikasi dilabeli gap-nya atau dibuang.
Detail: `docs/bounty-kit-and-gate.md`.

## Kit & pengiriman
- Bahasa vendor: English. Tanpa klaim severity/band di laporan; mekanisme + impact + repro + fix saja.
- Subject jelas deskriptif profesional, tidak alay, tidak polos, tanpa [urgent]/kapital berlebihan (anti spam-mark).
- Lampiran file terpisah satu-satu, TANPA zip (2026-12-16), tiap file tujuannya jelas di badan/manifest.
- Isi kit: PoC bahasa rumah bug, runlog bertanggal, proof request/response Burp-style verbatim dari run nyata, screenshot luka bertanggal bila bisa (jujur bila gagal), evidence + manifest, fork PoC pin block number bila perlu, script email ekstensi .txt rename-back.
- Ditandatangani nama legal researcher (KYC match).
- Cek kanal primer terverifikasi sebelum leg penentu/kit. SENT-check tepat 1, jangan resend buta.
- Pengirim dirotasi sesuai arahan user per kiriman.

## Sensus
Hanya program open bounty yang benar-benar membayar; nominal tak disebut tetap masuk; parkir hanya eksplisit no-open-bounty. Tolak no-pay/kredit saja, placeholder, eligibility tertutup, platform-only, vendor bounce.

## Dokumen ops
- `docs/remainder-workflow.md` — remainder bernama, blocker sah, banking.
- `docs/konsistensi.md` — anti-drift, formasi/refill, klaim lane, rolling, cek error.
- `docs/improvisasi.md` — brief goal-bukan-resep, stall trigger, IMPROVEMENT wajib.
- `docs/ops-guard-heartbeat-sweep.md` — guard/heartbeat/sweep, akun uji, pengirim, SLA, reply-watch, standing arithmetic.
- `annex-lens24/` — annex 196 item Point 24 (71 Web2 · 49 Web3 · 76 methodology): `references/web2.md`, `references/web3.md`, `references/methodology.md` + SKILL/README/complete package. Masuk workflow aktif: brief guard poin 14/16 mewajibkan path annex verbatim tiap brief audit, completion menyebut annex item yang bit atau "annex dibaca, no bite" beralasan; skill security-audit-methodology baris 41 + Point 24 merujuk annex sebagai konten per-kelas battery (tidak menggantikan three-state closing).
