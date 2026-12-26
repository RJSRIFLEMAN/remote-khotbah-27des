# Remote Khotbah 27 Desember
1. Unggah isi folder ini ke satu repo GitHub.
2. Vercel > Add New Project > pilih repo > Root Directory: `layar` > Framework: Other > Deploy.
3. Ulangi sekali lagi dengan Root Directory: `remote`.
4. Buka URL layar di laptop proyektor dan URL remote di HP. Keduanya tersambung otomatis tanpa kode.

Tidak perlu environment variable. Sinkronisasi memakai broker MQTT publik `broker.emqx.io` dan kanal tetap yang sama di kedua halaman. Karena kanal dan kode sumber bersifat publik, siapa pun yang mengetahui URL dapat mengendalikan layar; jangan gunakan untuk tayangan privat.

Kedua halaman akan mencoba menyambung kembali otomatis saat koneksi internet pulih, tetapi browser harus tetap terbuka dan perangkat harus memiliki internet. Ini tidak menjamin koneksi saat browser ditutup atau perangkat offline.

Tombol di layar: panah = pindah slide, B = gelap, F = layar penuh, H = sembunyikan panel status.
