# Mendeteksi Percobaan Login SSH Gagal Menggunakan Fail2ban

Kategori: Cybersecurity / Network Security

## Fokus artikel:
Menjelaskan bagaimana Fail2ban dapat mendeteksi percobaan login SSH yang gagal berulang kali dan memberikan tindakan otomatis berupa pemblokiran sementara terhadap alamat IP yang dianggap mencurigakan.

## Poin yang akan dibahas
### Masalah
SSH merupakan salah satu layanan yang sering digunakan untuk mengakses server dari jarak jauh.
Percobaan login dengan kredensial yang salah secara berulang dapat menjadi indikasi aktivitas mencurigakan.
Fail2ban
Tools open-source untuk membantu mencegah percobaan login berulang.
Membaca log layanan tertentu, mendeteksi pola kegagalan, kemudian menjalankan tindakan seperti pemblokiran IP.

Alur kerja

Login SSH gagal
       ↓
   Log tercatat
       ↓
   Fail2ban membaca log
       ↓
Batas percobaan tercapai
       ↓
    IP diblokir
## Praktik
Ubuntu Server
SSH
Fail2ban
Membuat konfigurasi jail SSH
Menguji beberapa percobaan login gagal
Memeriksa status IP yang diblokir
Hasil yang diharapkan
Fail2ban mendeteksi kegagalan login.
IP penguji masuk daftar banned setelah melewati batas percobaan.
Status tersebut dapat ditampilkan melalui command line sebagai bukti praktik.
