# BelajarSerialization

Demo Java Maven untuk Serialization menggunakan GSON.

## Isi proyek

- `src/main/java/Makanan.java`: kelas contoh dengan nama dan asal makanan
- `src/main/java/Main.java`: mengubah objek `Makanan` menjadi teks JSON, lalu mengubahnya kembali menjadi objek
- `pom.xml`: pengaturan Maven dengan Gson 2.8.5

## Kebutuhan

- JDK 8 atau lebih baru
- Maven 3
- Koneksi internet saat pertama kali dijalankan, untuk mengunduh Gson

## Cara menjalankan

1. Unduh repo ini:

   ```bash
   git clone https://github.com/adammb86/BelajarSerialization.git
   cd BelajarSerialization
   ```

2. Buka `pom.xml`, lalu hapus blok `<configuration>...</configuration>` di bawah `<version>`. Letaknya tidak dikenali Maven, sehingga proyek ditolak dengan pesan "Unrecognised tag: 'configuration'".
3. Jalankan:

   ```bash
   mvn compile exec:java -Dexec.mainClass=Main
   ```

Hasil yang diharapkan dari kodenya:

```
{"namaMakanan":"Puyung Hai","asalMakanan":"China"}
Puyung Hai
China
```
