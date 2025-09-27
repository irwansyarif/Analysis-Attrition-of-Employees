- Metabase
email: root@mail.com
password: password “root123

# Proyek Akhir: Menyelesaikan Permasalahan Perusahaan Edutech

## Business Understanding

Jaya Jaya Maju adalah perusahaan multinasional yang telah beroperasi sejak tahun 2000. Perusahaan ini memiliki lebih dari 1000 karyawan yang tersebar di berbagai wilayah. Sebagai perusahaan besar, manajemen sumber daya manusia menjadi tantangan tersendiri.
### Permasalahan Bisnis

Tingginya attrition rate karyawan (lebih dari 10%) menjadi masalah utama bagi Jaya Jaya Maju. Kesulitan dalam mengelola karyawan menyebabkan banyak karyawan keluar, yang dapat mengganggu operasional dan menimbulkan biaya rekrutmen serta pelatihan yang tinggi.
### Cakupan Proyek

- Mengidentifikasi faktor-faktor yang mempengaruhi attrition rate karyawan.
- Membuat business dashboard untuk memonitor faktor-faktor tersebut dan membantu manajer HR dalam mengambil keputusan.
### Persiapan

Sumber data: 
| Jenis    | Keterangan                                                |
|----------|-----------------------------------------------------------|
| Title    | dicoding_dataset                                        |
| Source   |[Github](https://github.com/dicodingacademy/dicoding_dataset/blob/main/employee/employee_data.csv)       |                 
| Ukuran File | CSV (221KB)

Setup environment:

```
greenlet==3.2.2
numpy==2.0.2
pandas==2.2.3
python-dateutil==2.9.0.post0
pytz==2025.2
six==1.17.0
SQLAlchemy==2.0.40
typing_extensions==4.13.2
tzdata==2025.2
```

## Business Dashboard

### Deskripsi Dashboard:

- Tujuan dan Fokus: Dashboard ini dirancang untuk memberikan gambaran komprehensif mengenai faktor-faktor yang mempengaruhi attrition rate karyawan di Jaya Jaya Maju. Tujuannya adalah untuk membantu Manajer HR dalam memantau tren, mengidentifikasi area masalah potensial, dan mengambil keputusan yang tepat untuk mengurangi attrition.

- Tata Letak dan Struktur: Dashboard memiliki tata letak yang terstruktur dengan beberapa bagian yang berbeda, masing-masing menyajikan informasi spesifik melalui berbagai jenis visualisasi. Dashboard ini dirancang untuk dilihat secara berurutan, mulai dari informasi ringkasan hingga detail yang lebih mendalam.

- Komponen Utama dan Visualisasi:
Metrik Kinerja Utama (KPI): Bagian atas dashboard menampilkan beberapa KPI penting dalam bentuk angka besar (big numbers) yang mudah dibaca.  Ini mencakup:

- `Total Employees`: Jumlah total karyawan di perusahaan.
- `Active Employees`: Jumlah karyawan yang masih aktif bekerja.
- `Attrition Rate`: Persentase karyawan yang keluar, yang merupakan KPI utama yang menjadi fokus analisis.
- `Average Employee Age`: Rata-rata usia karyawan.
- `Average Employee Tenure`: Rata-rata lama bekerja karyawan di perusahaan.

- Filter Interaktif: Terdapat filter di bagian atas dashboard yang memungkinkan pengguna untuk memfilter data berdasarkan:
- `Gender`: Jenis kelamin karyawan.
- `Department`: Departemen tempat karyawan bekerja.
- `Job Role`: Peran pekerjaan karyawan.
- `Marital Status`: Status perkawinan karyawan.
Filter ini memungkinkan Manajer HR untuk melihat tren attrition dan KPI untuk segmen karyawan tertentu, sehingga memudahkan identifikasi kelompok karyawan yang paling berisiko attrition.

- Distribusi Karyawan: Dashboard menyajikan informasi mengenai distribusi karyawan berdasarkan kategori demografis dan pekerjaan:
- `Gender Distribution`: Pie chart atau bar chart yang menunjukkan proporsi karyawan berdasarkan jenis kelamin.
- `Department Distribution`: Pie chart atau bar chart yang menunjukkan proporsi karyawan berdasarkan departemen.


- Analisis Attrition: Bagian inti dashboard menyajikan analisis mendalam mengenai attrition:
- `Attrition Rate by Department`: Bar chart yang membandingkan attrition rate antar departemen. Ini membantu mengidentifikasi departemen mana yang memiliki attrition tertinggi.
- `Attrition by Gender`: Pie chart yang membandingkan jumlah atau rate attrition antara jenis kelamin.

- Analisis Numerik: Dashboard juga menyajikan analisis variabel numerik yang relevan dengan attrition:
1. Age vs. Attrition: Box plot atau histogram yang membandingkan distribusi usia karyawan yang keluar dan yang tetap tinggal. Ini membantu melihat apakah ada pola usia tertentu yang terkait dengan attrition.
2. Monthly Income vs. Attrition: Box plot atau histogram yang membandingkan distribusi gaji karyawan yang keluar dan yang tetap tinggal. Ini membantu melihat apakah gaji menjadi faktor dalam keputusan attrition.
3. Years at Company vs. Attrition: Box plot atau histogram yang membandingkan distribusi lama bekerja karyawan yang keluar dan yang tetap tinggal. Ini membantu melihat apakah masa kerja mempengaruhi attrition.

- Interaktivitas: Dashboard dirancang untuk interaktif, memungkinkan pengguna untuk:
1. Menggunakan filter untuk melihat data spesifik.
2. Melakukan drill-down (jika memungkinkan) untuk melihat detail lebih lanjut.
3. Hover di atas elemen visualisasi untuk melihat nilai yang tepat.
- Tampilan dan Estetika: Dashboard memiliki tampilan yang bersih dan profesional dengan penggunaan warna yang konsisten dan font yang mudah dibaca. Visualisasi dipilih dengan cermat untuk menyampaikan informasi secara efektif.

## Conclusion

Berdasarkan visualisasi yang ditampilkan dalam dashboard, dapat ditarik beberapa konklusi penting mengenai faktor-faktor yang mempengaruhi attrition rate di Jaya Jaya Maju:

1. Tingkat Attrition Keseluruhan:
Dashboard memberikan angka Overall Attrition Rate, yang menunjukkan persentase total karyawan yang keluar. Angka ini menjadi titik awal untuk memahami seberapa serius masalah attrition di perusahaan. Jika angka ini tinggi, perhatian mendesak perlu diberikan.

2. Pengaruh Demografi:
- Gender: Grafik Attrition by Gender menunjukkan apakah ada perbedaan signifikan dalam attrition rate antara karyawan pria dan wanita. Jika terdapat perbedaan yang besar, perusahaan perlu menyelidiki faktor-faktor spesifik yang mempengaruhi salah satu jenis kelamin.
- Marital Status: Grafik Attrition by Marital Status mengindikasikan apakah status perkawinan karyawan (Single, Married, Divorced) berkorelasi dengan attrition. Temuan ini dapat membantu perusahaan menyesuaikan kebijakan atau program kesejahteraan karyawan.
- Usia: Grafik Age vs. Attrition memberikan informasi tentang distribusi usia karyawan yang keluar dibandingkan dengan yang tetap tinggal. Ini membantu mengidentifikasi apakah ada kelompok usia tertentu yang lebih rentan terhadap attrition. Jika karyawan muda cenderung lebih banyak keluar, misalnya, perusahaan perlu mempertimbangkan strategi retensi untuk kelompok tersebut.

3. Pengaruh Faktor Pekerjaan:
- Departemen: Grafik Attrition Rate by Department menunjukkan departemen mana yang memiliki attrition rate tertinggi. Departemen dengan attrition tinggi memerlukan investigasi lebih lanjut untuk memahami masalah spesifik yang dihadapi karyawan di sana (misalnya, beban kerja berlebihan, kurangnya dukungan manajemen).
Peran Pekerjaan: Grafik Attrition Rate by Job Role mengidentifikasi peran pekerjaan mana yang memiliki attrition rate tinggi. Peran-peran ini mungkin memerlukan penyesuaian dalam hal kompensasi, pengembangan karir, atau lingkungan kerja.
- Gaji: Grafik Monthly Income vs. Attrition membandingkan gaji karyawan yang keluar dengan yang tetap tinggal. Jika karyawan dengan gaji rendah cenderung lebih banyak keluar, perusahaan perlu mempertimbangkan untuk meninjau struktur kompensasi.
- Lama Bekerja: Grafik Years at Company vs. Attrition menunjukkan hubungan antara lama bekerja karyawan dan keputusan attrition. Jika karyawan dengan masa kerja pendek lebih sering keluar, proses orientasi dan pengembangan awal karir mungkin perlu diperbaiki.
Waktu Promosi: Grafik Years Since Last Promotion vs. Attrition mengindikasikan apakah kurangnya peluang promosi menjadi faktor attrition. Karyawan yang merasa tidak ada kemajuan karir mungkin mencari peluang di tempat lain.

4. Distribusi Karyawan:
Grafik distribusi karyawan berdasarkan Gender, Department, Job Role, dan Marital Status memberikan konteks demografis dan struktural perusahaan. Ini membantu dalam menginterpretasikan data attrition dengan lebih baik dan memastikan bahwa analisis dilakukan secara komprehensif.

### Rekomendasi Action Items (Optional)

Action Item 1: Melakukan review terhadap struktur gaji dan memberikan penyesuaian yang kompetitif untuk mengurangi attrition yang disebabkan oleh faktor gaji.
Action Item 2: Mengembangkan program pengembangan karir dan transparansi peluang promosi untuk meningkatkan retensi karyawan.
Action Item 3: Mengimplementasikan kebijakan work-life balance yang lebih baik, seperti jam kerja fleksibel atau opsi kerja jarak jauh, untuk meningkatkan kepuasan karyawan.
Action Item 4: Melakukan survei karyawan secara berkala untuk mengidentifikasi dan mengatasi masalah yang mungkin mempengaruhi kepuasan dan retensi.
