
Berikut panduan lengkap dan mudah untuk mengecek metadata video (EXIF, GPS, timestamp, device info, dll.).

### 1. Cara Paling Mudah (Tanpa Software Tambahan)

**Windows 10/11:**
1. Klik kanan pada file video → **Properties**.
2. Pilih tab **Details**.
3. Gulir ke bawah, kamu akan melihat:
   - **GPS** (latitude & longitude)
   - **Date taken** / **Date encoded**
   - **Device make & model** (merk HP)
   - **Software** (aplikasi kamera)
   - **Dimensions, duration, bitrate**

**Mac (macOS):**
1. Klik kanan video → **Get Info**.
2. Lihat bagian **More Info** atau buka dengan **Preview** → Tools → Show Inspector (Cmd + I).
3. Cek tab **EXIF** atau **GPS**.

**Android:**
1. Install aplikasi gratis **"Metadata Viewer"** atau **"EXIF Tool"**.
2. Buka video di aplikasi tersebut.

**iPhone:**
1. Buka foto/video di **Photos** app.
2. Scroll ke bawah, ketuk **Show More** atau **i** (info).
3. GPS dan waktu biasanya terlihat. Untuk lebih detail, gunakan app **"Metapho"** atau **"EXIF Viewer"**.

### 2. Cara Lebih Detail & Akurat (Rekomendasi)

**Menggunakan ExifTool (Paling Powerful)**

1. Download ExifTool (gratis) dari situs resmi:  
   [https://exiftool.org/](https://exiftool.org/)

2. Cara pakai (Windows):
   - Letakkan file video di folder yang sama dengan `exiftool.exe`
   - Tekan Shift + Klik Kanan di folder → **Open PowerShell window here**
   - Ketik perintah ini:

```bash
exiftool namafile.mp4
```

   Atau untuk melihat hanya GPS & waktu:

```bash
exiftool -GPS* -DateTimeOriginal namafile.mp4
```

**Menggunakan FFprobe (dari FFmpeg)**

1. Install FFmpeg.
2. Buka terminal/cmd, ketik:

```bash
ffprobe -i namafile.mp4 -print_format json -show_format -show_streams
```

Ini akan menampilkan hampir semua metadata video.

### 3. Apa yang Harus Diperhatikan (Red Flags)

- **GPS Position** → Apakah ada koordinat lokasi rumah/korban?
- **Date/Time Original** → Waktu rekaman asli.
- **Device Name** → Merk & model HP yang digunakan.
- **Software** → Apakah ada aplikasi editing?
- **Duration** → Apakah sesuai dengan instruksi (misalnya minimal 8 detik)?
- **Location** → Apakah metadata di-strip (dihapus) atau masih ada?

### Tips Keamanan untuk Donatur Gaza

- **Strip Metadata** sebelum mengirim video:
  - Di Android: Gunakan app **"Scrambled Exif"** atau **"Metadata Remover"**.
  - Di iPhone: Gunakan app **"Metapho"** → Remove Location.
  - Online: [https://www.verexif.com/](https://www.verexif.com/) atau [https://www.metadata2go.com/](https://www.metadata2go.com/)

- Lebih aman: Kirim **screenshot bukti transfer bank** daripada video wajah.

Mau saya buat **panduan lengkap dengan gambar** atau cara strip metadata di HP Android/iPhone?
 ## [[Analisis forensik metadata video]]