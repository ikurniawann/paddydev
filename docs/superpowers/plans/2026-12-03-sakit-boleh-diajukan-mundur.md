# Izin Sakit Boleh Diajukan Mundur Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Karyawan bisa mengajukan Izin Sakit sendiri untuk hari ini atau tanggal sebelumnya (H+3 atau lebih), selama periode absensi tanggal itu belum closing.

**Architecture:** Aturan Sakit sekarang `SameDayOnly` (tanggal mulai = hari ini). Ganti dengan flag katalog `NoFutureStart`: tanggal mulai ≤ hari ini WIB. Batas bawah tetap kunci periode EPIC-125 (`ensureSubmissionOpen`), tanpa kode baru. Server (Go) memutuskan; form ESS hanya mencerminkan aturan lewat hint dan atribut `max` tanggal.

**Tech Stack:** Go (apps/backend, tes domain + integrasi Postgres), Next.js (apps/frontend, Vitest + Testing Library).

**Spec:** epic `docs/epics/EPIC-140-sakit-boleh-diajukan-mundur.md` (paddydev, branch `docs/rencana-rilis-prod-erp-paddy`).

## Global Constraints

- Repo erp-paddy. Worktree baru `/mnt/hdd1/project/apps/paddydev/.worktrees/erp-epic140`, branch `fix/epic140-sakit-mundur` dari `origin/development` (b33eb56). Jangan bekerja di `~/WORK/erp-paddy`, jangan switch branch atau stash di checkout lain.
- Pesan tolak tanggal depan, persis: `Sakit tidak bisa diajukan untuk tanggal yang akan datang (mulai paling lambat hari ini)`.
- Hint form, persis: `Diajukan pada hari sakit atau sesudahnya, selama periode absensi belum ditutup`.
- Hanya pengajuan milik sendiri yang dibatasi (`isSelf`, `leaves.go:321`). HR yang mencatat untuk karyawan lain tetap bebas.
- Jenis cuti lain (Cuti Tahunan H-3, Haji/Umrah H-30, dll.) tidak berubah.
- Tanpa migrasi database.
- Commit Conventional Commits, deskripsi bahasa Indonesia, tanpa titik di akhir, trailer `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- PR ke `development`. Merge, staging, dan production hanya dengan izin user; production lewat gladi di salinan prod dulu.
- Go: `export PATH=$HOME/.local/go/bin:$PATH`. Tes integrasi: `TEST_DATABASE_URL=postgres://postgres@127.0.0.1:55499/<db>?sslmode=disable` (container `paddydev-sdd-testdb`), `-timeout 25m`.

## Review Focus

1. Tanggal mulai di periode sebelumnya yang belum closing (mis. 19-11 saat hari ini 22-11, cutoff 20): diterima. Sesudah HR closing periode itu: 409 kunci periode. Tes ada di Task 1 Step 1 (integrasi).
2. Pengajuan pukul 23.30 WIB (16.30Z) dengan tanggal mulai = tanggal WIB hari itu: diterima; tanggal mulai besoknya ditolak. `TodayWIB` sudah dipakai; tes domain memakai string tanggal, jadi cukup cek `leaves.go` tetap memanggil `domain.TodayWIB(s.now())`.
3. Sakit mulai kemarin, selesai besok (masih sakit): diterima, karena hanya tanggal mulai yang dibatasi. Tes di Task 1 Step 1 (integrasi).
4. Form ESS: ganti jenis dari Sakit ke Cuti Tahunan harus mengembalikan `min` H-3 dan menghapus `max`. Tes di Task 2 Step 1 (dialog).
5. Pengajuan mundur untuk hari yang tercatat hadir (clock in/out) tetap lolos server; atasan yang memutuskan lewat approval. Di luar cakupan, catat di PR.

---

### Task 1: Server — Sakit boleh mundur, tanggal depan ditolak

