# Ubah Website Jadi Aplikasi Android (.apk) Lewat GitHub

Tutorial ini mengubah **website apa pun** menjadi file `.apk` memakai GitHub Actions. Semuanya gratis dan bisa dilakukan dari HP. Tidak perlu Android Studio.

> Aplikasinya membuka website kamu di dalam jendela layar penuh (bukan aplikasi mandiri), jadi butuh internet. Setiap kali website diperbarui, aplikasinya ikut terbarui tanpa perlu memasang ulang.

## Yang dibutuhkan

- Akun GitHub (gratis).
- Website yang alamatnya diawali `https://`.
- Opsional: gambar `icon.png` ukuran 512x512 untuk ikon aplikasi.

## Langkah-langkah

### 1. Buat repo
Buka GitHub, ketuk **New repository**, beri nama bebas (misalnya `apk-ku`), lalu **Create repository**. Boleh juga memakai repo yang sudah ada.

### 2. Tambahkan file workflow
1. Di repo, ketuk **Add file → Create new file**.
2. Pada kolom nama file, ketik persis:
   ```
   .github/workflows/apk.yml
   ```
   Tanda `/` otomatis membuat folder.
3. Tempel seluruh isi file `apk.yml` dari tutorial ini.
yml```
   # INI HANYA CONTOH

name: Bangun APK
on:
  workflow_dispatch:
permissions:
  contents: write
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - name: Terima lisensi Android SDK
        run: yes | "$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" --licenses > /dev/null || true
      - name: Siapkan proyek Capacitor
        run: |
          set -e
          mkdir -p "$RUNNER_TEMP/apk/www"
          cd "$RUNNER_TEMP/apk"
          cat > www/index.html <<'EOF'
          <!doctype html><meta charset="utf-8"><title>PleXity</title>
          <p>Memuat PleXity ...</p>
          EOF
          cat > capacitor.config.json <<'EOF'
          {
            # ISI DENGAN URL KALIAN MASING-MASING (DIBALIK)
            "appId": "dev.podu.plexity",
            # ISI DENGAN NAMA APK KALIAN
            "appName": "PleXity",
            "webDir": "www",
            "server": {
              # ISI DENGAN URL KALIAN MASING-MASING
              "url": "https://plexity.podu.dev",
              "cleartext": false,
              # INI JUGA ISI DENGAN URL KALIAN MASING-MASING
              "allowNavigation": ["plexity.podu.dev", "plexweb.podu.dev", "*.podu.dev"]
            },
            # KALAU YANG INI TERSERAH
            "android": { "backgroundColor": "#0b0f1a" }
          }
          EOF
          npm init -y
          npm install @capacitor/core@6 @capacitor/cli@6 @capacitor/android@6
          npx cap add android
          npx cap sync android
      
      - name: Pasang ikon
        continue-on-error: true
        run: |
          # INI UNTUK IKON, KALIAN MAU GANTI? TERSERAH KALIAN
          set -e
          res="$RUNNER_TEMP/apk/android/app/src/main/res"
          # SAMAKAN DENGAN FILE .png KALIAN
          src="$GITHUB_WORKSPACE/icon-512.png"
          # YANG INI SETTING SESUKA KALIAN
          for d in mdpi:48:108 hdpi:72:162 xhdpi:96:216 xxhdpi:144:324 xxxhdpi:192:432; do
            IFS=: read -r nama kecil besar <<< "$d"
            convert "$src" -resize "${kecil}x${kecil}" "$res/mipmap-$nama/ic_launcher.png"
            convert "$src" -resize "${kecil}x${kecil}" "$res/mipmap-$nama/ic_launcher_round.png"
            isi=$((besar * 66 / 100))
            convert "$src" -resize "${isi}x${isi}" -background none -gravity center -extent "${besar}x${besar}" "$res/mipmap-$nama/ic_launcher_foreground.png"
          done
      - name: Bangun APK debug
        run: |
          cd "$RUNNER_TEMP/apk/android"
          chmod +x gradlew
          ./gradlew assembleDebug --no-daemon
      - name: Terbitkan APK ke Releases
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          cp "$RUNNER_TEMP/apk/android/app/build/outputs/apk/debug/app-debug.apk" "$RUNNER_TEMP/plexity.apk"
          gh release create "apk-${{ github.run_number }}" "$RUNNER_TEMP/plexity.apk#plexity.apk" \
            --repo "$GITHUB_REPOSITORY" \
            # BOLEH GANTI TITLE DENGAN NAMA SESUKA KALIAN
            --title "PleXity APK #${{ github.run_number }}" \
            # NOTESNYA BOLEH DIGANTI
            --notes "APK debug PleXity. Membuka https://plexity.podu.dev, jadi pembaruan situs langsung terlihat tanpa memasang ulang."
      - uses: actions/upload-artifact@v4
        with:
          name: plexity-apk
          path: ${{ runner.temp }}/apk/android/app/build/outputs/apk/debug/app-debug.apk
# KALAU ADA YANG KELEWAT, MAAF, NAMANYA JUGA TIYANG :)
```
4. Ketuk **Commit changes**.

