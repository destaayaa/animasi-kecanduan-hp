# Animasi Voxel: Anak Kecanduan HP

Proyek Remotion 9:16 (1080x1920), 30 fps, durasi 90 detik. Menggunakan Remotion, `@remotion/three`, dan Three.js. Gambar karakter yang diberikan sudah disertakan di `public/karakter-voxel.png`.

## Cara menjalankan

1. Install Node.js versi LTS.
2. Ekstrak folder proyek.
3. Buka terminal di folder proyek, lalu jalankan:

```bash
npm install
npm run start
```

Studio akan menampilkan preview. Untuk render MP4:

```bash
npm run render
```

Hasil render tersimpan di `out/animasi-voxel-kecanduan-hp.mp4`.

## Penyesuaian
- Naskah dan durasi tiap adegan ada di `src/story.tsx`, pada array `scenes`.
- Resolusi, fps, dan durasi komposisi ada di `src/root.tsx`.
- Ganti gambar karakter dengan file PNG lain bernama `karakter-voxel.png` di folder `public` jika diperlukan.

Catatan: proyek ini adalah animatic 2.5D dengan lingkungan Three.js sederhana dan karakter PNG sebagai sprite, bukan rig karakter 3D yang bisa dianimasikan per-sendi. Struktur ini bisa dikembangkan dengan model GLB ber-rig untuk gerakan tubuh yang lebih realistis.