**Files:**
- Modify: `apps/backend/internal/modules/hris/domain/leave_types.go:29,37` (field `SameDayOnly` → `NoFutureStart`, entri `sick`)
- Modify: `apps/backend/internal/modules/hris/domain/leave_rules.go:11-19` (`LeaveTimingError`)
- Test: `apps/backend/internal/modules/hris/domain/leave_rules_test.go` (`TestLeaveTimingError`, `TestLeaveSLACatalog`)
- Test: `apps/backend/internal/modules/hris/domain/leave_types_test.go:108`
- Test: `apps/backend/internal/modules/hris/leave_tnc_integration_test.go:25-31`
- Test: tes integrasi `TestSubmissionOpenUntilClosing` (EPIC-125)

**Interfaces:**
- Consumes: —
- Produces: `LeaveType.NoFutureStart bool` (komentar: `tanggal mulai paling lambat hari ini (boleh mundur)`); `LeaveTimingError(lt LeaveType, start, today string) string` bertanda tangan sama.

- [ ] **Step 1: Ubah tes dulu**

`TestLeaveTimingError` (today `2026-11-03`), ganti tiga baris sick:
```go
future := "Sakit tidak bisa diajukan untuk tanggal yang akan datang (mulai paling lambat hari ini)"
{"sick", "2026-11-03", ""},
{"sick", "2026-11-02", ""},
{"sick", "2026-10-31", ""},       // H+3
{"sick", "2026-11-04", future},
```
`TestLeaveSLACatalog` (today `2026-11-06`): `{"sick", "2026-11-06", false}, {"sick", "2026-11-07", true}, {"sick", "2026-11-05", false}, {"sick", "2026-11-03", false}`.
`leave_types_test.go:108`: `if !get("sick").NoFutureStart { t.Error("sick harus NoFutureStart") }`.
`TestLeaveTnCSubmission` (now `2026-11-03 10:00`), ganti kasus sakit:
```go
expect(t, h.do(&self, "POST", "/api/hris/leaves", tncLeave("sick", "2026-11-04", "2026-11-04")), 400,
	"Sakit tidak bisa diajukan untuk tanggal yang akan datang (mulai paling lambat hari ini)")
expect(t, h.do(&self, "POST", "/api/hris/leaves", tncLeave("sick", "2026-10-31", "2026-10-31")), 200, "") // H+3
expect(t, h.do(&self, "POST", "/api/hris/leaves", tncLeave("sick", "2026-11-03", "2026-11-05")), 200, "")  // masih sakit
```
`TestSubmissionOpenUntilClosing`: tambah satu pengajuan `sick` milik sendiri dengan tanggal mulai di periode yang tes itu tutup, harapkan status dan pesan 409 yang sama dengan kasus yang sudah ada di tes itu.

- [ ] **Step 2: Jalankan, pastikan gagal**

Run: `cd apps/backend && go test ./internal/modules/hris/domain/ -run 'TestLeaveTimingError|TestLeaveSLACatalog|TestLeaveType' -count=1`
Expected: FAIL (field `NoFutureStart` belum ada → compile error, atau pesan "Sakit diajukan pada hari sakit").

- [ ] **Step 3: Implementasi**

`leave_types.go`: ganti field dan entri `sick` jadi `NoFutureStart: true`. `leave_rules.go`: cabang `SameDayOnly` diganti `if lt.NoFutureStart { if start > today { return <pesan tanggal depan> }; return "" }`; komentar fungsi disesuaikan ("NoFutureStart needs start ≤ today"). `grep -rn SameDayOnly apps/backend` harus kosong.

- [ ] **Step 4: Jalankan, pastikan lulus**

Run domain: perintah Step 2 → PASS.
Run integrasi: `go test ./internal/modules/hris/ -run 'TestLeaveTnCSubmission|TestSubmissionOpenUntilClosing' -count=1 -timeout 25m` dengan `TEST_DATABASE_URL` → PASS.

- [ ] **Step 5: Commit**

```bash
git add apps/backend/internal/modules/hris
git commit -m "fix(hris): izin sakit boleh diajukan sesudah hari sakit selama periode belum closing (EPIC-140)"
```

### Task 2: Form ESS — Sakit boleh pilih tanggal lalu, tidak boleh besok

