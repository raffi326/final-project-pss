# Final Project Learning Management System (LMS)

## Identitas Mahasiswa

- **Nama:** Ahmad Raffi Muzacky
- **NIM:** A11.2023.15326
- **Kelas:** A11.4618
- **Repository:** https://github.com/raffi326/final-project-pss.git

---

## Deskripsi Proyek

Simple LMS merupakan sistem manajemen pembelajaran (Learning Management System) berbasis web yang dikembangkan dengan memanfaatkan Django REST Framework dan diintegrasikan dengan berbagai teknologi terkini untuk mendukung pemrosesan data secara asynchronous, manajemen cache, dan analitik mendalam. Proyek ini merupakan pengembangan lanjutan dari sistem LMS dasar yang telah ditingkatkan dengan fitur-fitur canggih termasuk Celery untuk pemrosesan tugas latar belakang, Redis untuk mekanisme caching, MongoDB untuk penyimpanan log aktivitas terpusat, dan RabbitMQ sebagai message broker yang handal.

Sistem ini dirancang untuk mengakomodasi pengguna dengan peran yang berbeda (Admin, Instructor, dan Student) dalam mengelola course, melakukan proses enrollment, melacak progress pembelajaran secara real-time, serta menghasilkan sertifikat dan laporan secara otomatis. Seluruh fitur pemrosesan dijalankan secara asynchronous menggunakan Celery, memastikan bahwa pengguna tidak perlu menunggu dalam waktu yang lama untuk menyelesaikan operasi-operasi tersebut.

---

## Fitur Dasar yang Sudah Berjalan

- Proyek dapat dijalankan secara kontainerisasi menggunakan Docker Compose
- Sistem database PostgreSQL terkonfigurasi dengan baik dan migrasi data berjalan sukses
- Mekanisme autentikasi berbasis JWT telah terimplementasi dengan sempurna
- Sistem pengenalan peran (role-based access control) untuk admin, instructor, dan student berfungsi dengan benar
- Semua endpoint API untuk pengelolaan course, lesson, enrollment, dan progress pembelajaran tersedia dan operasional
- Dokumentasi lengkap berisi panduan instalasi, akun demo, dan daftar endpoint utama
- Dokumentasi API interaktif berbasis Swagger/OpenAPI dapat diakses melalui antarmuka web
- Struktur proyek terorganisir dengan baik tanpa hardcoding konfigurasi sensitif atau kredensial

---

## Fitur Tambahan yang Dipilih - SYNC PROCESSING & NOTIFICATION

| No  | Fitur                             | Fokus Implementasi                       | Poin | Status  |
| --- | --------------------------------- | ---------------------------------------- | ---- | ------- |
| 1   | Email notification async          | Email/mock email dikirim melalui Celery. | 12   | Selesai |
| 2   | Generate certificate/report async | Proses berat sebagai background task.    | 18   | Selesai |
| 3   | Scheduled task                    | Celery beat menjalankan task berkala.    | 15   | Selesai |
| 4   | Task status endpoint              | User mengecek status task                | 12   | Selesai |
| 5   | Flower monitoring                 | Monitoring Celery di Docker Compose      | 8    | Selesai |


---

## Penjelasan Implementasi - SYNC PROCESSING & NOTIFICATION

Proyek ini mengimplementasikan sistem pemrosesan asynchronous menggunakan Celery dan RabbitMQ untuk menangani tugas-tugas berat di latar belakang. Tujuan utamanya adalah meningkatkan pengalaman pengguna dengan tidak membuat mereka menunggu saat menjalankan proses seperti pengiriman email, pembuatan sertifikat, dan ekspor laporan.

### Email Notification Asynchronous

