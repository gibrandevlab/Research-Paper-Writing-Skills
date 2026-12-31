# Project Context (operational, shared by all agents)

> Working memory: current focus, decisions, next steps. Read together with RESEARCH.md.
> Keep under ~3,000 tokens. Rewritten only during compaction, reset or an explicit handoff.
> Last compacted: 2026-10-29 | Compaction count: 1

## 1. What this project is

Integrasi Otorisasi Form C MOC (Management of Change) pada modul MR ke Modul `appr` (Approval Central) sistem ERP, mengikuti arsitektur multi-row CAR/PAR tanpa mengubah backend `appr`.

## 2. Current focus

- **Task**: Integrasi otorisasi MOC Form C ke Modul `appr` & komparasi skema `MR_car_header` vs `MR_moc_header`.
- **Status**: Backend MOC (`mr_moc_header.model.js`) telah dimodifikasi (multi-row 2 baris otorisasi: Initiator auto-approve status 1, Approver propose status 0) dan terverifikasi end-to-end terhadap database `BPI_NEW`.
- **Agent of record**: Senior Fullstack Engineer & System Analyst (Gemini)
- **Working dir**: `C:\docker\www\ERP-MR\MR` & `C:\docker\www\ERP-MR\ionic-central-template`

## 3. Database Configuration & Credentials

```json
{
  "host": "10.12.12.245",
  "port": 1433,
  "dialect": "mssql",
  "database": "BPI_NEW",
  "username": "kike",
  "password": "Qwewer12345!@",
  "options": {
    "encrypt": false,
    "trustServerCertificate": true
  }
}
```

## 4. Skema Database Terkait

### A. Tabel Otorisasi (Multi-Row Pattern)
1. **`MR_moc_otorisasi_header`** (Header per Tahap Approval):
   - `id` (int, PK, IDENTITY)
   - `id_jobtitle` (int, NOT NULL) - ID Jabatan (FK ke master `vw_bpionline_Employees.Id_Jobtitle`)
   - `moc_id` (int, NOT NULL) - ID Dokumen MOC
   - `created_date` (date/nchar)
2. **`MR_moc_otorisasi`** (Log Status Approval):
   - `id` (int, PK, IDENTITY)
   - `idHed` (int, NOT NULL) - FK ke `MR_moc_otorisasi_header.id`
   - `Status` (int, NOT NULL) - `0`: Propose, `1`: Approve, `2`: Return
   - `Status_Info` (varchar(100)) - Label status ('propose', 'approve')
   - `Describ` (text/varchar) - Catatan persetujuan / revisi
   - `Action_Date` (datetime/date)
   - `ReturnBy` (int, NULL) - NIP pelaksana aksi

### B. Komparasi Kolom Header (`MR_car_header` vs `MR_moc_header`)
| Informasi Dokumen | Kolom di `MR_car_header` | Kolom di `MR_moc_header` | Penanganan di Modul `appr` |
| :--- | :--- | :--- | :--- |
| Nomor Dokumen | `car_number` (varchar(50)) | `moc_number` (varchar(50)) | Frontend membaca via helper `getApprNumber()` |
| Pembuat / Inisiator | `from_employee` (int) | `initiated_by` (int) | Frontend `approval-carpar` pakai `*ngIf="type !== 'MOC'"` untuk `from_employee`, dan `*ngIf="type === 'MOC'"` untuk `initiated_by` |
| Target / Atasan | `to_employee` (int) | Approver di `MR_moc_otorisasi_header` | Frontend menyembunyikan `to_employee` jika type = 'MOC' |
| Tanggal Pengajuan | `issued_date` (datetime) | `initiated_date` (date) | Frontend: `(appr.issued_date \|\| appr.initiated_date)` |
| Keterangan Masalah | `description_of_nonconformities` | `description` (text) | Frontend: `(dataHead?.description_of_nonconformities \|\| dataHead?.description)` |
| Tipe Perubahan | *(Tidak ada di CAR)* | `change_type` (nvarchar(500)) | Ditampilkan khusus MOC di UI `appr` |
| Alasan Perubahan | *(Tidak ada di CAR)* | `reason_of_change` (text) | Ditampilkan khusus MOC di modal detail |
| Relasi Dokumen CAR | N/A (Master CAR) | `car_id` (int, NULLABLE) | `null` jika MOC standalone, terisi jika linked CAR |
| Verifikasi Akhir | N/A | `verified_by` (int), `verified_date` (date) | Terisi otomatis saat Approver menyetujui MOC |

## 5. Decisions & Architectural Rules

1. **Pola Multi-Row CAR Dipertahankan**: Header otorisasi MOC menyimpan 1 baris per job title (`Record 1`: Initiator, `Record 2`: Approver). Ini selaras dengan SP `proc_approval_by_jobtitle` dan `approval_badges` yang memakai `lead() over (partition by moc_id)`.
2. **Tidak Perlu Kolom `from_employee` / `to_employee` di `MR_moc_header`**: Frontend `approval-carpar.page.html` telah memiliki blok template kondisional khusus MOC (`initiated_by`, `change_type`, `reason_of_change`).
3. **Backend `appr` Zero-Change**: Tidak ada perubahan query, controller, atau SP pada backend modul `appr`.

## 6. Next steps

1. Verifikasi tampilan antrean Form C MOC langsung di UI browser Modul `appr` (login akun atasan NIP `2491`).
2. Uji coba tombol Approve di UI Modul `appr` untuk memastikan transisi status ke `1` berjalan mulus.

## 7. Key files

- `C:\docker\www\ERP-MR\MR\app\model\Audit\mr_moc_header.model.js` (Logika submit 2 baris otorisasi MOC)
- `C:\docker\www\ERP-MR\ionic-central-template\src\app\pages\approval\approval-carpar\approval-carpar.page.html` (Template UI approval)
- `C:\docker\www\ERP-MR\ionic-central-template\src\app\pages\approval\approval-carpar\approval-carpar.page.ts` (Logika frontend approval)
