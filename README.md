# Online Shop Pak Haji — Catatan Proyek (README)

Dokumen ringkas untuk mengingat struktur, fitur, dan cara pakai proyek web statis ini.

## 1) Struktur Folder (disarankan)

> Catatan: Saat ini file HTML sudah **mandiri** (inline CSS/JS). Nanti kalau mau dirapikan, pindahkan script/style ke `assets/app.js` dan `assets/app.css`.
/ (root web)
├── index.html
> 
├── profile.html

├── orders.html

├── checkout.html

├── login.html

├── register.html

├── product_add.html

├── product_list.html

├── privacy.html

├── terms.html

├── image/

│ ├── poster.png

│ ├── blander.jpg

│ ├── sajadah.jpg

│ ├── mukena.jpg

│ └── profile.png

└── assets/ (opsional jika mau pisah CSS/JS nanti)

├── app.css

└── app.js

---

## 2) Halaman & Peran
- **`index.html`**: Beranda, grid produk dinamis dari `localStorage`, ikon melayang, cart (offcanvas), search highlight.
- **`product_add.html`**: Form tambah produk (draft/publish) → simpan ke `localStorage`.
- **`product_list.html`**: Menampilkan semua produk yang tersimpan (filter/sort dasar).
- **`profile.html`**: Profil user (demo): ganti avatar (disimpan dataURL), edit profil, alamat (CRUD), ubah sandi (demo).
- **`orders.html`**: Daftar pesanan (demo/placeholder bila belum kamu isi).
- **`checkout.html`**: Checkout (gunakan alamat utama dari profil).
- **`login.html` / `register.html`**: Autentikasi (demo/placeholder).
- **`privacy.html`**: Kebijakan Privasi (lengkap, dengan TOC).
- **`terms.html`**: Syarat & Ketentuan (lengkap, dengan TOC).

Semua navbar sudah konsisten + **tombol keranjang (cart)** muncul di desktop dan **di mobile berada di sebelah tombol burger**, buka **offcanvas** yang sama.

---

## 3) Data Lokal (LocalStorage)
### Kunci yang digunakan
- **`products_data`**: Array produk.
- **`cart_items`**: Array item keranjang.
- **`profile_data`**: Objek profil { name, email, phone, address }.
- **`profile_avatar_dataurl`**: Foto profil (base64).
- **`addresses_data`**: Array alamat { label, recipient, phone, postcode, full, city, primary }.
- **`user_password`**: **DEMO** sandi (jangan pakai produksi).
- **`user_password_last_change`**: timestamp perubahan sandi (demo).
- **`global_search_query`**: Query pencarian cepat dari navbar.

### Bentuk data produk (contoh)
```json
{
  "id": "PROD-20251028-142530",
  "created_at": "2025-10-28T07:25:30.123Z",
  "name": "Sajadah Premium Max Comfort",
  "category": "Perlengkapan Ibadah",
  "sku": "SJDH-PRE-001",
  "price": 149000,
  "discount": 10,
  "stock": 100,
  "desc": "Deskripsi lengkap...",
  "status": "PUBLISHED",        // atau "DRAFT"
  "weight": 500,
  "condition": "new",           // atau "used"
  "dimension": { "len": 30, "wid": 20, "hei": 5 },
  "images": ["data:image/..."], // dataURL upload
  "variants": [
    { "color": "Hitam", "size": "M", "priceDiff": 0, "stock": 20 }
  ],
  "tags": ["premium", "lembut"],
  "slug": "sajadah-premium-max-comfort",
  "meta": "Ringkasan singkat untuk SEO"
}

## 4) Keranjang (Cart)
    1. Disimpan di localStorage → kunci cart_items.
    2. Offcanvas cart tersedia di semua halaman utama.
    3. Fungsi umum (sudah ada di halaman):
        - addToCart({id,name,price,img}, qty)
        - buyNow(item, qty) → tambah dan pindah ke checkout.html
        - changeQty(index, delta), removeItem(index), clearCart()
        - updateCartBadge(), renderCart()
Pastikan tombol “Tambah ke Keranjang” punya atribut data:
data-id, data-name, data-price, data-img (opsional), data-qty (opsional).

## 5) Cara Menjalankan
    Karena ini static site, cukup buka file index.html di browser.
    Supaya cross-origin aman untuk gambar & file:
        1. Jalankan server statis lokal, contoh:
            - Node: npx serve . atau npx http-server .
            - Python 3: python -m http.server 8080
        2. Deploy ke Netlify, Vercel, GitHub Pages, atau hosting biasa (unggah semua file).

## 6) Menambah Produk Cepat
        1. Buka product_add.html.
        2. Isi form (Nama, Kategori, Harga, Stok, dll).
        3. Upload gambar (foto pertama = foto utama).
        4. Klik Publish (atau Simpan Draft).
    Kembali ke index.html → bagian “Produk Unggulan” akan terisi otomatis.

## 7) Kustomisasi Cepat
        1. Gambar hero: ganti image/poster.png.
        2. Warna brand: ubah CSS variabel --brand di tiap file.
        3. Promo ribbon: edit baris teks promo di bagian paling atas index.html.
        4. Badge/Testimoni: ada di section terkait, tinggal edit teks/icon.

## 8) Keamanan (Catatan)
    Proyek ini demo / client-side only:
        1. Password disimpan di localStorage → jangan untuk produksi.
        2. Upload gambar tersimpan sebagai dataURL di localStorage → bisa besar.
        3. Untuk produksi, pindahkan ke backend (API) + database, serta storage (S3/Cloud/Server).

## 9) Rencana Upgrade (Opsional)
        1. Pisah JS/CSS ke assets/ agar rapi & caching lebih baik.
        2. Tambah pagination & filter di product_list.html.
        3. Tambah validasi slug unik dan edit produk.
        4. Integrasi payment gateway beneran (midtrans/xendit) — server-side.
        5. Migrasi data dari localStorage → API (CRUD produk, cart, orders).

## 10) Troubleshooting
        1. Produk tidak muncul di beranda
            Pastikan status = PUBLISHED dan ada item di products_data. Cek console devtools untuk error JSON.
        2. Badge keranjang tidak naik
            Panggil updateCartBadge() setelah addToCart, pastikan cart_items valid.
        3. Gambar tidak tampil

            Jika pakai file lokal, buka via server statis. Cek path image/....
