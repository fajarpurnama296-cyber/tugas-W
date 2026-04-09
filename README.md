# GEH KOPI - Website Pemesanan Kopi Modern

Selamat datang ke website **GEH KOPI** - platform pemesanan kopi modern dengan desain premium dan fitur-fitur canggih.

## 📋 Daftar Isi

- [Fitur Utama](#fitur-utama)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Struktur Folder](#struktur-folder)
- [Cara Menggunakan](#cara-menggunakan)
- [Dokumentasi Fitur](#dokumentasi-fitur)
- [Desain & Warna](#desain--warna)

## 🎯 Fitur Utama

### 1. **Hero Section**
- Video sinematik latar belakang dengan slow motion
- Overlay gradient yang elegan
- CTA button dengan efek glow
- Animasi fade-in yang smooth

### 2. **Menu Gallery**
- Galeri foto menu yang estetik dengan high-definition images
- Kategori: Espresso, Seduh Manual, Mocktail, Camilan
- Filter menu berdasarkan kategori
- Hover effects dengan zoom dan shadow
- Detail produk dalam modal yang comprehensive

### 3. **Sistem Pemesanan**
- **Dine-In**: Pesan dari meja via QR Code
- **Pick-Up**: Pesan dari rumah, ambil nanti
- **WhatsApp**: Hubungi untuk pemesanan khusus
- Keranjang belanja side-bar transparan
- Live cart updates dengan calculator harga
- Sistem diskon otomatis berdasarkan poin

### 4. **Pengatur Kopi (Customizer)**
- Pilihan jenis susu: Regular, Oat, Almond, Kedelai
- Tingkat kemanisan: Kurang, Normal, Lebih
- Tambahan shot espresso: 0, +1, +2

### 5. **Status Antrian Real-Time**
- Cek status pesanan dengan nomor order
- Notifikasi visual untuk berbagai status
- Timeline progress pesanan

### 6. **GEH Rewards Program**
- Sistem poin otomatis per pembelian
- Tier membership: Baru, Silver, Gold
- Penawaran eksklusif yang dapat ditukar
- Riwayat poin dan benefits

### 7. **Payment Gateway**
- QRIS
- GoPay
- Dana
- Kartu Kredit
- Transfer Bank

### 8. **Dark Mode Toggle**
- Tema dasar Matte Black (#121212)
- Mode terang alternatif untuk kenyamanan
- Persistent preference dengan localStorage

## 🛠️ Teknologi yang Digunakan

- **HTML5**: Semantic markup yang modern
- **CSS3**: 
  - CSS Variables untuk theme management
  - Flexbox & CSS Grid untuk responsive design
  - Animations dan Transitions yang smooth
  - Gradient backgrounds yang elegan
- **JavaScript (Vanilla)**:
  - DOM manipulation
  - Event listeners
  - LocalStorage untuk preferences
  - Dynamic content rendering

## 📁 Struktur Folder

```
Cafe2/
│
├── index.html                 # File HTML utama
├── css/
│   └── style.css             # Semua styling (1000+ lines)
├── js/
│   └── script.js             # Semua interaktivitas & logic
├── assets/
│   ├── images/               # Folder untuk gambar menu
│   └── videos/               # Folder untuk video hero
└── README.md                 # Dokumentasi ini
```

## 🚀 Cara Menggunakan

### 1. Setup Awal
```bash
# Copy seluruh folder ke htdocs
cp -r Cafe2 /xampp/htdocs/

# Akses melalui browser
http://localhost/Cafe2/
```

### 2. Menambah Menu Item
Edit file `js/script.js` dan tambahkan item ke array `menuData`:

```javascript
{
    id: 16,
    name: "Nama Produk",
    category: "espresso|manual|mocktail|snacks",
    description: "Deskripsi singkat",
    price: 30000,
    image: "path/to/image.jpg"
}
```

### 3. Mengubah Warna & Tema
Edit CSS variables di `css/style.css` (baris 1-30):

```css
:root {
    --color-primary: #121212;      /* Warna utama */
    --color-accent: #d4af37;       /* Warna aksen */
    /* ... */
}
```

### 4. Menambah Reward Items
Edit array `rewardsData` di `js/script.js`:

```javascript
{
    id: 5,
    name: "Reward Name",
    points: 500,
    icon: "fa-icon-name"
}
```

## 📚 Dokumentasi Fitur

### Cart System
- **Automatic Price Calculation**: Harga otomatis dihitung dengan quantity
- **Persistent Cart**: Keranjang tersimpan di browser session
- **Customization Tracking**: Setiap customisasi disimpan per item

### Rewards System
- **Automatic Points**: +1 poin per 10,000 Rp pembelian
- **Tiering System**:
  - 0-249 poin: Member Baru
  - 250-499 poin: Silver Member
  - 500+ poin: Gold Member
- **LocalStorage Persistence**: Data member tersimpan di browser

### Dark Mode
- **Default**: Dark mode (Matte Black)
- **Toggle**: Simpan preference di localStorage
- **CSS Variables**: Semua warna menggunakan variables untuk fleksibilitas

### Responsive Design
- **Desktop**: Full layout dengan sidebar cart
- **Tablet (768px)**: Grid adjustment dan simplified navigation
- **Mobile (480px)**: Single column layout, full-width cart

## 🎨 Desain & Warna

### Color Palette
```
Matte Black (Primary):      #121212
Charcoal Grey (Secondary):  #1e1e1e
Warm Gold (Accent):         #d4af37
Bronze (Accent Alt):        #b8860b
Light Grey (Background):    #f5f5f5
```

### Typography
```
Headers:    Playfair Display (Serif - Elegant)
Body Text:  Montserrat / Inter (Sans-serif - Clean)
```

### Spacing System
```
xs: 0.5rem   (8px)
sm: 1rem     (16px)
md: 1.5rem   (24px)
lg: 2rem     (32px)
xl: 3rem     (48px)
2xl: 4rem    (64px)
```

## ⚙️ Konfigurasi Penting

### WhatsApp Integration
Edit link WhatsApp di section Order Methods:
```html
<a href="https://wa.me/YOUR_NUMBER_HERE" ...>
```

### Contact Information
Update footer dengan informasi:
- Nomor telepon
- Email
- Jam operasional
- Social media links

### Payment Gateway
Edit data metode pembayaran di `script.js`:
```javascript
const paymentMethods = [
    'qris', 'gopay', 'dana', 'card', 'transfer'
];
```

## 🔧 Customization Tips

### Mengubah Font
```css
:root {
    --font-serif: 'Font Baru', serif;
    --font-sans: 'Font Baru', sans-serif;
}
```

### Mengubah Shadow Effects
```css
--shadow-glow: 0 0 20px rgba(212, 175, 55, 0.3);
--shadow-lg: 0 20px 40px rgba(0, 0, 0, 0.5);
```

### Menambah Animasi Custom
Tambahkan di `css/style.css`:
```css
@keyframes customAnimation {
    from { /* styles */ }
    to { /* styles */ }
}
```

## 📱 Browser Compatibility

✅ Chrome 90+
✅ Firefox 88+
✅ Safari 14+
✅ Edge 90+
✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🚀 Performance Tips

1. **Optimasi Gambar**: Gunakan format WebP atau JPEG terkompresi
2. **Lazy Loading**: Untuk menu dengan banyak item
3. **Minify Assets**: Minify CSS dan JS untuk production
4. **Cache Busting**: Tambahan version number pada assets

## 🐛 Troubleshooting

### Modal tidak muncul
- Pastikan `modalOverlay` ada di HTML
- Check console untuk error messages

### Harga tidak terhitung
- Verify struktur item di `cart` array
- Pastikan property `price` ada di menu item

### Dark mode tidak menyimpan
- Clear localStorage jika ada conflict
- Pastikan browser mendukung localStorage

## 📞 Support

Untuk bantuan pengembangan lebih lanjut:
- Review `js/script.js` untuk logic
- Review `css/style.css` untuk styling
- Check HTML comments untuk dokumentasi inline

## 📄 License

Website ini dibuat khusus untuk GEH KOPI. Semua hak cipta dilindungi.

---

**Dibuat dengan ❤️ untuk GEH KOPI**
Ritual Kopi, Gaya Modern.