**Files:**
- Modify: `apps/frontend/src/lib/hris/leave-types.ts:28,36` (`sameDayOnly` → `noFutureStart`)
- Modify: `apps/frontend/src/lib/hris/leave-form.ts:82-106` (`leaveRuleHint`, `earliestStartDate`, fungsi baru `latestStartDate`)
- Modify: `apps/frontend/src/features/hris/ess/components/cuti-request-dialog.tsx:61,149` (`max` tanggal mulai)
- Test: `apps/frontend/src/lib/hris/leave-form.test.ts:86,110`
- Test: `apps/frontend/src/features/hris/ess/components/cuti-request-dialog.test.tsx`

**Interfaces:**
- Consumes: aturan server dari Task 1 (pesan dan batas sama).
- Produces: `latestStartDate(info: LeaveTypeInfo, today: string): string | null` → `today` bila `info.noFutureStart`, selain itu `null`. `earliestStartDate` untuk Sakit → `null`.

- [ ] **Step 1: Ubah tes dulu**

`leave-form.test.ts`:
```ts
expect(leaveRuleHint(info("sick"))).toBe("Diajukan pada hari sakit atau sesudahnya, selama periode absensi belum ditutup");
expect(earliestStartDate(info("sick"), "2026-11-03")).toBeNull();
expect(latestStartDate(info("sick"), "2026-11-03")).toBe("2026-11-03");
expect(latestStartDate(info("annual"), "2026-11-03")).toBeNull();
```
Baris `leaveRuleHint(info("sick"), { forOthers: true })` tetap `toBeNull()`.
`cuti-request-dialog.test.tsx`: dengan jenis `sick` dipilih dan `todayWib` = `2026-11-03`, input tanggal Mulai tidak punya atribut `min` dan `max="2026-11-03"`; lalu ganti jenis ke `annual`, input punya `min="2026-11-06"` dan tanpa `max`. Ikuti cara tes EPIC-139 di berkas itu untuk memalsukan tanggal dan memilih jenis.

- [ ] **Step 2: Jalankan, pastikan gagal**

Run: `cd apps/frontend && pnpm vitest run src/lib/hris/leave-form.test.ts src/features/hris/ess/components/cuti-request-dialog.test.tsx`
Expected: FAIL (`latestStartDate` belum ada, hint lama).

- [ ] **Step 3: Implementasi**

Ganti flag di katalog TS. `leaveRuleHint`: `if (info.noFutureStart) parts.push("Diajukan pada hari sakit atau sesudahnya, selama periode absensi belum ditutup")`. `earliestStartDate`: hapus cabang `sameDayOnly`. Tambah `latestStartDate`. Dialog: `const maxStart = typeInfo ? (latestStartDate(typeInfo, todayWib()) ?? undefined) : undefined;` dan `max={maxStart}` di input Mulai. `grep -rn sameDayOnly apps/frontend/src` harus kosong.

- [ ] **Step 4: Jalankan, pastikan lulus**

Run: perintah Step 2 → PASS. Lalu `pnpm tsc --noEmit` → 0 error, `pnpm eslint src/lib/hris src/features/hris/ess` → 0.

- [ ] **Step 5: Commit**

```bash
git add apps/frontend/src/lib/hris apps/frontend/src/features/hris/ess
git commit -m "fix(hris): form ESS izin sakit bisa pilih tanggal sebelum hari ini (EPIC-140)"
```

### Task 3: Gate dan PR

- [ ] **Step 1:** `go vet ./...`, `go test ./internal/modules/hris/... -count=1 -timeout 25m` (dengan `TEST_DATABASE_URL`), `pnpm tsc --noEmit`, `pnpm vitest run` → semua lulus. Simpan log di scratchpad, baca ekornya.
- [ ] **Step 2:** Review akhir seluruh branch (reviewer baru, model paling mampu).
- [ ] **Step 3:** Push branch, buka PR ke `development` dengan ringkasan penyebab, aturan baru, dan catatan Review Focus 5. Isi Automation Log EPIC-140. Jangan merge.
