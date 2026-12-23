# Peta Aset Google — Sistem Lab IF UM Bandung

Dokumen ini memetakan **Google Sheet, Google Form, dan Google Apps Script** yang dipakai website ini, beserta file kode yang mengaksesnya. Gunakan ini kalau perlu mencari/mengedit sesuatu di akun Google.

---

## 1. Ringkasan Cepat: Aset Aktif

| Modul | Google Sheet (ID) | Tab | Backend / Apps Script | Dipakai di file |
|---|---|---|---|---|
| **KIT (log + stok)** | `1z35EWJe5DsSKqoRutAPD7ykHoWiJX8BQF_Ceq8rGUEg` | `Form Responses 1` (gid `14560978`), `Status Stok Real-Time` (gid `1880491898`) | `Lab IF Admin API` (trigger form + verifikasi admin) | `admin/peminjaman.html`, `admin/dashboard.html`, `peminjaman/index.html`, `qr-kit/scan.html`, `admin/js/utils.js` (`kitlog`) |
| **Peminjaman Ruang & Alat** | `1Kd6te5CvI4rdn05G1taE9uaUApYxJtJdqmQeqnrut1A` | `Form Responses 1` (active sheet) | `GetFormPinjam` (POST form publik) + `Lab IF Admin API` (module `peminjaman`) | `peminjaman/index.html`, `admin/peminjaman.html`, `admin/dashboard.html` |
| **Berita** | `15JWk-ItlTGXX3xCNtO4cc8hBLdYVJkCMo0eTcac9QO4` | `Sheet1` | `Lab IF Admin API` (module `berita`) | `index.html`, `berita/index.html`, `info/index.html`, `admin/dashboard.html` |
| **Bebas Lab** | `1Ke7WpL9qsUlez63hyctzIJuQwpCBRbf0uQr3NROtm9g` | `Form Responses 1` | `BebasLab` (POST form publik) + `Lab IF Admin API` (module `bebaslab`) | `bebas-lab/index.html`, `verifikasi.html`, `admin/dashboard.html` |
| **Asprak** | `1xRywx2k0seB7c0Fad_59eCtzzUIagCVHn6c_N4u9Vcs` | `Asprak` | `Lab IF Admin API` (module `asprak`, login + CRUD) | `asprak/index.html`, `admin/dashboard.html` |

> **Catatan penting:** di `admin/js/utils.js`, `sheetIds.peminjaman` masih tertulis ID sheet KIT (`1z35EW...`). ID itu hanya dipakai untuk pengecekan modul di frontend; **backend `Lab IF Admin API` yang menentukan sheet tujuan**, yaitu `1Kd6te5...` untuk modul `peminjaman` dan `1z35EW...` untuk modul `kitlog`. Jangan tertukar.

---

## 2. Google Form KIT (QR)

| Item | Nilai |
|---|---|
| **Editor** | `https://docs.google.com/forms/d/1vn99UJQ0BlCSCFOYXq-WxDx3Wf1X1LcNGVg5SwwCEX8/edit` |
| **Responder / Link Form** | `https://docs.google.com/forms/d/e/1FAIpQLSecCtPQzcQ3AIAXVn9nIEXXnnwmy7aAnl1ZncqWsXvSvjx_xg/viewform` |
| **Tujuan jawaban** | Sheet `1z35EWJe5DsSKqoRutAPD7ykHoWiJX8BQF_Ceq8rGUEg` → tab `Form Responses 1` |

**Entry ID (dipakai prefill di `qr-kit/scan.html`):**

| Pertanyaan | Entry ID | Wajib |
|---|---|---|
| Status Transaksi (`Peminjaman` / `Pengembalian`) | `1593568068` | ✅ |
| Kode Kotak Kit | `289718635` | ✅ |
| Nama Lengkap Mahasiswa (Perwakilan Kelompok) | `846999472` | ❌ (opsional; auto-isi saat pengembalian) |
| NIM Mahasiswa | `1404119884` | ❌ |
| Kelas / Mata Kuliah | `1292900818` | ❌ |
| Nama Dosen Pengampu | `1207025333` | ❌ |
| Nomor WhatsApp Aktif | `1872223922` | ❌ |
| Kondisi Komponen | `1684426927` | ✅ |
| Catatan Komponen (jika ada) | `1457847096` | ❌ |
| Link Foto Isi Kotak (wajib, upload ke Drive) | `1315897282` | ✅ |

