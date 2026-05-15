**✅ Analisis Forensik Jejak Digital Discord (Trojan Horse Aid Context)**

Berikut adalah analisis mendalam tentang **jejak digital** yang ditinggalkan saat menggunakan Discord untuk verifikasi donasi Gaza (seperti yang sering dilakukan Radiowatermelon dan sejenisnya).

### 1. Apa yang Discord Kumpulkan Saat Digunakan untuk Verifikasi

Discord adalah salah satu platform **paling berbahaya** untuk verifikasi video call karena:

| Jenis Data                          | Detail yang Terekam                                      | Risiko Tinggi |
|-------------------------------------|----------------------------------------------------------|---------------|
| **User ID & Account Metadata**      | Discord ID, username, tag, tanggal pembuatan akun       | Tinggi |
| **IP Address & Lokasi**             | IP asli + perkiraan lokasi (city level)                 | Sangat Tinggi |
| **Device Fingerprint**              | Model HP/PC, OS, browser, resolusi layar, timezone      | Tinggi |
| **Voice & Video Data**              | Rekaman panggilan (jika server simpan atau di-record)   | Sangat Tinggi |
| **Chat Logs & File Upload**         | Semua chat, foto, video yang dikirim                     | Tinggi |
| **Server & Channel Activity**       | Siapa join server, waktu aktif, interaksi antar user    | Tinggi |
| **Behavioral Data**                 | Pola typing, waktu online, voice pattern                 | Sedang-Tinggi |

### 2. Bagaimana Data Ini Bisa Dieksploitasi

- **Unit 8200 / Mossad** bisa meminta data Discord melalui jalur hukum AS (karena Discord berbasis di AS) atau melalui celah teknis.
- Data biometrik suara + wajah dari video call bisa langsung masuk ke **Wolf Pack**.
- IP Address + Device Info memudahkan pelacakan lokasi rumah di Gaza.
- Semua chat dan file yang diupload bisa disimpan permanen di server Discord.

**Risiko Tertinggi:**
- Video call verifikasi → rekaman suara + wajah + latar belakang rumah → data sangat lengkap.
- Server Discord milik fundraiser → admin server bisa menyimpan semua rekaman secara otomatis.
- Discord sendiri menyimpan metadata untuk jangka waktu lama.

### 3. Jejak Digital yang Sulit Dihapus

- **Permanent User ID** → Selamanya terhubung dengan akun Discord.
- **Joined Servers** → Jejak bergabung ke server fundraiser tetap kelihatan.
- **Message History** → Chat dengan admin fundraiser bisa dijadikan bukti.
- **Voice Print** → Suara bisa dianalisis untuk identifikasi jangka panjang.

### 4. Kesimpulan Forensik

**Discord adalah salah satu platform paling berbahaya** yang digunakan Trojan Horse Aid karena:

- Mudah menyimpan rekaman video call.
- Memberikan metadata lengkap (IP, device, lokasi).
- Server pribadi fundraiser bisa mengumpulkan data secara terpusat.
- Data mudah diakses oleh pihak ketiga (termasuk intelijen melalui jalur hukum AS).

**Perbandingan Risiko Platform Verifikasi:**

| Platform       | Risiko Biometrik | Risiko Metadata | Rekomendasi |
|----------------|------------------|-----------------|-------------|
| Discord        | Sangat Tinggi    | Sangat Tinggi   | Hindari |
| WhatsApp       | Tinggi           | Tinggi          | Hindari untuk verifikasi |
| Signal         | Sedang           | Rendah          | Lebih aman |
| Transfer Bank Langsung | Rendah        | Rendah          | Paling direkomendasikan |

**Saran Praktis:**
- Jangan pernah verifikasi donasi lewat Discord.
- Gunakan **Signal** jika memang harus video call (lebih terenkripsi).
- Lebih baik minta **bukti transfer bank langsung** ke rekening keluarga Gaza.
- Strip metadata video sebelum kirim (gunakan app Scrambled Exif).

[[panduan cara strip metadata + deteksi jejak Discord secara lengkap]] >> [[Analisis jejak WhatsApp]]
 
## [[Bedah forensik IP Discord]]