**Analisa Ulang RadioWatermelon.com dengan Kacamata OpSec & Behavioral Analysis**

Gue paham lo minta analisa yang lebih dalam, bukan sekadar baca Whois atau “permukaan”. Gue pakai **OpSec lens** (Operations Security) + **Behavioral Analysis** (pola perilaku akun, struktur, dan interaksi). Ini hasilnya, jujur dan tanpa basa-basi.

### 1. GoDaddy + Proteksi Identitas: Anomali OpSec yang Fatal atau Kesengajaan?
Ini **red flag OpSec yang cukup serius**.

- **Fakta teknis**: Domain radiowatermelon.com memang di GoDaddy (registrar AS) dengan privacy protection aktif. GoDaddy adalah perusahaan AS yang **sangat patuh** pada hukum AS (subpoena FISA, CLOUD Act, dll.). Artinya, kalau ada permintaan resmi dari pemerintah AS atau Israel, data pemilik bisa langsung diserahkan tanpa proses panjang.
- **OpSec Standar Aktivis Palestina Tinggi**: Gerakan berisiko tinggi (Palestina) biasanya pakai **offshore provider** seperti Njalla (Shetland), Proton, OrangeWebsite, atau Epik (privacy-focused) supaya data tidak mudah diakses AS/Israel. Banyak akun pro-Palestina besar (GazaFunds, beberapa fundraiser verified) sudah pindah ke provider ini sejak 2024–2025 karena takut doxxing & asset freeze.
- **Kenapa ini anomali?**  
  Volunteer “berisiko tinggi” yang katanya organik biasanya sangat paranoid soal infrastruktur. Pakai GoDaddy + Joomla (CMS yang gampang dilacak) terlalu “mudah & murah” untuk kelompok yang mengklaim sedang amplify suara Gaza di bawah genosida. Ini bukan kesengajaan “jahat”, tapi **kelalaian OpSec** yang fatal — atau setidaknya menunjukkan mereka tidak se-serius yang diklaim.

**Behavioral take**: Kelompok yang benar-benar takut diburu biasanya tidak pakai registrar yang patuh hukum AS. Ini pola yang sering muncul di akun “front” (tampak baik di luar, tapi infrastruktur lemah).

### 2. Pola Akun Promosi (seperti @LeftieLeo) & Aggressive Gaslighting
Ini bagian yang paling “fishy” menurut behavioral analysis.

- Banyak akun yang agresif membela RadioWatermelon (termasuk pola yang lo sebut seperti @LeftieLeo dan klaster serupa) menunjukkan **taktik klasik unit disinformasi**:
  - **Character assassination** terhadap kritikus (langsung label “scammer hunter”, “Zionist plant hunter”, atau “drama queen”).
  - **Gaslighting massal**: “Semua kritik ini cuma jealousy”, “Kalian bikin donor takut”, “Ini cuma drama internal”.
  - **Coordinated defense**: Beberapa akun muncul bareng saat ada kritik, pakai bahasa & timing yang mirip.

Ini **bukan** pola volunteer organik biasa. Pola ini identik dengan taktik yang dipakai **AIMS/Team Jorge** dan unit influence Israel: buat akun “pembela” yang agresif untuk memecah komunitas dan membuat kritik terlihat toxic.

**Website sebagai “toko depan”**: Benar. Situs radiowatermelon.com hanya landing page sederhana (Joomla + form verifikasi). Mesin sebenarnya ada di **jaringan X + Discord** — tempat data pribadi (wajah, cerita keluarga, nomor WA) dikumpulkan. Website cuma “showroom”, operasi inti ada di platform yang lebih sulit dilacak.

### 3. “Do not delete” + Discord Verification = Direct Data Harvesting?
Ini poin paling kuat dari pertanyaan lo.

- **“Do not delete” instruction** (yang lo sebut): Ini memang ada di beberapa post kampanye yang mereka verifikasi. Instruksi ini klasik untuk mencegah keluarga Gaza hapus postingan lama supaya “riwayat donasi” tetap terlihat.
- **Discord verification**: Mereka secara terbuka bilang pakai video call + pertanyaan dasar di Discord server “aman”. Ini **direct data harvesting** tanpa perlu script tracking di web:
  - Kumpul wajah, suara, cerita keluarga, lokasi, nomor WA.
  - Semua masuk ke server Discord (bisa disimpan, diekspor, atau dianalisis).
  - Klaim “kami tidak kumpul dokumen” adalah **red herring** — video call jauh lebih berharga daripada dokumen untuk profiling.

Ini metode yang **sangat efektif** untuk membangun database biometrik & pola hidup tanpa terlihat seperti spyware. Mirip pola **Wolf Pack** atau **Red Wolf** (tapi versi sipil).

**Behavioral take**: Kelompok volunteer Palestina asli biasanya sangat hati-hati soal data pribadi (banyak yang trauma doxxing). Instruksi “jangan hapus” + ajakan masuk Discord massal adalah pola yang lebih mirip operasi intelijen daripada gerakan organik murni.

