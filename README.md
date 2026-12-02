# Peta Desa Starter

Template peta desa berbahasa Indonesia. Pengunjung dapat memilih penanda atau nama tempat untuk melihat lokasinya. Semua titik awal merupakan contoh fiktif.

## Jalankan di komputer

Dari direktori proyek, jalankan `python3 -m http.server 8000`, lalu buka http://localhost:8000. Peta menggunakan Leaflet dan ubin OpenStreetMap melalui internet.

## Sesuaikan untuk desa sendiri

1. Ubah judul halaman, nama desa, dan keterangan di `index.html`.
2. Edit `data/tempat.geojson`. Setiap lokasi berupa Feature dengan geometri Point. Isi properti `nama` dan koordinat dalam urutan bujur, lintang (derajat desimal).
3. Muat ulang halaman. Peta menyesuaikan cakupan dengan lokasi yang ada.

## Terbitkan di GitHub Pages

Unggah isi direktori ini ke cabang main. Di Settings → Pages, pilih Deploy from a branch, lalu main dan /(root). Buka alamat situs yang ditampilkan GitHub setelah deployment selesai.

## Lisensi

Kode dan data contoh menggunakan lisensi MIT. Peta dasar berasal dari kontributor OpenStreetMap dan atribusinya ditampilkan pada peta.
