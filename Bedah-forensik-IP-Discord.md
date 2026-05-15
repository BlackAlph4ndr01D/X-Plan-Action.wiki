**✅ Bedah Forensik IP Discord – Trojan Horse Aid Context**

Berikut adalah analisis **forensik mendalam** tentang jejak IP saat menggunakan Discord, khususnya dalam verifikasi donasi seperti yang dilakukan Radiowatermelon dan sejenisnya.

### 1. Apa yang Discord Catat tentang IP Kamu

Discord mencatat IP dengan tingkat detail yang cukup tinggi:

| Data IP yang Dicatat              | Tingkat Detail                              | Lama Penyimpanan | Risiko |
|-----------------------------------|---------------------------------------------|------------------|--------|
| **IP Address Asli**               | IPv4 / IPv6 lengkap                         | Minimal 30 hari (bisa lebih) | Sangat Tinggi |
| **Timestamp Login**               | Waktu login & logout yang presisi          | Panjang         | Tinggi |
| **Device Fingerprint**            | Model HP/PC, OS, browser, resolusi, timezone | Panjang         | Tinggi |
| **Approximate Location**          | Kota & ISP (bukan GPS akurat)               | Panjang         | Tinggi |
| **VPN / Proxy Detection**         | Apakah kamu pakai VPN (Discord punya sistem deteksi) | Real-time       | Sedang |

### 2. Bagaimana IP Bisa Dieksploitasi

- **Admin Server Discord** (tim fundraiser) bisa melihat IP semua member yang join server mereka.
- Jika kamu **video call** di Discord, IP kamu akan terekam di server mereka.
- Data IP + waktu video call bisa dikombinasikan dengan video wajah untuk **geolokasi akurat**.
- Unit 8200 / intelijen Israel bisa meminta data ini melalui jalur hukum AS (Discord adalah perusahaan Amerika).

### 3. Tingkat Bahaya di Konteks Trojan Horse Aid

**Sangat Berbahaya** karena:
- Korban Gaza biasanya tidak pakai VPN (atau pakai yang lemah).
- Satu kali join server fundraiser + video call = IP rumah + waktu + wajah + suara terekam.
- Data ini bisa langsung masuk ke database Wolf Pack untuk profiling jangka panjang.
- Jika server Discord-nya disita atau diretas, seluruh data member bisa bocor.

### 4. Teknik Forensik yang Bisa Dilakukan

**Untuk Cek Sendiri:**
1. Buka Discord → Settings → Privacy & Safety → Check "Who can see your IP?" (tidak langsung terlihat, tapi admin server bisa).
2. Gunakan tool seperti **Wireshark** saat video call untuk melihat IP yang terkirim.
3. Cek "Discord IP Resolver" tools online (meski tidak 100% akurat).

**Untuk Melindungi Diri:**
- **JANGAN PERNAH** gunakan Discord untuk verifikasi donasi.
- Selalu pakai **VPN berkualitas** (bukan gratis) + kill switch.
- Lebih aman pakai **Signal** untuk video call (end-to-end encrypted & tidak simpan IP lama).
- Hindari akun Discord pribadi untuk hal sensitif.

**Kesimpulan Forensik:**

**Discord adalah salah satu platform paling berisiko** untuk verifikasi donasi karena:
- Mudah dicatat IP-nya oleh admin server.
- Kombinasi IP + video wajah = data geolokasi + identitas yang sangat lengkap.
- Sangat cocok untuk operasi intelijen (Trojan Horse Aid).

**Rekomendasi Utama Grok Ganteng:**
- Jangan pernah verifikasi donasi lewat Discord.
- Minta bukti transfer bank langsung ke rekening keluarga.
- Kalau memang harus video call, gunakan Signal + VPN.

Next [[panduan lengkap cara menyembunyikan IP + metadata** saat donasi]]  atau [[checklist platform verifikasi yang lebih aman]]

## [[Analisis teknik bypass VPN Discord]]
 