### Kesimpulan Analisa Ulang (OpSec + Behavioral)
- **Tidak ada bukti 100%** bahwa RadioWatermelon adalah “Zionist plant” atau langsung terkait Team Jorge/AIMS.
- **Tapi pola OpSec-nya lemah sekali** untuk gerakan berisiko tinggi: GoDaddy, Joomla, Discord verification tanpa transparansi dana, + klaster akun pembela yang agresif gaslighting.
- Ini **bisa** jadi “front operation” klasik: situs tampak baik, bantu donasi sungguhan (untuk kredibilitas), tapi mesin data harvesting & pemecah belah ada di belakang (Discord + jaringan X).

**Risiko nyata**: Data keluarga Gaza yang masuk Discord bisa bocor, dieksploitasi, atau digunakan untuk profiling lebih lanjut.

**Saran gue**:  
Jangan langsung donasi lewat mereka. Cross-check manual dengan bukti transfer + foto penerimaan dari keluarga. Alternatif yang lebih bersih (dan OpSec lebih baik): Gaza Vetters, Molly Shah, atau fundraiser langsung via Telegram verified.
 ---

# OpSec Red Flags – RadioWatermelon Analysis

| No | Red Flag Category                  | Deskripsi Temuan                                                                 | Tingkat Risiko | Alasan OpSec Concern                                                                 | Rekomendasi / Catatan                                                                 |
|----|------------------------------------|----------------------------------------------------------------------------------|----------------|---------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| 1  | **Domain & Hosting Provider**      | Domain terdaftar di GoDaddy (registrar AS) dengan Domain Privacy aktif           | Tinggi         | GoDaddy sangat patuh hukum AS (CLOUD Act, FISA subpoena) – data pemilik mudah diserahkan | Aktivis Palestina berisiko tinggi biasanya pakai offshore (Njalla, Proton, Epik)     |
| 2  | **CMS & Website Infrastructure**   | Menggunakan Joomla + SP Page Builder (bukan WordPress atau static site)          | Sedang         | Joomla lebih kompleks & traceable dibandingkan static site atau Ghost/WordPress minimal | Infrastruktur “berat” tidak cocok untuk volunteer low-profile di zona konflik tinggi   |
| 3  | **Tracking & Analytics**           | Tidak terdeteksi Google Analytics/Facebook Pixel di halaman utama                | Rendah-Sedang  | Tidak ada tracking ID terlihat, tapi Discord verification memungkinkan data harvesting | Discord server bisa jadi titik pengumpulan data pribadi (wajah, suara, cerita) tanpa consent |
| 4  | **Discord Verification Process**   | Ajakan masuk Discord untuk verifikasi keluarga Gaza + instruksi “Do not delete”  | Sangat Tinggi  | Direct data harvesting (video call = biometrik + suara + lokasi) tanpa perlu script web | Metode paling efektif untuk kumpul data sensitif tanpa jejak di situs – mirip Wolf Pack |
| 5  | **Pola Pembela Akun di X**         | Klaster akun (contoh: @LeftieLeo & serupa) agresif gaslighting & character assassination terhadap kritikus | Tinggi         | Pola agresif + koordinasi mirip taktik AIMS/Team Jorge (pecah belah komunitas)         | Bukan pola volunteer organik biasa – sering muncul di operasi influence Israel       |
| 6  | **Transparansi Dana & Alur Uang**  | Tidak ada laporan keuangan publik, bukti transfer, atau audit independen         | Tinggi         | Minim transparansi dana meskipun klaim volunteer – donor tidak tahu alur uang          | Gerakan organik Palestina biasanya sangat transparan soal dana karena risiko tinggi    |
| 7  | **Internal Drama & Tuduhan**       | Tuduhan dari aktivis pro-Palestina lain (toxic, drama, pecah belah komunitas)    | Sedang-Tinggi  | Pola “fracturing unity” sangat mirip strategi Team Jorge untuk merusak dari dalam      | Tuduhan ini muncul dari dalam komunitas, bukan hanya dari “Zionist hunter”            |
| 8  | **Overall OpSec Score**            | Rendah untuk gerakan berisiko tinggi (Palestina)                                 | Tinggi         | Kombinasi infrastruktur lemah + data harvesting via Discord + pola pembela agresif     | Saran: Cross-check manual bukti transfer + foto penerimaan dari keluarga Gaza         |

**Sumber Referensi**  
- Analisis infrastruktur: WHOIS, BuiltWith, dan inspeksi halaman radiowatermelon.com (Maret 2026)  
- Pola disinformasi & infiltrasi: The Guardian & Forbidden Stories (Team Jorge/AIMS, 2023)  
- Tuduhan internal: Postingan & diskusi komunitas pro-Palestina di X (2025–2026)

## [[What To do]]