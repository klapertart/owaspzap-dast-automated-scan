# Panduan OWASP ZAP — Automated Scan untuk Spring Boot

OWASP ZAP (Zed Attack Proxy) adalah tool DAST (Dynamic Application Security Testing) untuk mendeteksi celah keamanan pada aplikasi yang sedang berjalan. Dokumen ini fokus pada penggunaan otomatis via Docker, tanpa perlu membuka GUI.

---

## 1. Prasyarat

| Komponen | Keterangan |
|---|---|
| Docker | ZAP dijalankan via Docker, tidak perlu install ZAP secara terpisah |
| Aplikasi berjalan | ZAP harus bisa mengakses aplikasi Spring Boot yang sudah berjalan di staging |
| Swagger / OpenAPI | Endpoint `/v3/api-docs` harus aktif di aplikasi |

> ZAP **tidak boleh dijalankan ke production**. Selalu gunakan environment staging atau lokal.

---

## 2. Aktifkan Swagger di Spring Boot

ZAP menggunakan dokumentasi Swagger/OpenAPI untuk mengetahui semua endpoint yang perlu discan. Pastikan dependency berikut sudah ada di `pom.xml`:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.3.0</version>
</dependency>
```

Setelah aplikasi berjalan, verifikasi bahwa dokumentasi API bisa diakses di:

```
http://localhost:8080/v3/api-docs
```

Jika berhasil, halaman tersebut menampilkan JSON berisi daftar semua endpoint.

---

## 3. Tiga Jenis Scan

ZAP menyediakan tiga jenis scan otomatis via Docker. Pilih sesuai kebutuhan.

| Jenis | Perintah | Waktu | Cocok untuk |
|---|---|---|---|
| **Baseline Scan** | `zap-baseline.py` | 1–5 menit | Pengecekan cepat, tidak menyerang |
| **API Scan** | `zap-api-scan.py` | 5–15 menit | REST API dengan Swagger |
| **Full Scan** | `zap-full-scan.py` | 15–60 menit | Audit menyeluruh sebelum release |

---

## 4. Baseline Scan

Scan pasif — hanya mengamati, tidak menyerang aplikasi. Cocok untuk pengecekan rutin di CI/CD.

**Linux / Mac:**
```bash
docker run --rm \
  -v $(pwd):/zap/wrk/:rw \
  ghcr.io/zaproxy/zaproxy:stable \
  zap-baseline.py \
  -t http://host.docker.internal:8080 \
  -r zap-baseline-report.html \
  -J zap-baseline-report.json
```

**Windows PowerShell:**
```powershell
docker run --rm `
  -v ${PWD}:/zap/wrk/:rw `
  ghcr.io/zaproxy/zaproxy:stable `
  zap-baseline.py `
  -t http://host.docker.internal:8080 `
  -r zap-baseline-report.html `
  -J zap-baseline-report.json
```

---

## 5. API Scan

Scan aktif yang membaca dokumentasi Swagger untuk mengetahui semua endpoint, lalu menyerang setiap endpoint tersebut. **Ini yang paling direkomendasikan untuk Spring Boot REST API.**

**Linux / Mac:**
```bash
docker run --rm \
  -v $(pwd):/zap/wrk/:rw \
  ghcr.io/zaproxy/zaproxy:stable \
  zap-api-scan.py \
  -t http://host.docker.internal:8080/v3/api-docs \
  -f openapi \
  -r zap-api-report.html \
  -J zap-api-report.json
```

**Windows PowerShell:**
```powershell
docker run --rm `
  -v ${PWD}:/zap/wrk/:rw `
  ghcr.io/zaproxy/zaproxy:stable `
  zap-api-scan.py `
  -t http://host.docker.internal:8080/v3/api-docs `
  -f openapi `
  -r zap-api-report.html `
  -J zap-api-report.json
```

Setelah scan selesai, file laporan akan tersimpan di folder tempat perintah dijalankan:

- `zap-api-report.html` — laporan visual, buka di browser
- `zap-api-report.json` — laporan dalam format JSON, untuk dikirim ke AI

---

## 6. Full Scan

Scan paling lengkap dan paling lama. Jalankan ini sebelum release besar atau audit keamanan.

**Linux / Mac:**
```bash
docker run --rm \
  -v $(pwd):/zap/wrk/:rw \
  ghcr.io/zaproxy/zaproxy:stable \
  zap-full-scan.py \
  -t http://host.docker.internal:8080 \
  -r zap-full-report.html \
  -J zap-full-report.json