### 3. (Opsional) Tambahkan ikon
Unggah gambar `icon.png` (512x512) ke halaman utama repo lewat **Add file → Upload files**. Tanpa gambar ini, aplikasi memakai ikon bawaan.

### 4. Jalankan
1. Buka tab **Actions**. Kalau ada tombol *I understand my workflows, go ahead and enable them*, ketuk dulu.
2. Pilih **Bangun APK** di daftar sebelah kiri (di HP: lewat menu).
3. Ketuk **Run workflow** dan isi formulirnya:

| Isian | Artinya | Contoh |
|---|---|---|
| Alamat website | Harus diawali `https://` | `https://tokoku.web.app` |
| Nama aplikasi | Nama yang tampil di HP | `Toko Ku` |
| ID paket | Huruf kecil, minimal dua bagian dipisah titik | `com.namamu.tokoku` |
| Warna latar | Warna saat aplikasi dibuka (kode hex) | `#ffffff` |

4. Ketuk **Run workflow** (tombol hijau).

### 5. Tunggu
Proses sekitar 3 sampai 5 menit. Kalau sudah ada tanda centang hijau, berarti berhasil.

### 6. Unduh APK
1. Buka tab **Code** lalu ketuk **Releases** di sebelah kanan (di HP: gulir ke bawah).
2. Pilih rilis paling atas, lalu unduh `aplikasi.apk`.
3. Buka file itu di HP. Kalau diminta, izinkan **pasang dari sumber tidak dikenal**.

Selesai. Aplikasi kamu sudah terpasang.

## Kalau gagal

| Masalah | Penyebab dan solusi |
|---|---|
| Galat "Alamat website harus diawali https://" | Isi alamat dengan `https://`. Alamat `http://` tidak diterima. |
| Galat "ID paket harus huruf kecil..." | Pakai huruf kecil dan titik, misalnya `com.namamu.app`. Tiap bagian diawali huruf. |
| Galat "Resource not accessible by integration" | Buka **Settings → Actions → General → Workflow permissions**, pilih **Read and write permissions**, **Save**, lalu jalankan ulang. |
| Tombol **Run workflow** tidak ada | Pastikan file ada di `.github/workflows/apk.yml` dan sudah di-commit ke cabang utama. |
| Build merah (gagal) | Buka run yang gagal, ketuk langkah yang bertanda silang merah, lalu baca beberapa baris terakhirnya. |

## Batasan

- Ini APK **debug**: bisa dipasang di HP sendiri, tapi belum siap untuk Play Store.
- Aplikasi hanya menampilkan website, jadi tidak jalan tanpa internet.
- Website tetap harus bisa dibuka normal di browser HP.

## Cara kerja singkat

GitHub menyiapkan komputer sementara, memasang Node.js dan Java, membuat proyek Android dengan [Capacitor](https://capacitorjs.com) yang menunjuk ke alamat websitemu, membangunnya menjadi `.apk`, lalu menaruhnya di **Releases**.
