# drama-animasi-aset

Pustaka aset untuk skill **drama-animasi-youtube**: sprite tokoh, latar dan gambar adegan.
Repositori ini private. Jangan dijadikan publik, karena isinya karya gambar milik pemilik channel.

- `karakter/`: sprite tokoh (PNG), `pemeran.json` (daftar tokoh), `indeks_strip.json` (nama lama → frame strip), `_pratinjau.jpg`
- `latar/`: latar 1080×1920 dan `latar.json` (garis horizon tiap latar)
- `adegan/`: gambar adegan utuh

Cara pakai di sesi Claude: sambungkan repo ini, `git clone --depth 1`, lalu arahkan
`sprites_dir` di JSON adegan ke folder `karakter/` hasil clone.
Sprite baru dari pengguna diproses dulu (lihat skill), lalu di-commit dan di-push ke sini.