Fitur ini menyediakan mekanisme pengiriman notifikasi email secara asynchronous ketika pengguna berhasil melakukan pendaftaran ke sebuah course. Ketika pengguna mengakses endpoint `/api/enrollments-async`, sistem segera mencatat data enrollment ke database dan mengembalikan respons ke pengguna tanpa perlu menunggu proses pengiriman email selesai. Tugas pengiriman email kemudian ditambahkan ke dalam antrian Celery melalui RabbitMQ untuk diproses di latar belakang oleh worker. Implementasi ini menggunakan task `send_enrollment_email` yang terdapat pada file `courses/tasks.py` dan dipanggil menggunakan metode `.delay()` pada endpoint `enroll_async`. Dengan pendekatan non-blocking ini, pengguna akan mendapatkan respons aplikasi yang lebih cepat tanpa perlu menunggu proses pengiriman email yang memakan waktu.

### Generate Certificate dan Report Asynchronous

Fitur ini menangani proses pembuatan sertifikat dalam format PDF dan laporan dalam format CSV secara asynchronous untuk meningkatkan responsivitas sistem. Pada proses pembuatan sertifikat, pengguna dapat menyelesaikan course dengan mengakses endpoint `/api/courses/{id}/complete-async`, kemudian Celery Worker akan langsung memproses pembuatan sertifikat PDF di latar belakang tanpa menghambat antarmuka pengguna. File PDF yang dihasilkan disimpan di dalam direktori `media/certificates/` dengan penamaan yang terstruktur. Untuk fitur ekspor laporan, administrator atau pengajar dapat mengakses endpoint `/api/courses/{id}/export-async` untuk menghasilkan laporan CSV yang juga diproses secara asynchronous dan disimpan di dalam direktori `media/reports/`. Implementasi menggunakan library `reportlab` untuk pembuatan dokumen PDF melalui task `generate_certificate`, dan library `csv` untuk pembuatan laporan terstruktur melalui task `export_course_report`. Kedua task ini dirancang dengan baik sehingga proses komputasi yang berat tidak menghambat pengguna lain untuk menggunakan sistem.

### Scheduled Task - Celery Beat

Fitur ini mengimplementasikan sistem penjadwalan tugas berkala menggunakan Celery Beat sebagai scheduler. Terdapat dua tugas utama yang dijadwalkan untuk berjalan secara otomatis pada interval waktu yang telah ditentukan. Pertama, tugas `update_course_statistics` yang diatur untuk berjalan setiap jam guna menghitung dan memperbarui jumlah anggota (member) dari setiap course dalam sistem. Kedua, tugas `send_daily_report` yang diatur untuk berjalan setiap tengah malam (pukul 00:00) untuk menghasilkan dan mengirimkan laporan harian kepada administrator melalui email. Konfigurasi jadwal ini didefinisikan di dalam file `celery.py` menggunakan ekspresi `crontab`, dengan `crontab(minute=0, hour='*/1')` untuk task yang berjalan setiap jam dan `crontab(hour=0, minute=0)` untuk task yang berjalan setiap hari pada tengah malam. Dengan mekanisme ini, pembaruan data statistik dan pengiriman laporan berjalan sepenuhnya otomatis tanpa memerlukan intervensi manual.

### Task Status Endpoint

Fitur ini menyediakan mekanisme bagi pengguna untuk memantau dan mengecek status dari tugas-tugas asynchronous yang sedang berjalan atau telah selesai. Pengguna dapat mengakses endpoint `/api/tasks/{task_id}` dengan menyertakan identitas unik (task ID) untuk mendapatkan informasi detail lengkap tentang status tugas, termasuk keadaan saat ini (PENDING, STARTED, SUCCESS, atau FAILURE), pesan status yang informatif dan mudah dipahami, hasil akhir dari tugas jika telah selesai diproses, serta timestamp penyelesaian tugas. Implementasi endpoint ini memanfaatkan kelas `AsyncResult` dari Celery untuk mengakuisisi informasi tugas berdasarkan task_id yang diberikan oleh pengguna. Fitur ini sangat berguna untuk memantau dan melacak progres dari tugas-tugas yang memerlukan waktu pemrosesan yang lama, seperti pembuatan sertifikat atau ekspor laporan data.

### Flower Monitoring

