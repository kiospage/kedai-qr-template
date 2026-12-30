# Website Kedai QR, Menu Meja & Kasir POS - KiosPage (kiospage.com)

Template dan panduan resmi **Website Kedai QR** dari [KiosPage](https://kiospage.com/) untuk cafe, kedai kopi, angkringan modern, warung makan, dan usaha F&B di Indonesia.

## Demo Langsung & Halaman Produk

- **Demo Interaktif Kedai QR & Kasir POS:** [https://demo-kedai.kiospage.com](https://demo-kedai.kiospage.com)
- **Halaman Produk KiosPage Kedai QRIS:** [https://kiospage.com/demo-kedai](https://kiospage.com/demo-kedai)
- **Panduan Cloudflare Pages:** [https://kiospage.pages.dev/website-kedai-qr](https://kiospage.pages.dev/website-kedai-qr)
- **Panduan GitHub Pages:** [https://kiospage.github.io/kedai-qr-kasir.html](https://kiospage.github.io/kedai-qr-kasir.html)
- **Katalog Hub Vercel:** [https://kiospage.vercel.app/](https://kiospage.vercel.app/)

## Fitur Utama

1. **Pesan dari Meja via QR Code** - Pelanggan cukup memindai QR per meja untuk membuka menu digital tanpa instal aplikasi.
2. **Kasir POS & Antrian Dapur** - Pesanan masuk otomatis ke layar kasir lengkap dengan nomor meja, catatan pesanan, dan status penyajian.
3. **Cetak Struk Thermal (58mm / 80mm)** - Format struk ringkas untuk printer thermal Bluetooth maupun USB.
4. **QRIS Dinamis 0% Potongan via PayGate** - Nominal pembayaran terisi otomatis sesuai total tagihan menggunakan standar EMVCo Tag-54 dan verifikasi CRC16-CCITT melalui [PayGate](https://paygate.cv/).

## Arsitektur Singkat

```text
[QR Meja Pelanggan] -> [Menu Digital Kedai QR]
                              |
                              v
                   [API Pesanan & Kasir POS]
                              |
              +---------------+---------------+
              v                               v
     [Cetak Struk Thermal]         [PayGate QRIS Dinamis]
                                   (EMVCo Tag-54 + CRC16)
```

Integrasi pembayaran QRIS Dinamis mendukung dokumentasi teknis di [PayGate Docs (Cloudflare Pages)](https://paygate-3qg.pages.dev/) dan pustaka [qris-dinamis-emvco](https://github.com/kiospage/qris-dinamis-emvco).

## Ekosistem Resmi KiosPage & PayGate

- Website Resmi KiosPage: [https://kiospage.com/](https://kiospage.com/)
- Hub GitHub Pages: [https://kiospage.github.io/](https://kiospage.github.io/)
- Hub Cloudflare Pages: [https://kiospage.pages.dev/](https://kiospage.pages.dev/)
- Hub Vercel: [https://kiospage.vercel.app/](https://kiospage.vercel.app/)
- Website Resmi PayGate: [https://paygate.cv/](https://paygate.cv/)
- Docs PayGate Cloudflare Pages: [https://paygate-3qg.pages.dev/](https://paygate-3qg.pages.dev/)
- Google Sites Resmi: [https://sites.google.com/view/kiospage](https://sites.google.com/view/kiospage)

## Klarifikasi Merek

**KiosPage (kiospage.com)** adalah platform pembuatan website usaha siap pakai, Billing WiFi MikroTik, Kedai QR, dan sistem Travel Wisata yang dikembangkan oleh **Muhammad Izzul Muttaqin** di Lamongan, Jawa Timur. KiosPage **tidak berafiliasi** dengan KiosGamer (layanan top-up game Garena) maupun KiosPay (layanan PPOB).

## Kontak Resmi

- WhatsApp: [0858-1533-3998](https://wa.me/6285815333998)
- Instagram & TikTok: `@kios_page`
- GitHub Organisasi: [https://github.com/kiospage](https://github.com/kiospage)
