# Dokumentasi Integrasi Midtrans Payment Gateway (Laravel)

Dokumentasi ini menjelaskan cara mengintegrasikan **Midtrans Payment Gateway** ke dalam aplikasi **Laravel** menggunakan **Midtrans Snap**, termasuk proses pembayaran, webhook, dan best practice keamanan.

---

## 📌 Gambaran Umum

Integrasi Midtrans menggunakan alur berikut:

1. Backend membuat **Snap Token**
2. Frontend memanggil `snap.pay()`
3. User menyelesaikan pembayaran
4. Midtrans mengirim **Payment Notification (Webhook)**
5. Backend memverifikasi dan memperbarui status pembayaran

> **Catatan penting:** Status pembayaran **tidak boleh ditentukan dari frontend**, tetapi dari **webhook Midtrans**.

---

## 🛠️ Persiapan

### Akun Midtrans
- Daftar di https://midtrans.com
- Gunakan **Sandbox** untuk development
- Aktifkan **Snap**

---

## 🔐 Konfigurasi Environment

Tambahkan konfigurasi Midtrans pada file `.env`:

```env
MIDTRANS_SERVER_KEY=SB-Mid-server-xxxx
MIDTRANS_CLIENT_KEY=SB-Mid-client-xxxx
MIDTRANS_IS_PRODUCTION=false
```
---
## Tambahkan ke config/services.php:
Server Key tidak boleh disimpan di frontend atau GitHub:
```
'midtrans' => [
    'server_key' => env('MIDTRANS_SERVER_KEY'),
    'client_key' => env('MIDTRANS_CLIENT_KEY'),
    'is_production' => env('MIDTRANS_IS_PRODUCTION', false),
],
```
---
## Generate Snap Token (Backend)
Snap Token digunakan untuk memunculkan popup pembayaran di frontend.
```
\Midtrans\Config::$serverKey = config('services.midtrans.server_key');
\Midtrans\Config::$isProduction = false;
\Midtrans\Config::$isSanitized = true;
\Midtrans\Config::$is3ds = true;

$params = [
    'transaction_details' => [
        'order_id' => $orderId,
        'gross_amount' => $amount,
    ],
    'customer_details' => [
        'first_name' => $user->name,
        'email' => $user->email,
    ],
];

$snapToken = \Midtrans\Snap::getSnapToken($params);
```
---
## Integrasi Snap di Frontend
Tambahkan script Snap:
```
<script src="https://app.sandbox.midtrans.com/snap/snap.js"
        data-client-key="{{ config('services.midtrans.client_key') }}">
</script>
```
Panggil Snap:
```
snap.pay(SNAP_TOKEN, {
    onSuccess: function(result) {
        console.log('Success', result);
    },
    onPending: function(result) {
        console.log('Pending', result);
    },
    onError: function(result) {
        console.log('Error', result);
    }
});
```
---
## Best Practice Integrasi Midtrans

✅ Webhook sebagai sumber kebenaran

❌ Jangan update status dari JavaScript

❌ Jangan simpan Server Key di frontend

✅ Gunakan DB::transaction()

✅ Pastikan order_id unik

✅ Webhook harus idempotent

## Referensi

https://docs.midtrans.com

https://dashboard.midtrans.com

## Author

Syahdan Mutahariq

Dokumentasi ini dibuat sebagai materi dan referensi integrasi Midtrans Payment Gateway di Laravel.

---