Fitur ini menyediakan antarmuka monitoring web yang komprehensif untuk memantau aktivitas dan kinerja Celery secara real-time. Flower dapat diakses melalui URL `http://localhost:5555` dan menampilkan informasi-informasi kritis seperti status operasional dari setiap Celery Worker yang aktif, daftar lengkap task-task yang telah dijalankan beserta status eksekusinya (SUCCESS, FAILURE, atau PENDING), serta informasi detail tentang message broker RabbitMQ yang terhubung ke sistem. Dengan menggunakan Flower, tim pengembang dapat dengan mudah memantau kesehatan dan kinerja sistem asynchronous processing, serta mendeteksi dan mengidentifikasi kegagalan atau anomali pada eksekusi task-task Celery. Flower berjalan sebagai container terpisah dalam orchestration Docker Compose dan terhubung langsung dengan Celery Worker serta RabbitMQ message broker.

### Integrasi Sistem

Semua komponen fitur yang telah dijelaskan di atas bekerja secara terintegrasi untuk membangun sistem pemrosesan asynchronous yang robust dan dapat diandalkan. Celery bertindak sebagai task queue manager yang menangani pengeksekusian tugas-tugas berat di latar belakang, RabbitMQ berfungsi sebagai message broker yang menghubungkan dan mengantarkan tugas dari aplikasi Django ke Celery Worker untuk diproses, sedangkan Flower menyediakan antarmuka monitoring yang user-friendly untuk memudahkan pengawasan dan analisis sistem. Seluruh infrastruktur sistem ini dikemas dalam container Docker yang dapat dengan mudah dideploy, dijalankan, dan diskalakan sesuai kebutuhan. Dengan menggunakan pendekatan asynchronous processing, aplikasi tetap responsif dan cepat dalam merespons permintaan pengguna meskipun sedang memproses tugas-tugas yang memerlukan komputasi intensif, sehingga menghasilkan pengalaman pengguna yang superior.

---

## Panduan Menjalankan Proyek

### 1. Kloning Repository

Lakukan kloning repository proyek dari GitHub menggunakan perintah berikut:

```bash
git clone https://github.com/raffi326/final-project-pss.git
```

### 2. Membangun dan Menjalankan Docker Compose

Untuk pertama kali atau setelah melakukan perubahan pada Dockerfile, lakukan build ulang image:

```bash
docker compose up --build
```
![alt text](<documentation/Cuplikan layar 2026-07-04 160531.png>)
Jika repository sudah pernah dijalankan sebelumnya, cukup jalankan perintah berikut tanpa membangun ulang image:

```bash
docker compose up -d
```
![alt text](<documentation/Cuplikan layar 2026-07-04 161422.png>)
### 3. Memverifikasi Status Container

Pastikan semua container berjalan dengan sempurna menggunakan perintah:

```bash
docker ps
```
![alt text](<documentation/Cuplikan layar 2026-07-04 161638.png>)

### 4. Membuat File Migrasi Database

Langkah pertama untuk setup database adalah membuat file migrasi:

```bash
docker compose exec app python manage.py makemigrations
```
![alt text](<documentation/Cuplikan layar 2026-07-04 161810.png>)

### 5. Mengeksekusi Migrasi Database

Jalankan file migrasi untuk membuat struktur tabel di database:

```bash
docker compose exec app python manage.py migrate
```

### 6. Mengisi Data Dummy (Seed Data)

Karena database masih kosong setelah migrasi, jalankan perintah seed data untuk mengisi data dummy:

```bash
docker compose exec app python manage.py seed_data
```
![alt text](<documentation/Cuplikan layar 2026-07-04 161905.png>)

### 7. Menghentikan Proyek

Untuk menghentikan proyek, gunakan perintah:

```bash
docker compose stop
```
![alt text](<documentation/Cuplikan layar 2026-07-04 162152.png>)

### 8. Mengakses Aplikasi

**Panel Administrasi Django**

Akses antarmuka administratif Django untuk mengelola data sistem:

```text
http://localhost:8000/admin/
```
![alt text](<documentation/Cuplikan layar 2026-07-04 162807.png>)

**Profiler Django Silk**

Alat profiling untuk analisis performa dan debugging aplikasi Django:

```text
http://localhost:8000/silk/
```
![alt text](<documentation/Cuplikan layar 2026-07-04 164443.png>)