**Kolom di `Form Responses 1` (urutan):** Timestamp, Status Transaksi, Kode Kotak Kit, Nama Lengkap Mahasiswa (Perwakilan Kelompok), NIM Mahasiswa, Kelas / Mata Kuliah, Nama Dosen Pengampu, Nomor WhatsApp Aktif, Kondisi Komponen, Catatan Komponen (jika ada), Link Foto Isi Kotak, **Verifikasi Laboran**, **Diverifikasi Oleh**, **Catatan Verifikasi**.

**Kolom di `Status Stok Real-Time`:** `Kode Kotak`, `Tipe`, `Status Terakhir` (kolom C), ...

---

## 3. Google Apps Script (Project)

### AKTIF — wajib dijaga

| Nama Project | Project ID | Fungsi | Link |
|---|---|---|---|
| **Lab IF Admin API** | `1gm0uoWEqPkSGNC1ZDKAwU1CJPEf1mc6uUpu71_i8KD-gO2dHGcfcbGIb` | Backend admin: login/token, `getData`, `addData`, `updateData`, `deleteData` untuk 5 modul; **trigger From spreadsheet → On form submit** memanggil `updateKitStatus()` → `autofillReturn_()` (isi Nama/NIM/Kelas/Dosen/WA baris Pengembalian dari Peminjaman terakhir) + update `Status Stok Real-Time`; `updateKitStatus_()` dipanggil saat verifikasi KIT; `setupKitTriggerOnce()` untuk pasang ulang trigger | [Editor](https://script.google.com/home/projects/1gm0uoWEqPkSGNC1ZDKAwU1CJPEf1mc6uUpu71_i8KD-gO2dHGcfcbGIb/edit) |
| **GetFormPinjam** | `1Fi4D99krnVujZPZdB1zHnU1UkaNYpfD-v7rMN3bnvbSfcHuw0xUzsdD8` | Terima POST form peminjaman ruang & alat, upload surat ke Drive, append ke sheet `1Kd6te5...` | [Editor](https://script.google.com/home/projects/1Fi4D99krnVujZPZdB1zHnU1UkaNYpfD-v7rMN3bnvbSfcHuw0xUzsdD8/edit) |
| **BebasLab** | `1UGrWObgWuM-9C5yEqPjCfqcTr6XkcmJGoCPdQWql9_1eDkYNmfaZdBSy` | Terima POST form Bebas Lab, upload BAP ke Drive, append ke sheet `1Ke7WpL...` | [Editor](https://script.google.com/home/projects/1UGrWObgWuM-9C5yEqPjCfqcTr6XkcmJGoCPdQWql9_1eDkYNmfaZdBSy/edit) |

**Deployment Web App (URL yang dipakai kode website):**

| URL | Project | Dipakai di |
|---|---|---|
| `https://script.google.com/macros/s/AKfycbx1Un1PgD0dOJyyaDVGa1lXWQK6_BsvSjDmCaAP2-35CxtOkRNXYI5nIfhjEQVpVvUs9g/exec` | **Lab IF Admin API** | `admin/js/utils.js`, `admin/index.html`, `asprak/index.html` |
| `https://script.google.com/macros/s/AKfycbzS5rA-hZfqwVJo4WSIn7xcvVk5hSznypesheqt25c5b56uCwWTzJerzAMoC0S-u4t8/exec` | **GetFormPinjam** | `peminjaman/index.html` (form publik) |
| `https://script.google.com/macros/s/AKfycbwpAUIfS6M4Ex2gctTYX9jTOfBBfXRncC6zEwps78ltN2sR19GH_Y6TTH2SrFKn7yXT4w/exec` | **BebasLab** | `bebas-lab/index.html` (form publik) |

> **Script Properties** wajib di `Lab IF Admin API`: `ADMIN_USER`, `ADMIN_PASS`, `TOKEN_TTL_SECONDS`.

### Project lain di akun (tidak dipakai website ini / kemungkinan lama)

> **GetFormPinjam** (`1Fi4D99krnVujZPZdB1zHnU1UkaNYpfD-v7rMN3bnvbSfcHuw0xUzsdD8`) dan **BebasLab** (`1UGrWObgWuM-9C5yEqPjCfqcTr6XkcmJGoCPdQWql9_1eDkYNmfaZdBSy`) sudah **digabung ke `Lab IF Admin API`** (project utama). Code-nya sekarang berada di project `1gm0uoWEqPkSGNC1ZDKAwU1CJPEf1mc6uUpu71_i8KD-gO2dHGcfcbGIb` dengan URL web app tetap: `https://script.google.com/macros/s/AKfycbx1Un1PgD0dOJyyaDVGa1lXWQK6_BsvSjDmCaAP2-35CxtOkRNXYI5nIfhjEQVpVvUs9g/exec`. Trigger `onFormSubmit` di spreadsheet sudah diarahkan ke `updateKitStatus` + `autofillReturn_` di project admin ini.

> Project `KIT Status` (`16H-yu2f7...`) sudah digabung dan dihapus dari akun.

> Sisa project lain (`KIT QR Setup`, `Validasi Form`, `PendaftaranAsprak`, `Script Warna`, `Admin Web`, 3× `Untitled project`, 2× `Web Jadwal`, `Script Labkom Universitas`, `Script Jadwal Labkom IF`) tetap dicatat sebagai referensi; hapus manual dari halaman `My Projects` di Google Apps Script jika sudah yakin tidak digunakan oleh autotisasi/email.

---

## 4. Alur KIT (Penting)

```
QR stiker (qr-kit/QR-Scan-KIT-01-30.png)
  → https://informaticslabumbandung.github.io/qr-kit/scan.html?kit=KIT-XX
  → cek log terakhir di sheet 1z35EW... / Form Responses 1 (gid 14560978):
      • terakhir Peminjaman  → form prefill "Pengembalian" + Nama/NIM/Kelas/Dosen/WA
      • selain itu           → form prefill "Peminjaman"
  → Google Form (entry ID di atas) → baris baru di Form Responses 1
  → Trigger di "Lab IF Admin API" (on form submit → updateKitStatus):
      autofillReturn_()  : isi identitas baris Pengembalian jika masih kosong
      updateKitStatus()  : tulis Status Stok Real-Time
        Peminjaman   → DIPINJAM
        Pengembalian → MENUNGGU CEK (belum diverifikasi laboran)
  → Admin buka admin/peminjaman.html → tombol "Verifikasi" (gsAPI.updateData('kitlog', ...))
        OK            → TERSEDIA
        Ada Masalah   → ADA MASALAH
        Hilang/Rusak  → HILANG/RUSAK
      (updateKitStatus_() di Lab IF Admin API ikut menyinkronkan stok)
```

**Aturan status:** stok **hanya berubah sah setelah verifikasi laboran**. Submit form mahasiswa hanya mencatat transaksi.

---

## 5. File QR & Tampilan

| File | Keterangan |
|---|---|
| `qr-kit/QR-Scan-KIT-01-30.png` | **Stiker QR aktif** (30 QR, KIT-01…KIT-30) → `scan.html?kit=KIT-XX` |
| `qr-kit/scan-links.csv` | Daftar 30 URL scan baru |
| `qr-kit/scan.html` | Halaman deteksi status & prefill form |
| `qr-kit/prefilled-links.csv` | **Lama** — link langsung ke Google Form (tanpa auto-detect status). Dipakai hanya sebagai referensi entry ID; stiker lama `QR-Stiker-KIT-01-30.png` sudah dihapus. |
| `peminjaman/index.html` | Halaman mahasiswa: form peminjaman ruang/alat + kartu **Ketersediaan Kotak KIT** (status saja, baca `gid=1880491898`) |
| `admin/peminjaman.html` | Admin: grid **Stok Kotak KIT** (3×10), **Log Peminjaman/Pengembalian KIT** + verifikasi, tabel peminjaman ruang/alat |
| `admin/dashboard.html` | Admin: kartu **Status Kotak KIT** (3×10 + ringkasan jumlah) |

Warna status (semua halaman): hijau `TERSEDIA`, merah `DIPINJAM`, kuning `MENUNGGU CEK`, oranye `ADA MASALAH`/`HILANG/RUSAK`.

---

## 6. Perawatan Cepat

- **Ubah password admin** → Script Properties `ADMIN_PASS` di `Lab IF Admin API` (deploy ulang tidak perlu kalau hanya properties).
- **Tambah/ubah kolom form KIT** → perhatikan `autofillReturn_()`, `updateKitStatus()`, dan `updateKitStatus_()` di `Lab IF Admin API` (pakai nama header, bukan index, kecuali `updateData` dengan `columnIndex`).
- **Sheet stok tidak muncul di halaman** → pastikan `Status Stok Real-Time` bisa diakses via `gviz/tq?tqx=out:csv&gid=1880491898` (publish / anyone with link).
- **Trigger hilang** → di `Lab IF Admin API`: jalankan `setupKitTriggerOnce()`, atau Triggers → `From spreadsheet - On form submit` → fungsi `updateKitStatus`.
- **Deploy ulang Web App** → `Lab IF Admin API`: Deploy → Manage deployments → Edit → New version. **URL deployment jangan diganti** supaya tidak perlu ubah kode website.
