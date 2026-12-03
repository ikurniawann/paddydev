# EPIC-140: Izin Sakit Boleh Diajukan Sesudah Hari Sakit (`MODULE-HRIS`)

status: done
environment: production
retries: 0

## Goal
Karyawan yang sakit bisa mengajukan Izin Sakit sesudah sembuh, misalnya H+3 atau lebih, selama periode absensi tanggal itu belum ditutup.

- Permintaan user 03-12-2026: "pengajuan sakit bisa di ajuka H +3 atau lebih skg tidak bisa dajukan tolong perbaiki".
- Plan: [`docs/superpowers/plans/2026-12-03-sakit-boleh-diajukan-mundur.md`](../superpowers/plans/2026-12-03-sakit-boleh-diajukan-mundur.md).

## Penyebab (cek 03-12, erp-paddy development b33eb56)
- Katalog jenis cuti menandai Sakit `SameDayOnly` (Go `apps/backend/internal/modules/hris/domain/leave_types.go:37`, TS `apps/frontend/src/lib/hris/leave-types.ts:36`), aturan TnC 03-11 R2 (EPIC-084).
- `domain.LeaveTimingError` menolak pengajuan milik sendiri bila tanggal mulai ≠ hari ini WIB: "Sakit diajukan pada hari sakit (tanggal mulai = hari ini)". Pengajuan sehari sesudahnya pun ditolak.
- Form ESS (`cuti-request-dialog.tsx`) memasang `min` tanggal mulai = hari ini, jadi tanggal kemarin tidak bisa dipilih.
- HR yang mencatat untuk karyawan lain tidak terkena batas ini (`isSelf` di `leaves.go:321`).
- Kunci periode (EPIC-125, `ensureSubmissionOpen`) sudah menolak tanggal di periode yang sudah closing. Kunci ini tetap menjadi batas bawah pengajuan mundur.

## Keputusan desain (usulan, menunggu review user)
- Tanggal mulai Sakit boleh hari ini atau tanggal mana pun sebelumnya. Batasnya hanya kunci periode absensi (EPIC-125).
- Tanggal mulai di masa depan tetap ditolak: "Sakit tidak bisa diajukan untuk tanggal yang akan datang (mulai paling lambat hari ini)". Tanggal selesai boleh lewat hari ini (sakit yang masih berjalan).
- Flag katalog `SameDayOnly` diganti `NoFutureStart` (Go) / `noFutureStart` (TS).
- Lampiran Sakit ≥ 2 hari (K-3/ES-05) di luar cakupan.

## Tasks
- [x] T1 Server: Sakit boleh mundur, masa depan ditolak (domain + katalog + integrasi HTTP)
- [x] T2 Form ESS: hint, `min` kosong, `max` = hari ini untuk Sakit
- [x] T3 Gate, review akhir, PR

## Acceptance Criteria
- Hari ini 03-11-2026: karyawan mengajukan Sakit sendiri mulai 31-10-2026 (H+3) → 200.
- Sakit mulai 03-11-2026 → 200. Sakit mulai 04-11-2026 → 400 dengan pesan tanggal yang akan datang.
- Sakit mulai di periode yang sudah closing → 409 kunci periode (perilaku EPIC-125 tetap).
- Form ESS untuk Sakit: tanggal kemarin bisa dipilih, besok tidak bisa; hint "Diajukan pada hari sakit atau sesudahnya, selama periode absensi belum ditutup".
- Cuti Tahunan H-3 dan jenis lain tidak berubah.

## Automation Log
- 03-12-2026: penyebab dicek di kode development b33eb56; epic dan plan ditulis, menunggu review user.
- 03-12-2026: user menyetujui plan ("Approve, Native"). Branch `fix/epic140-sakit-mundur` (worktree paddydev `.worktrees/erp-epic140`): adae115 server (`NoFutureStart`), a1e6584 form ESS (`latestStartDate`, `max`). Gate: vet 0, go hris ok, tsc 0, vitest 7181 lulus. Review akhir (opus) approve, 0 Critical/Important; minor ditunda: tanggal depan terbawa saat ganti jenis ke Sakit (server tetap menolak 400). Acuan ES-12 diperbarui.
- 03-12-2026: atas perintah user ("lanjut push dan buka PR jika sudah di tes") PR https://github.com/wit-id-indonesia/erp-paddy/pull/73 ke `development`, belum di-merge.
- 03-12-2026 14.06–14.17 WIB: atas izin user ("Ya, merge & staging", lalu "Pakai safe-build") PR #73 di-squash ke `development` (cb26731; CI PR merah pada tes yang sama dengan development: `TestHppMovementReport`, `TestPayslipPDFRoute`, pnpm audit, bukan hris). Staging dideploy dari `git archive cb26731` (bukan checkout kerja) dengan `tools/deploy-paddydev.sh`; `docker build` dialihkan ke `~/bin/safe-build` lewat shim PATH (aturan host REDDIE; `/usr/local/bin/safe-build` gagal karena scope sistem butuh polkit, salinan `~/bin` memakai `systemd-run --user`). Image `local-20261203-140652`, tanpa migrasi baru, verify 12.458 objek 0 selisih. Smoke: `/api/ready`, `/api/health`, `/login` 200, publik 200, POST leaves tanpa login 401, 0 error log, hint baru ada di bundle web, pesan baru ada di binary API. Rollback: image `local-20261202-114427`.
- 03-12-2026: QA user di staging: "sudah oke QA ajukan sakit tgl 1 s/d 2 ketika submit di tgl 3 bisa masuk rilis production".
- 03-12-2026 14.39–14.47 WIB: **rilis production ke-18** atas izin user (kutipan di atas). Backup `~/backups/prod-db-before-rilis-epic140-20261203-1439.dump` (6,37 MB, 522 tabel data) + `~/paddydev-src.before-rilis-epic140-20261203-1439`, salinan lokal `/mnt/hdd1/backup/paddydev/`. PR #74 development→production cf7b271 (tree = development cb26731). rsync `git archive cf7b271` 11 berkas, dry-run ulang 0 berbeda. `bootstrap.sh` + `deploy-paddydev.sh`: image `local-20261203-144103`, tanpa migrasi, verify 12.458 objek 0 selisih, EXIT=0. Smoke read-only: `/api/ready`, `/api/health`, `/login` 200, POST leaves tanpa login 401, restarts 0, 0 error log, 530 sesi aktif, pesan baru ada di binary API. Rollback: deploy ulang dari `~/paddydev-src.before-rilis-epic140-20261203-1439` (image lama `local-20261202-122011`), tanpa membatalkan migrasi.