**Dokumentasi API Swagger/OpenAPI**

Antarmuka interaktif untuk mengeksplorasi dan menguji endpoint API secara langsung:

```text
http://localhost:8000/api/docs
```
![alt text](<documentation/Cuplikan layar 2026-07-04 164528.png>)

**Monitor Celery - Flower**

Dashboard monitoring komprehensif untuk Celery Worker dan Task Queue:

```text
http://localhost:5555/
```
![alt text](<documentation/Cuplikan layar 2026-07-04 165020.png>)

**Management UI - RabbitMQ**

Antarmuka manajemen untuk RabbitMQ Message Broker dan queue monitoring:

```text
http://localhost:15672/
```
![alt text](<documentation/Cuplikan layar 2026-07-04 165505.png>)

---

## Akun Demo untuk Testing

### Akun Administrator

```text
Username : admin
Password : admin123
```

### Akun Instructor (Pengajar)

```text
Username : dosen01
Password : dosen123
```

### Akun Student (Mahasiswa)

```text
Username : mhs001
Password : mahasiswa123
```

---

## Daftar Endpoint API Utama

```http
AUTENTIKASI
  [Login User]          POST   /api/auth/login

TUGAS ASYNCHRONOUS (Celery)
  [Enrollment Async]     POST   /api/enrollments-async
  [Selesaikan Course]    POST   /api/courses/{id}/complete-async
  [Ekspor Laporan]       POST   /api/courses/{id}/export-async
  [Update Statistik]     POST   /api/admin/update-stats
  [Status Tugas]         GET    /api/tasks/{task_id}

SISTEM MONITORING
  [Flower Dashboard]     GET    http://localhost:5555
  [RabbitMQ UI]          GET    http://localhost:15672

```

---

## Screenshot / Bukti Pengujian

### Login API

![login admin](<documentation/Cuplikan layar 2026-07-04 165718.png>)
![login mhs](<documentation/Cuplikan layar 2026-07-04 165829.png>)
![login dosen](<documentation/Cuplikan layar 2026-07-04 165914.png>)

### Email notification async

![alt text](<documentation/Cuplikan layar 2026-07-04 170620.png>)
![alt text](<documentation/Cuplikan layar 2026-07-04 171142.png>)
![alt text](<documentation/Cuplikan layar 2026-07-04 171320.png>)

### Generate certificate/report async

![alt text](<documentation/Cuplikan layar 2026-07-04 172445.png>)
![alt text](<documentation/Cuplikan layar 2026-07-04 175209.png>)
![alt text](<documentation/Cuplikan layar 2026-07-04 175335.png>)

![alt text](<documentation/Cuplikan layar 2026-07-04 202020.png>)
![alt text](<documentation/Cuplikan layar 2026-07-04 192109.png>)

![alt text](<documentation/Cuplikan layar 2026-07-04 185727.png>)
![alt text](<documentation/Cuplikan layar 2026-07-04 185517.png>)
![alt text](<documentation/Cuplikan layar 2026-07-04 185622.png>)
![alt text](<documentation/Cuplikan layar 2026-07-04 185931.png>)

### Scheduled task

![alt text](<documentation/Cuplikan layar 2026-07-04 190237.png>)
![alt text](<documentation/Cuplikan layar 2026-07-04 190321.png>)
![alt text](<documentation/Cuplikan layar 2026-07-04 190426.png>)

### TASK STATUS ENDPOINT

![alt text](<documentation/Cuplikan layar 2026-07-04 190929.png>)

### Flower monitoring

![alt text](<documentation/Cuplikan layar 2026-07-04 192825.png>)

### Rabbit MQ

![alt text](<documentation/Cuplikan layar 2026-07-04 192934.png>)

## Identifikasi Kendala dan Strategi Penyelesaian

### Kendala yang Dihadapi

**1. Ketidaksinkronan File Celery dengan Direktori Host**

File hasil pembuatan dokumen oleh Celery tidak tersinkronisasi dengan folder di host system. Masalah ini disebabkan oleh dua faktor utama:
- Celery Worker container tidak memiliki volume mount yang dikonfigurasi untuk direktori media
- Task menggunakan path relatif untuk menyimpan file, sehingga file tersimpan di direktori root container bukan pada shared volume

