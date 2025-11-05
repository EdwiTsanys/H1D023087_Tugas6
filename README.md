# Proses Passing Data dari Form menuju Tampilan

## Identitas
Nama: M Edwi Tsanystya Raihan
NIM : H1D023087
Shift A => F

## Penjelasan Proses

Dalam aplikasi ini, proses passing data dari form ke tampilan dilakukan melalui beberapa tahap:

1. **Pengumpulan Data di Form (`form_data.dart`)**
   - Data diinput melalui 3 TextField:
     - Nama Mahasiswa menggunakan `_namaMhsController`
     - NIM menggunakan `_nimController`
     - Tahun Lahir menggunakan `_tahunLahirController`
   - Setiap TextField memiliki controller untuk mengelola input data

2. **Proses Pengiriman Data**
   - Ketika tombol "Simpan" ditekan, data dari controller diambil:
     ```dart
     String namaMhs = _namaMhsController.text;
     String nim = _nimController.text;
     int harga = int.parse(_tahunLahirController.text);
     ```
   - Data dikirim menggunakan `Navigator.push()` dengan membuat instance baru dari `DataMahasiswa`
   - Data dikirim sebagai parameter konstruktor:
     ```dart
     Navigator.of(context).push(
       MaterialPageRoute(
         builder: (context) => DataMahasiswa(
           namaMhs: namaMhs,
           nim: nim,
           tahunLahir: harga,
         ),
       ),
     );
     ```

3. **Penerimaan Data di Tampilan (`tampil_data.dart`)**
   - Class `DataMahasiswa` menerima data melalui konstruktor:
     ```dart
     const DataMahasiswa({
       Key? key,
       required this.namaMhs,
       required this.nim,
       required this.tahunLahir,
     }) : super(key: key);
     ```
   - Data yang diterima disimpan dalam variabel final:
     - `final String namaMhs`
     - `final String nim`
     - `final int tahunLahir`

4. **Menampilkan Data**
   - Data yang diterima ditampilkan menggunakan widget Text
   - Umur dihitung otomatis dengan mengurangkan tahun lahir dari tahun sekarang (2025)
   - Format tampilan:
     ```dart
     Text("Nama saya $namaMhs, NIM $nim, dan umur saya adalah ${2025 - tahunLahir} tahun.")
     ```

## Keuntungan Metode Ini

1. **Type Safety**: Penggunaan parameter dengan tipe data yang spesifik memastikan data yang dikirim sesuai dengan yang diharapkan
2. **Clean Code**: Penggunaan constructor dengan named parameters membuat code lebih mudah dibaca dan dipahami
3. **Maintainable**: Struktur yang terorganisir memudahkan dalam maintenance dan pengembangan selanjutnya
