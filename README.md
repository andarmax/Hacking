# ANDARLAB

ANDARLAB adalah lab simulasi keamanan siber defensif yang berjalan sepenuhnya di browser. Proyek ini berupa satu berkas HTML tanpa proses build, dependensi, backend, atau layanan API wajib; dapat dipublikasikan sebagai situs statis GitHub Pages.

**Demo:** https://andarmax.github.io/Hacking/

## Isi repo

- `index.html` — aplikasi, stylesheet, data skenario, dan JavaScript dalam satu berkas.
- `README.md` — petunjuk penggunaan dan batasan keamanan.
- `LICENSE` — lisensi MIT.
- `.nojekyll` — menonaktifkan pemrosesan Jekyll di GitHub Pages.

## Kasus

| Kasus | Target simulasi | Topik investigasi | XP |
|---|---|---|---:|
| 01 — PT Nusantara Retail | `nusantara-retail.test` · `192.168.10.5` | Kebijakan password, phishing, port tak terdaftar, SQL injection, XSS, dan backup | 3000 |
| 02 — AndarShop | `andarshop.test` · `192.168.20.7` | Voucher palsu, phishing, credential takeover, IDOR, manipulasi harga, dan rate-limit | 3200 |
| 03 — AndarPay | `api.andarpay.test` · `192.168.30.9` | API/debug exposure, JWT, BOLA, dan SSRF | 3500 |

Setiap kasus memiliki briefing, berkas bukti virtual, delapan modul, Evidence Board, dan tantangan patch dengan batas waktu. Sertifikat/laporan tersedia setelah semua modul selesai. Seluruh target, akun, dan bukti dalam aplikasi bersifat fiktif.

## Menjalankan

Jalankan secara lokal dengan membuka `index.html`, atau clone repo:

```bash
git clone https://github.com/andarmax/Hacking.git
cd Hacking
```

Kemudian buka `index.html` di browser. Tidak ada instalasi atau build. Situs live tersedia di tautan demo di atas.

### Masuk

- **Akun demo:** `andarlab` / `Andar_TE18`
- **Akun lokal:** gunakan **Buat Akun**; kredensial dan progres disimpan di `localStorage` browser.
- **Tamu:** masukkan nama dan pilih **Main Sebagai Tamu**; progres hanya tersimpan selama sesi.

Akun lokal dan hash password berada di perangkat pengguna, dapat diubah atau dihapus lewat browser, dan bukan sistem autentikasi untuk data sensitif. Jangan gunakan password pribadi atau memakai akun ini di layanan lain. Reset menghapus progres untuk semua kasus pada akun aktif.

## Terminal simulasi

```text
help              Menampilkan perintah yang tersedia untuk kasus aktif
whoami            Menampilkan identitas sesi dan target simulasi
ls                Menampilkan berkas bukti virtual
cat <nama_file>   Membaca berkas bukti
scan              Menjalankan simulasi pemindaian bertahap
find flag         Menampilkan flag simulasi bila tersedia
fix <parameter>   Menerapkan patch yang diminta di Modul 08
certificate       Membuka laporan setelah kasus selesai
share             Membagikan progres atau hasil kasus
clear             Membersihkan output terminal
```

Riwayat perintah tersedia dengan tombol panah atas/bawah, autocomplete dengan `Tab`, dan pintasan sentuh tersedia di bawah terminal. Pemindaian dan patch hanya simulasi lokal; aplikasi tidak menghubungi target jaringan. Tombol berbagi WhatsApp membuka layanan eksternal hanya setelah dipilih.

## Privasi dan batasan

Semua progres, akun lokal, dan preferensi audio disimpan di `localStorage` dan tidak disinkronkan atau dikirim ke server oleh aplikasi. Pengguna dapat menghapus data situs melalui pengaturan browser. Hash lokal tidak mencegah pemilik perangkat mengubah data simpanan.

ANDARLAB adalah materi edukasi defensif, bukan alat untuk menguji sistem nyata. Pengujian sistem hanya boleh dilakukan dengan izin tertulis. Lisensi proyek: MIT (`LICENSE`).

**Pemeliharaan:** JavaScript inline diizinkan melalui hash CSP pada `index.html`. Jika isi blok `<script>` diubah, hash `script-src` di meta CSP harus dihitung ulang agar aplikasi tetap berjalan.
