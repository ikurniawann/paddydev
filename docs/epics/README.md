# Epics — Status Registry

Registry kanonik status epic (lihat `~/.agentic-workflows/claude-codex-docs-workflow.md`
untuk vocabulary status: backlog · on-progress · coding · review · testing ·
deploying-dev · ready-for-qa · blocked · done).

> **Sejak 12-11-2026, kode dikerjakan di [wit-id-indonesia/erp-paddy](https://github.com/wit-id-indonesia/erp-paddy)**
> (PR ke branch `development`; merge ke `development` otomatis dideploy ke staging).
> Repo erp-paddy sengaja tidak menyimpan `docs/` dan seeder di git, jadi dokumen (epic, rencana, acuan HRIS)
> **tetap ditulis dan di-merge di repo ini**. Setelah merge, jalankan `bash tools/sync-docs-erp-paddy.sh`
> untuk menyalinnya ke `~/WORK/erp-paddy/docs` (salinan lokal untuk dibaca, diabaikan git).
> Epic baru tetap dicatat di `docs/epics/` di sini.
> Jangan menulis dokumen atau seeder langsung di `~/WORK/erp-paddy/docs` dan `~/WORK/erp-paddy/apps/backend/database/seeders`:
> isinya ditimpa setiap kali sinkron.

| Epic | Judul | Status | Update terakhir |
|------|-------|--------|-----------------|
| [EPIC-001](./EPIC-001-recruitment-pipeline-revamp.md) | Recruitment Pipeline Revamp | ready-for-qa | 2026-07-25 |
| [EPIC-002](./EPIC-002-psikotes-online.md) | Psikotes Online | ready-for-qa | 2026-07-15 |
| [EPIC-003](./EPIC-003-interview-ai.md) | Interview AI | ready-for-qa | 2026-07-15 |
| [EPIC-004](./EPIC-004-offer.md) | Offer (Penawaran + Portal Respons) | ready-for-qa | 2026-07-15 |
| [EPIC-005](./EPIC-005-live-monitoring.md) | Live Monitoring Rekrutmen | ready-for-qa | 2026-07-15 |
| [EPIC-006](./EPIC-006-kontrak-karyawan.md) | Kontrak Karyawan (PKWT/PKWTT) | ready-for-qa | 2026-07-17 |
| [EPIC-007](./EPIC-007-workforce-ess.md) | Kehadiran & Cuti — Perombakan + ESS | ready-for-qa | 2026-07-17 |
| [EPIC-008](./EPIC-008-payroll-revamp.md) | Payroll & Gaji — Integrasi Flow HRIS Terbaru | ready-for-qa | 2026-07-17 |
| [EPIC-009](./EPIC-009-logbook-revamp.md) | Logbook Revamp | ready-for-qa | 2026-07-18 |
| [EPIC-010](./EPIC-010-kpi-scorecard.md) | KPI Scorecard | ready-for-qa | 2026-07-19 |
| [EPIC-011](./EPIC-011-crm-revamp.md) | CRM Revamp — Member Global, XP Lifetime, ARK Coin & Portal Member | ready-for-qa | 2026-07-19 |
| [EPIC-012](./EPIC-012-wa-customer-service.md) | WhatsApp Customer Service — Riwayat Pesan, Inbox & Komplain | ready-for-qa | 2026-07-20 |
| [EPIC-013](./EPIC-013-omnichannel-ig-google-review.md) | Omnichannel — Google Review & Instagram DM | ready-for-qa | 2026-07-25 |
| [EPIC-014](./EPIC-014-crm-collectibles.md) | CRM Collectibles — Artwork, Wallpaper & Badge | ready-for-qa | 2026-07-25 |
| [EPIC-015](./EPIC-015-pensiun-modul-jadwal-lama.md) | Pensiun Modul Jadwal Lama (Schedules & Sections berbasis `staff`) | ready-for-qa | 2026-07-21 |
| [EPIC-016](./EPIC-016-suara-ai-tts.md) | Suara AI — Provider TTS Bisa Dipilih + Preview | ready-for-qa | 2026-07-20 |
| [EPIC-017](./EPIC-017-do-assistant-powerful.md) | Do — Asisten yang Benar-Benar Berguna | ready-for-qa | 2026-07-25 |
| [EPIC-018](./EPIC-018-lampiran-ocr.md) | Lampiran & OCR — Do Bisa Membaca Dokumen | ready-for-qa | 2026-07-25 |
| [EPIC-019](./EPIC-019-desktop-owner-monitoring.md) | Desktop Arkiv OS — Pusat Monitoring Owner | ready-for-qa | 2026-07-25 |
| [EPIC-020](./EPIC-020-notifikasi-wa-owner.md) | Notifikasi WhatsApp untuk Owner | ready-for-qa | 2026-07-23 |
| [EPIC-021](./EPIC-021-dashboard-eksekutif.md) | /dashboard — Ringkasan Eksekutif Lintas Modul | ready-for-qa | 2026-07-26 |
| [EPIC-022](./EPIC-022-sales-crm-funnel.md) | Sales Funneling — Leads B2B (Corporate, Sekolah & Acara Privat) | ready-for-qa | 2026-07-22 |
| [EPIC-023](./EPIC-023-ticketing-theme-park.md) | Ticketing Theme Park — NFC Postpaid, Harga Musiman & Channel Manager | ready-for-qa | 2026-07-23 |
| [EPIC-024](./EPIC-024-pos-customer-display.md) | POS Customer Display — Layar Customer + QRIS Dinamis | ready-for-qa | 2026-07-23 |
| [EPIC-025](./EPIC-025-finance-ar-invoice.md) | Finance — Invoice & Pembayaran (AR) | ready-for-qa | 2026-07-23 |
| [EPIC-026](./EPIC-026-purchasing-barang-operasional.md) | Purchasing Barang Operasional (Non-F&B, Non-Jual) | ready-for-qa | 2026-07-24 |
| [EPIC-027](./EPIC-027-items-pos-master-stock.md) | Items & POS — Master Bersih, Stok Akurat, Satu Sumber Kebenaran Katalog | backlog | 2026-07-23 |
| [EPIC-028](./EPIC-028-ticketing-season-pass.md) | Ticketing — Season Pass & Membership (Pass Masuk Berlaku) | ready-for-qa | 2026-07-24 |
| [EPIC-029](./EPIC-029-analitik-percakapan.md) | Analitik & Ringkasan Percakapan (AI + Export XLSX) | ready-for-qa | 2026-07-25 |
| [EPIC-030](./EPIC-030-arkiv-os-native-desktop-app.md) | Arkiv OS Native Desktop App (Ide) | backlog | 2026-07-25 |
| [EPIC-031](./EPIC-031-ticketing-kapasitas-timed-entry.md) | Ticketing — Kuota Harian, Kapasitas & Timed-Entry | ready-for-qa | 2026-07-25 |
| [EPIC-032](./EPIC-032-promo-engine.md) | Engine Promosi — Promo Code, Voucher, Diskon & Gifting | ready-for-qa | 2026-07-26 |
| [EPIC-033](./EPIC-033-crm-lifecycle-campaign.md) | CRM Lifecycle Campaign — Win-back & Kampanye WA Member | on-progress | 2026-07-26 |
| [EPIC-034](./EPIC-034-gift-card-stored-value.md) | Gift Card / Stored Value — Saldo Prepaid Lintas Kanal | ready-for-qa | 2026-07-27 |
| [EPIC-035](./EPIC-035-habitat-instance-kedua.md) | Habitat — Duplikasi Instance Kedua (Fork Repo, DB Baru, Deploy GitLab CI) | ready-for-qa | 2026-07-28 |
| [EPIC-036](./EPIC-036-kalender-hari-libur-nasional.md) | Kalender Hari Libur Nasional — Master Libur, Cuti Bersama & Dampaknya ke Cuti/Lembur | ready-for-qa | 2026-07-29 |
| [EPIC-037](./EPIC-037-desktop-owner-insight.md) | Desktop Arkiv OS — Widget Report & Insight Owner | on-progress | 2026-07-29 |
| [EPIC-039](./EPIC-039-merchandise-ecommerce-omnichannel.md) | Merchandise & E-commerce — Storefront, Kurir, Xendit & Omnichannel Shopee | ready-for-qa | 2026-08-02 |
| [EPIC-040](./EPIC-040-konfigurasi-struk-pos.md) | Konfigurasi Struk POS — Header & Footer Bisa Dikonfigurasi | ready-for-qa | — |
| [EPIC-041](./EPIC-041-pos-struk-nfc-pin-order-detail.md) | POS — Struk ARK/XP, PIN Kartu NFC, & Pembenahan Order List/Detail | backlog | 2026-08-20 |
| [EPIC-042](./EPIC-042-open-api-tokens.md) | Open API Tokens (Akses Agent Eksternal) | ready-for-qa | 2026-08-23 |
| [EPIC-043](./EPIC-043-complimentary-kol-owner.md) | Complimentary Orders (KOL & Owner) | ready-for-qa | 2026-08-24 |
| [EPIC-044](./EPIC-044-mobile-app-member.md) | Mobile App Member — Expo/React Native (QR Member & Push Notif) | on-progress | 2026-08-25 |
| [EPIC-045](./EPIC-045-resort-akomodasi.md) | Resort & Akomodasi (`MODULE-RESORT`) | deploying-dev | 2026-09-06 |
| [EPIC-046](./EPIC-046-tenant-dusun-bambu.md) | Tenant Dusun Bambu (`MODULE-DUSUN-BAMBU`) | ready-for-qa | 2026-09-06 |
| [EPIC-047](./EPIC-047-apparel-varian-produksi.md) | Apparel & Alas Kaki — Varian dari Master sampai Produksi (`MODULE-APPAREL`) | on-progress | 2026-09-09 |
| [EPIC-048](./EPIC-048-self-order-meja-qr.md) | Self-Order Meja via QR — Aktivasi Penuh & UI Daftar Menu | ready-for-qa | 2026-09-12 |
| [EPIC-049](./EPIC-049-integrasi-gobiz-gofood.md) | Integrasi GoBiz / GoFood — Order Masuk POS & KDS | ready-for-qa | 2026-09-12 |
| [EPIC-050](./EPIC-050-crm-advance-zoho-salesforce.md) | CRM Advance — Menuju Setara Zoho / Salesforce (Account, Tasks, Scoring, Workflow, Forecast, Report Builder; Email ditunda) | on-progress | 2026-09-13 |
| [EPIC-051](./EPIC-051-tagihan-member.md) | Tagihan Member — Cicilan Order Member (POS → Operasional → Tagihan) | ready-for-qa | 2026-10-01 |
| [EPIC-052](./EPIC-052-mizu-spa-booking-terapis.md) | Mizu Spa — Booking, Terapis, dan Komisi (Fase 1) (`MODULE-SPA`) | ready-for-qa | 2026-10-08 |
| [EPIC-053](./EPIC-053-wa-booking-bot.md) | Chatbot Booking WhatsApp — booking & bayar lewat chat, serah ke admin (`MODULE-WABOT`) | on-progress | 2026-10-12 |
| [EPIC-054](./EPIC-054-payroll-multi-entitas.md) | Payroll Multi-Entitas — Filter Entitas & Slip per Entitas (`MODULE-PAYROLL`) | ready-for-qa | 2026-10-15 |
| [EPIC-055](./EPIC-055-payroll-paritas-odoo.md) | Payroll Paritas Rule Odoo — G1–G9 (`MODULE-PAYROLL`) | ready-for-qa | 2026-10-17 |
| [EPIC-056](./EPIC-056-hris-golive-karyawan-jadwal.md) | HRIS Go-Live — Data Karyawan & Jadwal Shift (`MODULE-HRIS`) | ready-for-qa | 2026-10-19 |
| [EPIC-057](./EPIC-057-hris-akses-per-akun.md) | Hak Akses HRIS per Akun Email — Manager / Non-Payroll / Non-Rekrutmen & KPI (`MODULE-HRIS`) | ready-for-qa | 2026-10-20 |
| [EPIC-058](./EPIC-058-hris-revisi-jenis-cuti.md) | Revisi Jenis Cuti — Hapus Haid/Darurat/Tanpa Gaji, Tambah Izin Leader & Izin Pribadi Berkuota (`MODULE-HRIS`) | ready-for-qa | 2026-10-21 |
| [EPIC-059](./EPIC-059-payroll-acuan-mom.md) | Payroll Sesuai Acuan Payslip & MOM 19-10-2026 (`MODULE-PAYROLL`) | ready-for-qa | 2026-10-21 |
| [EPIC-060](./EPIC-060-kasbon-acuan-mom.md) | Kasbon Sesuai Acuan MOM 19-10-2026 (`MODULE-PAYROLL`) | ready-for-qa | 2026-10-21 |
| [EPIC-061](./EPIC-061-hris-role-hak-akses.md) | Role & Hak Akses HRIS — Hak Hapus, Akses per Akun, AdminHRIS (`MODULE-HRIS`) | ready-for-qa | 2026-10-21 |
| [EPIC-062](./EPIC-062-absensi-geofence.md) | Paket Absensi — Geofence Cabang & Perjalanan Dinas (`MODULE-HRIS`) | ready-for-qa | 2026-10-21 |
| [EPIC-063](./EPIC-063-approval-atasan.md) | Paket Approval Atasan — Persetujuan Tim, Lembur Sebelum Dilaksanakan, Weekday/Weekend, Koreksi Lembur AdminHRIS (`MODULE-HRIS`) | ready-for-qa | 2026-10-21 |
| [EPIC-064](./EPIC-064-hris-aktifkan-kembali.md) | Aktifkan Kembali Karyawan & Pesan Duplikat Jelas (`MODULE-HRIS`) | ready-for-qa | 2026-10-21 |
| [EPIC-065](./EPIC-065-absensi-lanjutan.md) | Paket Absensi Lanjutan — Pengajuan Absen Manual/Koreksi, Absen Terlewat, Kurang Jam HQ (`MODULE-HRIS`) | ready-for-qa | 2026-10-21 |
| [EPIC-066](./EPIC-066-input-lembur-setelah-selesai.md) | Input Lembur Setelah Selesai — Istirahat, Dokumentasi Wajib, Koreksi Atasan Langsung (`MODULE-HRIS`) | ready-for-qa | 2026-10-22 |
| [EPIC-067](./EPIC-067-absensi-tindak-lanjut.md) | HRIS Absensi — Tindak Lanjut: Export Kurang Jam, Ringkasan Absen Terlewat HR, Approve per Menu Daun (`MODULE-HRIS`) | ready-for-qa | 2026-10-27 |
| [EPIC-068](./EPIC-068-alokasi-saldo-cuti.md) | Alokasi Saldo Cuti oleh HR — Manual, Massal, Sisa Bawaan (`MODULE-HRIS`) | ready-for-qa | 2026-10-26 |
| [EPIC-069](./EPIC-069-work-location-toko.md) | Work Location Toko — Lengkapi Profil, Tambah Toko Baru, Benahi Penempatan (`MODULE-HRIS`) | ready-for-qa | 2026-10-28 |
| [EPIC-070](./EPIC-070-penempatan-jadwal-massal.md) | Penempatan & Jadwal Shift — Massal, Manual, Lebih Jelas (`MODULE-HRIS`) | ready-for-qa | 2026-10-29 |
| [EPIC-071](./EPIC-071-pengatur-jadwal-toko.md) | Pengatur Jadwal Toko — Jabatan Tertentu Mengatur Jadwal & Penempatan (`MODULE-HRIS`) | ready-for-qa | 2026-10-29 |
| [EPIC-072](./EPIC-072-detail-pengajuan-penyetuju.md) | Detail Pengajuan untuk Penyetuju — Alasan & Dokumentasi Terlihat Sebelum Memutus (`MODULE-HRIS`) | ready-for-qa | 2026-10-30 |
| [EPIC-073](./EPIC-073-jadwal-toko-akses-hr-pintasan.md) | Jadwal Toko — Tampil untuk HR & Pintasan di Beranda HP (`MODULE-HRIS`) | ready-for-qa | 2026-10-30 |
| [EPIC-074](./EPIC-074-absensi-tim-atasan.md) | Absensi Tim — Atasan Melihat Presensi Anggota Timnya (`MODULE-HRIS`) | ready-for-qa | 2026-10-30 |
| [EPIC-075](./EPIC-075-export-absensi-salary-kontrak.md) | Export Absensi per Toko, Cari & Export Salary, Bug Kontrak dan Struktur Gaji (`MODULE-HRIS`) | ready-for-qa | 2026-10-30 |
| [EPIC-076](./EPIC-076-tnc-pinjaman-kasbon.md) | Syarat & Ketentuan Pinjaman dan Kasbon (`MODULE-HRIS`) | ready-for-qa | 2026-11-01 |
| [EPIC-077](./EPIC-077-info-keterlambatan-ess.md) | Info Keterlambatan & Tingkat Teguran/SP di ESS (`MODULE-HRIS`) | ready-for-qa | 2026-11-02 |
| [EPIC-078](./EPIC-078-jam-kerja-hq-operations.md) | Jam Kerja HQ & Operations untuk Penilaian Terlambat (`MODULE-HRIS`) | ready-for-qa | 2026-11-02 |
| [EPIC-079](./EPIC-079-jam-kerja-sistem-shift.md) | Jam Kerja Sistem Shift, Libur Nasional & Cuti Bersama (`MODULE-HRIS`) | ready-for-qa | 2026-11-02 |
| [EPIC-080](./EPIC-080-checkout-otomatis.md) | Checkout Otomatis per Jabatan & 2 Shift dalam Sehari (`MODULE-HRIS`) | ready-for-qa | 2026-11-02 |
| [EPIC-081](./EPIC-081-nip-manual.md) | NIP Karyawan Diisi Manual, Wajib (`MODULE-HRIS`) | ready-for-qa | 2026-11-13 |
| [EPIC-082](./EPIC-082-pph21-bpjs-nonaktif.md) | Saklar Nonaktif PPh 21 & BPJS di Pengaturan Gaji (`MODULE-PAYROLL`) | ready-for-qa | 2026-11-02 |
| [EPIC-083](./EPIC-083-cleanup-data-20-oktober.md) | Cleanup Data HRIS per 20 Oktober 2026 — DM-01 (`MODULE-HRIS`) | done | 2026-11-03 |
| [EPIC-084](./EPIC-084-ketentuan-cuti-izin.md) | Ketentuan Cuti & Izin + SLA Pengajuan terhadap Payroll (`MODULE-HRIS`) | ready-for-qa | 2026-11-03 |
| [EPIC-085](./EPIC-085-ketentuan-lembur.md) | Ketentuan Lembur + Batas 72 Jam per Cut Off (`MODULE-HRIS`) | ready-for-qa | 2026-11-03 |
| [EPIC-086](./EPIC-086-data-kerja-massal.md) | Pengisian Massal Data Kerja (Jadwal, Shift, Penempatan) via Template Excel (`MODULE-HRIS`) | ready-for-qa | 2026-11-13 |
| [EPIC-087](./EPIC-087-foto-profil.md) | Upload Foto Profil Akun (`MODULE-IDENTITY`) | done | 2026-11-09 |
| [EPIC-088](./EPIC-088-verifikasi-lampiran-cuti.md) | Verifikasi Lampiran Cuti/Izin oleh HR (`MODULE-HRIS`, ES-11) | done | 2026-11-09 |
| [EPIC-089](./EPIC-089-lembur-lebih-4-jam.md) | Lembur Lebih dari 4 Jam dengan Keterangan, Dokumentasi Opsional (`MODULE-HRIS`) | done | 2026-11-09 |
| [EPIC-090](./EPIC-090-riwayat-persetujuan-tim.md) | Riwayat Persetujuan Tim untuk Atasan (`MODULE-HRIS`) | done | 2026-11-09 |
| [EPIC-091](./EPIC-091-pinjaman-atasan-langsung.md) | Penyetuju Minimal SPV untuk Semua Pengajuan + Kasbon/Pinjaman Tiga Tahap (`MODULE-HRIS`, `MODULE-PAYROLL`) | done | 2026-11-09 |
| [EPIC-092](./EPIC-092-approval-berjenjang.md) | Approval Berjenjang SPV → Manager + HR Mewakili Atasan (`MODULE-HRIS`, `MODULE-PAYROLL`) | done | 2026-11-09 |
| [EPIC-093](./EPIC-093-jadwal-semua-toko.md) | Koordinator Mengatur Jadwal Semua Toko (`MODULE-HRIS`) | done | 2026-11-09 |
| [EPIC-094](./EPIC-094-disiplin-keterlambatan.md) | Keterlambatan Tanpa Potongan + Peringatan Lonceng + Surat Teguran/SP oleh HR (`MODULE-HRIS`, `MODULE-PAYROLL`) | done | 2026-11-09 |
| [EPIC-095](./EPIC-095-resign-terjadwal.md) | Resign Terjadwal — Tanggal Efektif di Masa Depan (`MODULE-HRIS`) | done | 2026-11-09 |
| [EPIC-096](./EPIC-096-pemetaan-data-karyawan-hr.md) | Pemetaan Data Karyawan dari File HR ke Production (`MODULE-HRIS`) | done | 2026-11-09 |
| [EPIC-097](./EPIC-097-pilihan-atasan-terpotong.md) | Pilihan Manager (Atasan Langsung) Terpotong 200 Karyawan (`MODULE-HRIS`) | done | 2026-11-09 |
| [EPIC-098](./EPIC-098-impor-karyawan-nip-atasan.md) | Impor Karyawan Excel Ditolak karena NIP Atasan (`MODULE-HRIS`) | ready-for-qa | 2026-11-13 |
| [EPIC-099](./EPIC-099-format-nip-urut.md) | Format NIP YYYYMM + Nomor Urut (`MODULE-HRIS`) | ready-for-qa | 2026-11-13 |
| [EPIC-100](./EPIC-100-kode-status-toko-massal.md) | Kode & Status Toko Massal lewat Template (`MODULE-HRIS`, `MODULE-CONFIGURATION`) | ready-for-qa | 2026-11-13 |
| [EPIC-101](./EPIC-101-bagan-organisasi-draft6.md) | Bagan Organisasi Draft 6 — Master Data Fase 1 (`MODULE-HRIS`) | done | 2026-11-10 |
| [EPIC-102](./EPIC-102-posisi-kosong-approve-versi.md) | Posisi Kosong & Persetujuan Versi Bagan — Fase 2a (`MODULE-HRIS`) | ready-for-qa | 2026-11-13 |
| [EPIC-103](./EPIC-103-impor-versi-bagan.md) | Impor Versi Bagan dari Template Excel — Fase 2b (`MODULE-HRIS`) | ready-for-qa | 2026-11-13 |
| [EPIC-104](./EPIC-104-rapikan-bagan.md) | Rapikan Bagan Organisasi — Minor EPIC-102 & EPIC-103 (`MODULE-HRIS`) | ready-for-qa | 2026-11-13 |
| [EPIC-105](./EPIC-105-risiko-data-minor.md) | Tutup Risiko Data dari Minor yang Ditunda (`MODULE-HRIS`, `MODULE-PROCUREMENT`) | ready-for-qa | 2026-11-13 |
| [EPIC-106](./EPIC-106-struktur-bisnis-paddy-group.md) | Struktur Bisnis Paddy Group — Satu Holding, Dua Perusahaan Sejajar (`MODULE-CONFIGURATION`, lintas modul) | ready-for-qa | 2026-11-12 |
| [EPIC-107](./EPIC-107-pindah-toko-massal.md) | Kode Toko Massal + Pindah Toko Karyawan Massal (`MODULE-HRIS`, `MODULE-CONFIGURATION`) | ready-for-qa | 2026-11-13 |
| [EPIC-117](./EPIC-117-paket-perbaikan-pra-rilis.md) | Paket Perbaikan Pra-Rilis (`MODULE-HRIS`, `MODULE-PAYROLL`) | ready-for-qa | 2026-11-18 |
| [EPIC-118](./EPIC-118-slip-gaji-password-edit-payroll.md) | Slip Gaji Ringkas, Password ESS, Edit Payroll per Karyawan (`MODULE-PAYROLL`) | ready-for-qa | 2026-11-20 |
| [EPIC-119](./EPIC-119-gaji-hq-cuti-ultah-koreksi-terlambat.md) | Gaji HQ Tidak Dibagi, Cuti Ulang Tahun 2 Bulan, Koreksi Terlambat Bungsu (`MODULE-HRIS`, `MODULE-PAYROLL`) | ready-for-qa | 2026-11-20 |
| [EPIC-120](./EPIC-120-redesign-detail-run-payroll.md) | Redesign Halaman Detail Run Payroll (`MODULE-PAYROLL`) | ready-for-qa | 2026-11-20 |
| [EPIC-121](./EPIC-121-hr-batalkan-cuti-disetujui.md) | HR Membatalkan Cuti/Izin yang Sudah Disetujui (`MODULE-HRIS`) | ready-for-qa | 2026-11-20 |
| [EPIC-122](./EPIC-122-pembulatan-jam-lembur.md) | Pembulatan Jam Lembur per Pengajuan (`MODULE-PAYROLL`) | ready-for-qa | 2026-11-20 |
| [EPIC-123](./EPIC-123-lembur-batas-dan-tampilan-dibulatkan.md) | Batas, Keterangan, dan Tampilan Lembur Memakai Jam Dibulatkan (`MODULE-HRIS`) | ready-for-qa | 2026-11-20 |
| [EPIC-124](./EPIC-124-slip-izin-sakit-pribadi-tunjangan-penuh.md) | Slip Izin Sakit & Izin Pribadi Sesuai Hitungan HR, Tunjangan Penuh (`MODULE-PAYROLL`) | ready-for-qa | 2026-11-20 |
| [EPIC-125](./EPIC-125-pengajuan-sampai-closing.md) | Pengajuan Karyawan Terbuka sampai Closing Periode (`MODULE-HRIS`) | ready-for-qa | 2026-11-21 |
| [EPIC-126](./EPIC-126-list-lembur-tidak-terpotong.md) | Semua List Lembur Tampil Utuh, dengan Cari dan Halaman (`MODULE-HRIS`) | ready-for-qa | 2026-11-21 |
| [EPIC-140](./EPIC-140-sakit-boleh-diajukan-mundur.md) | Izin Sakit Boleh Diajukan Sesudah Hari Sakit (`MODULE-HRIS`) | done | 2026-12-03 |

Aturan:
- Epic + registry ini adalah sumber kebenaran status pekerjaan (canonical).
- Keputusan durable dicatat di bagian **Automation Log** masing-masing epic.
- Satu task group = satu unit kerja PR-sized.

Registry modul yang bisa dipanggil untuk deploy: [docs/modules/README.md](../modules/README.md).