```

**Windows PowerShell:**
```powershell
docker run --rm `
  -v ${PWD}:/zap/wrk/:rw `
  ghcr.io/zaproxy/zaproxy:stable `
  zap-full-scan.py `
  -t http://host.docker.internal:8080 `
  -r zap-full-report.html `
  -J zap-full-report.json
```

---

## 7. Memahami Hasil Scan

Output di terminal saat scan berjalan akan seperti ini:

```
WARN-NEW: X-Content-Type-Options Header Missing [10021] x 3
WARN-NEW: Anti-CSRF Tokens Check [20012] x 2
FAIL-NEW: SQL Injection [40018] x 1
PASS: Application Error Disclosure [90022]
```

Penjelasan tiap prefix:

- `PASS` — tidak ada masalah
- `WARN-NEW` — ada temuan tapi severity rendah/medium
- `FAIL-NEW` — ada temuan dengan severity tinggi, perlu segera diperbaiki
- `INFO` — informasi saja, bukan masalah

Untuk detail lebih lengkap, buka file `zap-api-report.html` di browser. Di sana tertera nama celah, level risiko, URL yang terdampak, dan rekomendasi perbaikannya.

---

## 8. Minta AI Menganalisis Hasil Scan

Setelah mendapatkan file `zap-api-report.json`, upload file tersebut ke AI (contohnya Claude di claude.ai), lalu gunakan prompt berikut:

```
Ini adalah hasil scan OWASP ZAP dari Spring Boot service kami (file terlampir).

Tolong:
1. Rangkum temuan berdasarkan tingkat risiko (High, Medium, Low, Informational)
2. Prioritaskan celah mana yang harus diperbaiki terlebih dahulu
3. Untuk setiap temuan High dan Medium, berikan:
   - Penjelasan apa celah keamanannya
   - Endpoint mana yang terdampak
   - Cara memperbaikinya di Spring Boot
```

---

## 9. Integrasi di CI/CD (GitHub Actions)

```yaml
name: OWASP ZAP Scan

on:
  push:
    branches: [ main, develop ]

jobs:
  zap-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Start Spring Boot app
        run: |
          mvn spring-boot:run &
          sleep 30  # tunggu aplikasi siap

      - name: OWASP ZAP API Scan
        uses: zaproxy/action-api-scan@v0.9.0
        with:
          target: http://localhost:8080/v3/api-docs
          format: openapi
          fail_action: false  # ubah ke true agar pipeline gagal jika ada temuan High
```

---

## 10. Troubleshooting

**ZAP tidak bisa mengakses aplikasi di localhost**

Di dalam container Docker, `localhost` merujuk ke container ZAP itu sendiri, bukan mesin host. Gunakan `host.docker.internal` sebagai pengganti `localhost` saat menjalankan ZAP via Docker.

Jika `host.docker.internal` tidak dikenali di Linux, tambahkan flag berikut ke perintah Docker:

**Linux:**
```bash
docker run --rm \
  --add-host=host.docker.internal:host-gateway \
  -v $(pwd):/zap/wrk/:rw \
  ghcr.io/zaproxy/zaproxy:stable \
  zap-api-scan.py \
  -t http://host.docker.internal:8080/v3/api-docs \
  -f openapi \
  -r zap-api-report.html \
  -J zap-api-report.json
```

**Endpoint `/v3/api-docs` tidak ditemukan**

Pastikan dependency `springdoc-openapi` sudah ditambahkan di `pom.xml` dan aplikasi sudah di-restart setelah penambahan dependency tersebut.

**File laporan tidak terbuat di folder lokal**

Pastikan flag `-v $(pwd):/zap/wrk/:rw` ada di perintah Docker. Flag ini yang memetakan folder lokal ke dalam container sehingga file laporan bisa tersimpan di mesin Anda.

---

*Dibuat untuk kebutuhan internal tim · 2025*
