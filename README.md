# Final Project Learning Management System (LMS)

## Identitas Mahasiswa

- **Nama:** Ahmad Raffi Muzacky
- **NIM:** A11.2023.15326
- **Kelas:** A11.4618
- **Repository:** https://github.com/raffi326/final-project-pss.git

---

Simple LMS adalah sistem manajemen pembelajaran (Learning Management System) berbasis web yang dikembangkan menggunakan Django Rest Framework dan diintegrasikan dengan berbagai teknologi modern untuk mendukung pemrosesan asynchronous, caching, dan analitik. Proyek ini merupakan pengembangan dari sistem LMS dasar yang ditingkatkan dengan fitur-fitur advanced seperti Celery untuk background task, Redis untuk caching, MongoDB untuk penyimpanan log aktivitas, dan RabbitMQ sebagai message broker. Sistem ini memungkinkan pengguna dengan peran yang berbeda (Admin, Instructor, Student) untuk mengelola course, melakukan enrollment, melacak progress belajar, dan menghasilkan sertifikat serta laporan secara otomatis. Fitur-fitur tersebut diproses secara asynchronous menggunakan Celery agar pengguna tidak perlu menunggu lama.

## Model Utama :

| Model | Keterangan |
|-------|------------|
| **User** | Menyimpan data pengguna dengan peran **Admin**, **Instructor**, dan **Student**. |
| **Course** | Menyimpan informasi utama mengenai mata kuliah, seperti nama, deskripsi, harga, dan pengajar. |
| **CourseContent** | Menyimpan materi pembelajaran (lesson) yang terdapat pada setiap course. |
| **CourseMember** | Menyimpan data mahasiswa yang telah melakukan enrollment pada suatu course. |
| **CourseContentCompletion** | Menyimpan progress pembelajaran berdasarkan lesson yang telah diselesaikan oleh mahasiswa. |
| **Comment** | Menyimpan komentar yang diberikan mahasiswa pada materi pembelajaran. |

## Fitur Tambahan (Paket 6 - Async Processing & Notification)

| No | Fitur | Keterangan |
|----|--------|------------|
| 1 | **Email Notification (Async)** | Mengirim email atau mock email secara asynchronous menggunakan Celery. |
| 2 | **Generate Certificate (Async)** | Membuat sertifikat PDF sebagai background task menggunakan ReportLab. |
| 3 | **Export Report (Async)** | Mengekspor laporan dalam format CSV sebagai background task. |
| 4 | **Scheduled Task (Celery Beat)** | Menjalankan task pembaruan statistik course secara otomatis setiap satu jam. |
| 5 | **Task Status Endpoint** | Menyediakan endpoint `/api/tasks/{task_id}` untuk mengecek status task asynchronous. |
| 6 | **Flower Monitoring** | Monitoring worker Celery melalui Flower yang dapat diakses di `http://localhost:5555`. |

## Cara Menjalankan Project

### 1. Clone Repository

```bash
git clone https://github.com/raffi326/final-project-pss.git
```

### 2. Jalankan Docker Compose

```bash
docker compose up --build
```

(Membangun ulang image sebelum menjalankan container, semisal kita ngambil clone git dari sini jika sudah pernah atau sudah ada tinggal langsung jalankan)

```bash
docker compose up -d
```

### 3. Pastikan Container Berjalan

```bash
docker ps
```

### 4. Buat migration dahulu

```bash
docker compose exec app python manage.py makemigrations
```

### 5. Jalankan migration

```bash
docker compose exec app python manage.py migrate
```

### 6. Seed data (karena database masih kosong setelah migration)

```bash
docker compose exec app python manage.py seed_data
```

### 7. Jika Ingin Memberhentikan Project

```bash
docker compose stop
```

## Akun Demo

| Role | Username | Password |
|------|----------|----------|
| **Admin** | `admin` | `admin123` |
| **Instructor** | `dosen01` | `dosen123` |
| **Student** | `mhs001` | `mahasiswa123` |

## Swagger:

```text
http://localhost:8000/api/docs
```

## Endpoint Utama

### Authentication

| Method | Endpoint |
|--------|----------|
| POST | `/api/auth/register` |
| POST | `/api/auth/login` |
| POST | `/api/auth/refresh` |
| GET | `/api/auth/me` |
| PUT | `/api/auth/me` |

### Courses

| Method | Endpoint |
|--------|----------|
| GET | `/api/courses` |
| POST | `/api/courses` |
| GET | `/api/courses/{id}` |
| PATCH | `/api/courses/{id}` |
| DELETE | `/api/courses/{id}` |
| GET | `/api/courses/{id}/contents` |
| GET | `/api/courses-cached` |

### Enrollments

| Method | Endpoint |
|--------|----------|
| POST | `/api/enrollments` |
| GET | `/api/enrollments/my-courses` |
| POST | `/api/enrollments/{id}/progress` |

### Async Tasks (Celery)

| Method | Endpoint |
|--------|----------|
| POST | `/api/enrollments-async` |
| POST | `/api/courses/{id}/complete-async` |
| POST | `/api/courses/{id}/export-async` |
| POST | `/api/admin/update-stats` |
| GET | `/api/tasks/{task_id}` |

### Analytics

| Method | Endpoint |
|--------|----------|
| GET | `/api/analytics/popular-courses` |
| GET | `/api/analytics/my-activities` |

### Monitoring

| Service | URL |
|---------|-----|
| Flower | `http://localhost:5555` |
| RabbitMQ Management | `http://localhost:15672` |

## Dokumentasi Lengkap

dapat dilihat pada file [FINAL_PROJECT_REPORT.md](FINAL_PROJECT_REPORT.md)
