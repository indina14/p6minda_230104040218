Laporan Praktikum 2: Layout dan Views di Android Studio
Nama File: p6minda_230104040218.md
Mata Kuliah: Mobile ProgrammingDosen Pengampu: Muhayat, M.IT 
Penulis : Indina Nor Azizah

# Deskripsi PraktikumPraktikum ini berfokus pada desain antarmuka aplikasi Android menggunakan berbagai jenis Layout dan Views dasar
# Mahasiswa mempelajari cara mengimplementasikan struktur UI yang responsif dan rapi menggunakan ConstraintLayout sebagai standar modern pengembangan aplikasi Android
#Tujuan Praktikum:Memahami penggunaan LinearLayout, RelativeLayout, FrameLayout, dan ConstraintLayout4.Mengimplementasikan views dasar seperti TextView, Button, ImageView, dan EditText5.Menerapkan fitur spesifik ConstraintLayout seperti Constraint, Margin, Guideline, Bias, dan Chain6.
# Alat dan BahanLaptop dengan instalasi Android Studio7.SDK minimal API 24 (Android 7.0 Nougat)8888.Project dasar: HelloWorldApp (lanjutan Praktikum 1)9.

 #Struktur Implementasi Kode1. Persiapan Activity BaruDibuat activity baru bernama LayoutPracticeActivity dengan file layout activity_layout_practice.xml10101010.
 Untuk menghubungkan dari halaman utama, ditambahkan sebuah tombol di MainActivity yang memicu Intent11111111:Kotlin// Logika perpindahan layar di MainActivity.kt
val btnOpen = findViewById<Button>(R.id.btnOpenLayoutPractice)
btnOpen.setOnClickListener {
    val intent = Intent(this, LayoutPracticeActivity::class.java)
    startActivity(intent)
}
2. Eksperimen Jenis LayoutBerikut adalah karakteristik layout yang dipelajari selama praktikum
12:LayoutKarakteristik UtamaContoh KasusLinearLayoutMenyusun elemen secara vertikal atau horizontal
13.Form login sederhana
14.RelativeLayoutElemen ditempatkan relatif terhadap elemen lain atau parent
15.Tombol di bawah teks
16.FrameLayoutMenumpuk elemen satu di atas lainnya (overlay)
17.Teks di atas gambar latar
18.ConstraintLayoutFleksibel dan responsif tanpa nested layout
19.Desain UI kompleks & dinamis
20. Fitur ConstraintLayout yang DiterapkanSelama praktikum, fitur-fitur berikut diimplementasikan pada activity_layout_practice.xml:Constraint 
4 Sisi: Menempatkan TextView tepat di tengah layar (Top, Bottom, Start, End ke parent)21212121.Margin: Memberikan jarak sebesar 32dp agar elemen tidak menempel pada tepi layar
2.Horizontal Bias: Menggeser posisi elemen (contoh: bias 0.3) untuk meletakkan teks lebih ke arah kiri dari titik tengah
.Horizontal Chain: Merangkai 3 tombol sejajar secara horizontal dengan mode spread_inside.
Guideline: Menggunakan garis bantu vertikal pada posisi 30% dari kiri untuk menyejajarkan komponen

# Kesimpulan Melalui praktikum ini, mahasiswa berhasil membuat UI yang tidak hanya rapi secara visual tetapi juga responsif terhadap berbagai ukuran layar
. Penggunaan ConstraintLayout terbukti lebih efisien karena mengurangi kedalaman struktur XML (flattening view hierarchy) dibandingkan penggunaan nested LinearLayout27.Status Tugas: Selesai ✅
