# Network Forwarder

Bahasa: [Bahasa Indonesia](#bahasa-indonesia) | [English](#english)

## Bahasa Indonesia

Network Forwarder adalah aplikasi Windows untuk meneruskan data antara
perangkat serial dan koneksi jaringan. Aplikasi menyediakan pengaturan port
serial dan socket TCP, serta menampilkan data yang dikirim dan diterima dalam
format hex.

### Persyaratan

- Windows x64.
- [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0).
- Perangkat serial yang terhubung, driver yang sesuai, dan port COM yang
  tersedia jika menggunakan koneksi serial.
- Koneksi jaringan jika menggunakan TCP.

### Memulai

1. Pastikan berkas aplikasi berada dalam folder yang sama. Jangan memindahkan
   `ngrok.exe` jika ingin menggunakan fitur ngrok.
2. Jalankan `Network Forwarder.exe`.
3. Pilih tab **SERIAL** atau **TCP** sesuai jenis koneksi yang akan digunakan.
4. Atur parameter koneksi, lalu tekan **Start** untuk memulai.
5. Amati data TX (transmit/kirim) dan RX (receive/terima) serta log di bagian
   bawah jendela. Tekan **Stop** untuk menghentikan koneksi. Tombol **Clear**
   menghapus tampilan log.

### Pengaturan Serial

Pada tab **SERIAL**, pilih port serial dan sesuaikan parameter dengan
perangkat:

- Baud rate
- Parity
- Data Bits
- Stop Bits
- HandShake

Pastikan nilai-nilai tersebut sama dengan konfigurasi perangkat serial.

### Pengaturan Socket

Bagian **Source → Destination** menyediakan pilihan **Server** atau **Client**
dan pengaturan IP Address serta Port. Pilih peran socket sesuai kebutuhan:

- **Server** menunggu koneksi masuk pada alamat dan port yang dikonfigurasi.
- **Client** menghubungkan aplikasi ke alamat dan port server tujuan.

Alamat **Local IP** menunjukkan alamat jaringan lokal yang tersedia. Untuk
koneksi antarperangkat, gunakan alamat yang dapat dijangkau dari jaringan
perangkat tujuan; `127.0.0.1` hanya menunjuk ke komputer ini sendiri. Pastikan
firewall mengizinkan koneksi pada port yang digunakan.

### Ngrok

Opsi **Use Ngrok** memerlukan authtoken ngrok. Authtoken menghubungkan aplikasi
ngrok di komputer ini ke akun ngrok Anda.

ngrok adalah layanan tunneling yang menyediakan jalur dari internet ke layanan
di komputer lokal melalui endpoint publik, tanpa perlu mengatur port forwarding
secara manual. Di Network Forwarder, ngrok membantu perangkat di luar jaringan
lokal terhubung ke socket aplikasi. Karena endpoint dapat diakses dari
internet, bagikan hanya kepada pihak yang dipercaya.

#### Menggunakan ngrok

1. Centang **Use Ngrok** di aplikasi.
2. Jika authtoken belum tersedia, aplikasi akan menampilkan inputbox. Masukkan
   authtoken Anda untuk melanjutkan.

#### Mendapatkan authtoken

1. Buat akun atau masuk ke [dashboard ngrok](https://dashboard.ngrok.com/).
2. Buka halaman [Your Authtoken](https://dashboard.ngrok.com/get-started/your-authtoken).
3. Salin authtoken yang ditampilkan. Jika diminta, selesaikan verifikasi akun.

Jaga kerahasiaan authtoken: jangan membagikan atau menaruhnya di README. Jika
token terungkap, cabut atau buat ulang melalui dashboard ngrok.
Lihat [panduan resmi ngrok](https://ngrok.com/docs/getting-started/).

### Troubleshooting

- **Port COM tidak muncul:** periksa kabel, daya perangkat, driver, dan
  ketersediaan port COM di Windows.
- **Tidak ada data:** periksa baud rate dan parameter serial, lalu pastikan
  perangkat tujuan aktif dan konfigurasi socket/IP/port benar.
- **Koneksi jaringan gagal:** pastikan server berjalan, alamat dan port benar,
  perangkat berada pada jaringan yang dapat saling menjangkau, dan firewall
  tidak memblokir koneksi.
- **Aplikasi tidak berjalan:** pastikan .NET 8 Desktop Runtime sudah terpasang.

> Catatan: README ini mendokumentasikan paket aplikasi yang tersedia. Source
> code project tidak disertakan dalam folder distribusi ini.

## English

Network Forwarder is a Windows application for forwarding data between serial
devices and network connections. It provides serial-port and TCP socket
settings, and displays transmitted and received data in hexadecimal format.

### Requirements

- Windows x64.
- [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0).
- A connected serial device, the appropriate driver, and an available COM port
  when using a serial connection.
- A network connection when using TCP.

### Getting Started

1. Keep the application files together in the same folder. Do not move
   `ngrok.exe` if you want to use the ngrok feature.
2. Run `Network Forwarder.exe`.
3. Select the **SERIAL** or **TCP** tab for the connection type you want to use.
4. Configure the connection, then click **Start**.
5. Monitor TX (transmitted) and RX (received) data and the log at the bottom of
   the window. Click **Stop** to end the connection. **Clear** clears the log.

### Serial Settings

On the **SERIAL** tab, select a serial port and match these settings to your
device:

- Baud rate
- Parity
- Data Bits
- Stop Bits
- HandShake

Make sure these values match the serial device configuration.

### Socket Settings

The **Source → Destination** section provides **Server** and **Client** modes,
as well as IP Address and Port settings. Choose the socket role as needed:

- **Server** listens for incoming connections on the configured address and
  port.
- **Client** connects the application to the specified server address and port.

**Local IP** shows the available local network address. For connections between
devices, use an address reachable from the destination device's network;
`127.0.0.1` refers only to this computer. Make sure the firewall allows
connections on the port in use.

### Ngrok

The **Use Ngrok** option requires an ngrok authtoken. The authtoken links the
ngrok application on this computer to your ngrok account.

ngrok is a tunneling service that provides a path from the internet to a service
running on a local computer through a public endpoint, without manually
configuring port forwarding. In Network Forwarder, ngrok helps devices outside
the local network connect to the application's socket. Since the endpoint is
internet-accessible, share it only with trusted parties.

#### Using ngrok

1. Check **Use Ngrok** in the application.
2. If no authtoken is available, the application displays an input box. Enter
   your authtoken to continue.

#### Getting an authtoken

1. Create an account or sign in at the [ngrok dashboard](https://dashboard.ngrok.com/).
2. Open the [Your Authtoken](https://dashboard.ngrok.com/get-started/your-authtoken)
   page.
3. Copy the displayed authtoken. Complete account verification if prompted.

Keep your authtoken secret: do not share it or put it in the README. If it is
exposed, revoke or regenerate it through the ngrok dashboard.
See the [official ngrok getting-started guide](https://ngrok.com/docs/getting-started/).

### Troubleshooting

- **COM port not listed:** check the cable, device power, driver, and COM port
  availability in Windows.
- **No data:** check the baud rate and serial settings, then make sure the
  destination device is active and the socket/IP/port settings are correct.
- **Network connection fails:** make sure the server is running, the address
  and port are correct, the devices can reach each other over the network, and
  the firewall is not blocking the connection.
- **Application does not start:** make sure the .NET 8 Desktop Runtime is
  installed.

> Note: This README documents the available application distribution. The
> project source code is not included in this distribution folder.
