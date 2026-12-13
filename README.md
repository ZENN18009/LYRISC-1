# Lyrics Mod (Fabric, Minecraft 26.2)

Menampilkan lirik lagu yang sedang diputar (Spotify atau YouTube) di layar Minecraft.
Hanya untuk **Windows 10/11**.

## Cara build jadi .jar
1. Pasang **JDK 25** (mis. Microsoft Build of OpenJDK 25).
2. Ekstrak folder ini, buka Command Prompt di dalamnya.
3. Jalankan `gradlew.bat build` (pertama kali butuh internet dan agak lama).
4. Hasilnya: `build\libs\lyricsmod-1.0.0.jar`.

Tanpa memasang JDK: unggah isi folder (termasuk `.github`) ke repository GitHub,
buka tab **Actions**, tunggu build selesai, lalu unduh artifact `lyricsmod-jar`.

## Pasang
1. Pasang Fabric Loader untuk 26.2 (https://fabricmc.net/use).
2. Taruh `lyricsmod-1.0.0.jar` dan Fabric API untuk 26.2 ke folder `.minecraft\mods`.
3. Putar lagu di Spotify atau YouTube (browser), lalu masuk ke dunia Minecraft.

## Kontrol
| Perintah | Fungsi |
|---|---|
| `K` | tampil/sembunyi |
| `/lyrics` | status: lagu yang terdeteksi |
| `/lyrics size 2` | ukuran teks (0.5 - 4) |
| `/lyrics y 60` | posisi vertikal (persen layar) |
| `/lyrics offset 500` | lirik lebih cepat 0,5 dtk (negatif = lebih lambat) |
| `/lyrics reload` | cari ulang lirik |

## Cara kerja
- Lagu dibaca dari kontrol media Windows lewat skrip PowerShell kecil
  (`nowplaying.ps1`, hanya membaca; dijalankan dengan `-ExecutionPolicy Bypass`).
- Judul dan artis dikirim ke https://lrclib.net untuk mencari lirik. Tidak perlu login.
- Warna karaoke berjalan berdasarkan perkiraan, karena data lirik hanya punya waktu per baris.