**2. Error NameError pada Task Export Course Report**

Task `export_course_report` gagal dengan error `NameError: name 'MEDIA_ROOT' is not defined`. Penyebab masalah:
- Variabel `MEDIA_ROOT` tidak didefinisikan di dalam konteks task Celery
- Celery Worker tidak membaca variabel global yang didefinisikan di luar konteks task

**3. Response Endpoint Async Tanpa Task ID**

Endpoint async (`enroll_async`, `complete_course_async`, `export_report_async`) hanya mengembalikan pesan sukses tanpa task_id:
- User tidak dapat mengecek status task yang sedang berjalan
- Tidak ada mekanisme tracking untuk task-task yang telah dipicu

### Strategi Penyelesaian

**Solusi 1 - Konfigurasi Volume Mount**

Menambahkan konfigurasi volume mount pada service `celery-worker` di file `docker-compose.yml`:
```yaml
celery-worker:
  volumes:
    - ./code:/code
    - ./media:/app/media  # Volume mount untuk media files
```

Setelah itu, mengubah path penyimpanan dalam task untuk menggunakan `settings.MEDIA_ROOT` sehingga file tersimpan di `/app/media/` yang ter-mount ke direktori host.

**Solusi 2 - Referensi Settings di Task**

Mengganti referensi langsung `MEDIA_ROOT` dengan `settings.MEDIA_ROOT` di dalam task `export_course_report`, kemudian melakukan restart ulang Celery Worker container agar kode yang telah diperbarui dapat terbaca dan digunakan.

**Solusi 3 - Return Task ID pada Response**

Menambahkan return value `task_id` pada setiap response dari endpoint async. Implementasi dilakukan dengan:
- Menyimpan hasil dari `task.delay()` ke dalam variabel sebelum mengembalikan response
- Menyertakan `task_id` dalam payload response JSON
- User kemudian dapat menggunakan `task_id` ini untuk mengecek status task melalui endpoint `/api/tasks/{task_id}`

## Kesimpulan dan Pembelajaran

Proyek akhir Simple LMS ini memberikan pengalaman yang sangat berharga dalam memahami implementasi praktis dari Pemrograman Sistem Skala Besar dalam konteks dunia nyata. Proyek ini berhasil mengintegrasikan dengan sempurna berbagai teknologi terkini, termasuk:

- **Containerisasi**: Docker dengan 8 layanan terpadu untuk menjalankan seluruh stack aplikasi secara terisolasi dan efisien
- **Database**: PostgreSQL sebagai database relasional utama untuk penyimpanan data terstruktur
- **Autentikasi**: JSON Web Tokens (JWT) dengan implementasi role-based access control yang komprehensif untuk tiga peran berbeda (Admin, Instructor, Student)
- **Asynchronous Processing**: Celery dan RabbitMQ untuk pemrosesan tugas-tugas berat di latar belakang termasuk pengiriman email, pembuatan sertifikat PDF, dan ekspor laporan CSV
- **Task Scheduling**: Celery Beat untuk menjalankan tugas-tugas berkala secara otomatis seperti update statistik dan pengiriman laporan harian
- **Monitoring & Profiling**: Flower untuk monitoring Celery real-time, Django Silk untuk profiling aplikasi, dan Redis untuk mekanisme caching yang efisien
- **Data Logging**: MongoDB untuk penyimpanan log aktivitas terpusat dan terintegrasi
- **API Documentation**: Swagger/OpenAPI untuk dokumentasi API yang interaktif dan mudah digunakan

Sepanjang proses pengembangan dan implementasi, berbagai kendala teknis berhasil diidentifikasi dan diatasi dengan strategi yang tepat dan well-documented, memperdalam pemahaman tentang Django REST Framework, arsitektur microservices, dan best practices dalam pengembangan sistem modern yang scalable. Proyek ini menjadi fondasi yang kuat untuk pengembangan dan pengimplementasian sistem-sistem skala besar di masa depan.





