# FHIR R4: Inpatient Workflow, Procedure, and Claim Automation (HAPI FHIR)

Proyek ini mendemonstrasikan implementasi End-to-End (E2E) dari alur kerja klinis dan keuangan yang kompleks di rumah sakit, mulai dari pendaftaran, diagnosis, tindakan bedah, farmasi, hingga pengajuan klaim asuransi, menggunakan **Standar FHIR R4** (Fast Healthcare Interoperability Resources).

**Total 22 resources FHIR yang saling terhubung** berhasil dibuat, diintegrasikan, dan divalidasi, menunjukkan kemampuan untuk mereplikasi data bisnis secara akurat dan konsisten.

---

## 🎯 Tujuan Proyek

1.  **Replikasi Alur Kerja Nyata:** Membangun workflow FHIR yang mencerminkan proses Rawat Inap/Operasi Apendiktomi pada seorang pasien (Bpk. Ahmad Darmawan).
2.  **Validasi Referensi:** Memastikan semua resources direferensikan dengan benar, termasuk mengatasi error validasi spesifik pada `Claim` dan `DocumentReference`.
3.  **Penguasaan Modul:** Menunjukkan kemahiran dalam mengimplementasikan Modul **Klinis**, **Farmasi**, **Peralatan**, dan **Keuangan (Billing)** secara terintegrasi.

---

## ⚙️ Detail Implementasi

| Detail               | Nilai                                                                      |
| :------------------- | :------------------------------------------------------------------------- |
| **Spesifikasi FHIR** | R4                                                                         |
| **Server Uji Coba**  | HAPI FHIR (Open Public Test Server)                                        |
| **Skenario Pasien**  | Bpk. Ahmad Darmawan (Diagnosis: Apendisitis Akut)                          |
| **Total Resource**   | **22 Resources**                                                           |
| **Output Utama**     | `Claim`, `ExplanationOfBenefit`, `DocumentReference` (Resume Medis Pulang) |

---

## 📁 Struktur Repositori

Semua body JSON dikelompokkan berdasarkan modul untuk memudahkan navigasi:
FHIR-INPATIENT-WORKFLOW/
├── README.md
├── FHIR_IDs_RawatInap.txt # Daftar Final 22 Resource IDs
├── entity/ # Master Data: Organization, Patient, Practitioner, Device
├── clinical/ # Klinis: Encounter, Condition, Procedure, DiagnosticReport, DocumentReference
├── billing/ # Keuangan: Coverage, Claim, ExplanationOfBenefit
└── pharmacy/ # Farmasi: MedicationRequest, MedicationDispense

---

## 🔑 Resource IDs (Bukti Implementasi)

Berikut adalah ringkasan dari 22 resources FHIR yang berhasil dibuat dan diintegrasikan. ID ini dapat ditarik (GET request) dari server publik HAPI FHIR untuk memvalidasi alur kerja.

```markdown
# =========================================================

# FHIR IDS - RAWAT INAP, PROSEDUR & KLAIM (FINAL)

# Total Resources: 22

# =========================================================

# I. ENTITAS MASTER (FUNDAMENTAL)

Organization/ID_RS_BHAKTI_NEGARA = 51213970
Location/ID_RUANG_OPERASI = 51216420
Location/ID_BANGSAL_MELATI = 51216841
Location/ID_APOTEK_RS = 51263192
Patient/ID_AHMAD_DARMAWAN = 51214735
Practitioner/ID_DR_SARAH = 51214919
Practitioner/ID_APOTEKER_SINTA = 51260844
PractitionerRole/ID_DR_SARAH_ROLE = 51217306
Device/ID_STAPLER_BEDAH = 51329761

# =========================================================

# II. ALUR KLINIS & TINDAKAN (DATA BERDASARKAN PERISTIWA)

Encounter/ID_RAWAT_INAP = 51217492
Condition/ID_APENDISITIS = 51253000
DiagnosticReport/ID_DR_USG = 51255411
DeviceUseStatement/ID_DUS_STAPLER = 51330109

Observation/ID_OBS_TENSION = 51253577
Observation/ID_OBS_SUHU = 51254101
Observation/ID_OBS_LEUKOSIT = 51255796

Medication/ID_MED_ANTIBIOTIK = 51259928
MedicationRequest/ID_MR_ANTIBIOTIK = 51260140
MedicationDispense/ID_MD_ANTIBIOTIK = 51260553

ServiceRequest/ID_SR_APENDIKTOMI = 51254518
Procedure/ID_PROC_APENDIKTOMI = 51254841

DocumentReference/ID_RMP_APENDIKTOMI = 51335864

# =========================================================

# III. MODUL KEUANGAN (BILLING & KLAIM)

Coverage/ID_AHMAD_BPJS = 51259194
Claim/ID_APENDIKTOMI = 51263847
ExplanationOfBenefit/ID_EOB_APENDIKTOMI = 51264204

# =========================================================

🛠️ Alur Kerja Replikasi
Alur kerja ini harus direplikasi melalui request POST/PUT dalam urutan logis berikut untuk memastikan integritas referensi:

1. Master Data: POST Organization, Location, Patient, Practitioner, Device.

2. Klinis Awal: POST Encounter, Condition.

3. Order Tindakan: POST ServiceRequest (Operasi), MedicationRequest (Resep).

4. Eksekusi/Bukti: POST Procedure, MedicationDispense, DiagnosticReport, DeviceUseStatement.

5. Integrasi Klinis/Keuangan:

- PUT Encounter (Integrasi Condition dan Observation).

- POST Coverage.

- POST Claim.

- PUT Claim (Integrasi semua bukti klinis, farmasi, dan peralatan).

- POST ExplanationOfBenefit.

6. Arsip: POST DocumentReference (Resume Medis Pulang) sebagai penutup arsip klinis.

🤝 Kontribusi
Proyek ini bertujuan sebagai bukti implementasi praktis FHIR R4. Silakan fork repositori ini atau hubungi jika Anda memiliki pertanyaan teknis lebih lanjut mengenai implementasi standar HL7 FHIR.

https://www.linkedin.com/in/faniurnila?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=android_app
```
