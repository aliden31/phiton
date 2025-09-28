# Anugerrah ERP Web App

A FastAPI-based ERP prototype covering accounting, point of sales (POS), inventory, purchasing, finance, and reporting workflows. The UI uses Vue (via CDN) and Pico.css for desktop & mobile friendly pages.

## Fitur Utama

- **Dashboard Owner**: ringkasan penjualan, pembelian, laba kotor estimasi, grafik cashflow real-time, dan notifikasi stok kritis.
- **Point of Sales (POS)**: pencarian produk, multi pembayaran (cash/transfer/e-wallet/kartu), parkir transaksi, cetak struk, serta retur.
- **Manajemen Produk & Stok**: CRUD produk, multi gudang, transfer stok, riwayat mutasi, dan metode HPP FIFO/Rata-rata.
- **Pembelian (PR → PO → GRN → Invoice → Hutang)**: supplier management, landing cost allocation, jurnal otomatis.
- **Penjualan (Quotation → SO → DO → Invoice → Piutang)**: pipeline board, laporan penjualan & aging AR, import Excel otomatis pembentukan jurnal.
- **Kas & Bank**: pencatatan kas/bank, petty cash, rekonsiliasi bank otomatis.
- **Akuntansi**: jurnal otomatis, jurnal manual, buku besar, template COA PSAK siap impor, laporan keuangan dan grafik arus kas.
- **Import Excel**: mapping kolom fleksibel untuk Shopee/Tokopedia/TikTok/Offline, validator order_no/datetime/numeric, auto generate Sales Order & jurnal.

## Struktur Proyek

```
app/
  main.py                # FastAPI entrypoint & route mounting
  models/                # SQLModel ORM entities (core, sales, purchases, POS, accounting, finance)
  services/              # Domain logic (inventory, POS, sales, purchases, finance, dashboard, import)
  routers/               # REST API endpoints per modul
  schemas/               # Pydantic request/response models
  templates/             # Vue + Pico templates (dashboard, POS, sales, purchases, finance, accounting, import)
  static/                # CSS/JS assets + Excel template
  seed/                  # Initial data (COA PSAK, sample produk, gudang, user)
  utils/                 # DB events (timestamp auto update)
requirements.txt         # Python dependencies
README.md
```

## Persiapan Lingkungan

1. **Buat virtualenv (opsional tapi disarankan)**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

2. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Jalankan aplikasi**

   ```bash
   uvicorn app.main:app --reload
   ```

4. **Akses antarmuka**

   Buka `http://localhost:8000` di browser.

## Data Awal

`app/seed/initial_data.py` akan otomatis jalan saat aplikasi start:

- Cabang & gudang default.
- Role & user contoh:
  - `owner` / `password`
  - `akuntan` / `password`
  - `kasir` / `password`
- Produk awal (kopi & gula), stok opening, COA PSAK standar, kas/bank, supplier contoh.

Database menggunakan SQLite (`app/data/erp.db`).

## API Penting

| Endpoint | Deskripsi |
| --- | --- |
| `GET /api/dashboard/overview` | Data dashboard owner (summary cards, cashflow, stok kritis). |
| `GET /api/pos/products` | Daftar produk + stok POS. |
| `POST /api/pos/checkout` | Selesaikan transaksi POS + jurnal otomatis. |
| `GET /api/inventory/movements` | Riwayat mutasi stok. |
| `POST /api/purchases/orders` | Buat dokumen pembelian. |
| `POST /api/purchases/orders/{id}/advance` | Pindah stage PR→PO→GRN→Invoice→Payable. |
| `GET /api/sales/orders` | Pipeline penjualan. |
| `POST /api/sales/orders/{id}/advance` | Perubahan stage quotation→invoice. |
| `GET /api/accounting/reports?period=YYYY-MM` | Laba-rugi, neraca, perubahan modal, grafik cashflow. |
| `POST /api/import/sales` | Upload Excel mapping untuk generate penjualan & jurnal. |

Dokumentasi manual dapat dilihat melalui OpenAPI schema di `http://localhost:8000/docs`.

## Import Penjualan Excel

1. Unduh template: `static/templates/sales_import_template.xlsx`.
2. Siapkan file dengan header yang dimapping ke field standar:
   - `transaction_date`, `channel`, `order_no`, `customer_name`, `sku`, `product_name`, `quantity`, `unit`, `unit_price`, `discount_amount`, `tax_amount`, `shipping_fee`, `other_fee`, `gross_total`, `net_total`, `payment_method`, `paid_status`, `note` (opsional).
3. Di halaman **Import Excel**, pilih channel, file, dan mapping kolom → submit.
4. Sistem akan melakukan validasi (format tanggal, angka, duplikat order_no) dan membuat Sales Order + jurnal otomatis (DR 12-000 / CR 41-000, dst).

## Pengujian Cepat

- Jalankan `uvicorn` lalu akses halaman-halaman modul.
- Gunakan POS untuk membuat transaksi ⇒ cek jurnal otomatis di modul Akuntansi.
- Tes pipeline Penjualan/Pembelian dengan advance stage ⇒ stok & jurnal ter-update.
- Import Excel sample ⇒ lihat batch hasil impor dan jurnal yang tercipta.

## Catatan

- File statis menggunakan CDN (Vue 3 + Chart.js + Pico.css). Tidak perlu build tooling.
- Pastikan direktori `app/data/` writable untuk SQLite.
- Untuk penggunaan produksi, tambahkan autentikasi & otorisasi lebih ketat (JWT/session) sesuai kebutuhan.
