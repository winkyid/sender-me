# ANALISIS LENGKAP - Konversi PHP ke Django

## 📊 RINGKASAN DATABASE

### Tabel-Tabel (13 total):
1. **users** - Authentication & user accounts
2. **prodi** - Program Studi
3. **dosen** - Teacher data with relation to prodi
4. **dosen_prodi** - Many-to-many: Dosen ke Prodi
5. **mahasiswa** - Student data with semester & angkatan
6. **ruangan** - Classroom/rooms
7. **matkul** - Courses/subjects
8. **jadwal** - Main schedule (kuliah)
9. **jadwal_pribadi** - Personal schedules
10. **notifikasi** - Notifications
11. **umpan_balik** - Feedback/reports
12. **system_status** - System config & status
13. (Implicit) Many-to-many untuk dosen-prodi

---

## 🔐 AUTHENTICATION & SECURITY

### Login Methods (3 ways):
- Username (any user)
- NIP (Nomer Induk Pegawai - Teachers)
- NPM (Nomer Pokok Mahasiswa - Students)

### Roles:
1. **admin** - Full access
2. **dosen** - Teacher, view relevant schedule
3. **mahasiswa** - Student, view relevant schedule

### Security Features:
- Session-based auth (PHP $_SESSION)
- Password hashing: bcrypt (password_hash + verify)
- CSRF token protection on POST/PUT/DELETE
- Role-based access control (requireRole middleware)

---

## 📦 MODELS PHP → DJANGO ORM

### User Model
```
- id (PK)
- username (UNIQUE)
- password (hashed)
- role (ENUM: admin, dosen, mahasiswa)
- name
- email
- phone
- created_at
```

### Prodi Model
```
- id (PK)
- nama (Program Studi name)
- kode (UNIQUE, e.g., "53", "54")
```

### Dosen Model
```
- id (PK)
- user_id (FK to users, UNIQUE)
- nip (UNIQUE, Nomer Induk Pegawai)
- nama
- email
- phone
- prodi_id (FK to prodi, nullable)
- created_at
- updated_at
```

### Dosen_Prodi (M2M)
```
- dosen_id (FK)
- prodi_id (FK)
- PRIMARY KEY (dosen_id, prodi_id)
```

### Mahasiswa Model
```
- id (PK)
- user_id (FK to users, UNIQUE)
- npm (UNIQUE, Nomer Pokok Mahasiswa, format: YY.KK.XXXXXX)
- nama
- email
- phone
- prodi_id (FK to prodi)
- semester (INT)
- angkatan (INT, e.g., 2023)
- kode_prodi_nim (VARCHAR(2), extracted from NIM)
- nomor_urut (VARCHAR(6), extracted from NIM)
- created_at
- updated_at
```

### Ruangan Model
```
- id (PK)
- kode (UNIQUE, e.g., "A101", "B202")
- nama (Room name)
- kapasitas (Capacity)
```

### Matkul Model
```
- id (PK)
- kode (UNIQUE, Course code)
- nama (Course name)
- sks (INT, credit points, default 2-3)
- prodi_id (FK to prodi)
```

### Jadwal Model
```
- id (PK)
- matkul_id (FK)
- dosen_id (FK)
- ruangan_id (FK)
- hari (ENUM: Senin-Minggu)
- jam_mulai (TIME)
- jam_selesai (TIME)
- semester (VARCHAR, e.g., "Ganjil")
- tahun_ajaran (VARCHAR, e.g., "2024/2025")
- created_at
- updated_at
```

### JadwalPribadi Model
```
- id (PK)
- user_id (FK, NOT UNIQUE)
- judul (Event title)
- deskripsi (Description)
- hari (ENUM: Senin-Minggu)
- jam_mulai (TIME)
- jam_selesai (TIME)
- tipe (ENUM: pribadi, kuliah_relevan, kuliah_lain)
- jadwal_umum_id (FK to jadwal, nullable)
- warna (HEX color, default #3b82f6)
- aktif (BOOLEAN, default TRUE)
- created_at
- updated_at
```

### Notifikasi Model
```
- id (PK)
- user_id (FK)
- judul
- pesan (TEXT)
- dibaca (BOOLEAN, default FALSE)
- created_at
```

### UmpanBalik Model
```
- id (PK)
- pengirim_id (FK to users)
- penerima_id (FK to users, nullable)
- pesan (TEXT)
- pesan_ringkas (Short summary)
- tipe (ENUM: dosen_to_admin, admin_to_dosen)
- status (ENUM: baru, dibaca)
- created_at
```

### SystemStatus Model
```
- id (PK)
- key_name (UNIQUE, config key)
- value (TEXT, config value)
- description
- updated_at
```

---

## 🔌 API ENDPOINTS (13+ endpoints)

### Authentication
```
POST   /api/auth/login              - Login (username/nim/nip + password)
POST   /api/auth/logout             - Logout
GET    /api/auth/me                 - Get current user
```

### CRUD Endpoints (Generic)
```
GET    /api/{resource}              - List all
POST   /api/{resource}              - Create new
GET    /api/{resource}/{id}         - Get by ID
PUT    /api/{resource}/{id}         - Update by ID
DELETE /api/{resource}/{id}         - Delete by ID
```

Resources: `prodi`, `dosen`, `mahasiswa`, `ruangan`, `matkul`, `users`

### Jadwal Endpoints
```
GET    /api/jadwal                  - List all schedules
GET    /api/jadwal?hari=Senin&semester=Ganjil - Filter
GET    /api/jadwal/{id}             - Get by ID
POST   /api/jadwal                  - Create
PUT    /api/jadwal/{id}             - Update
DELETE /api/jadwal/{id}             - Delete
GET    /api/jadwal/tersedia         - All available
GET    /api/jadwal/relevan          - User's relevant schedules
GET    /api/jadwal/tersedia-mahasiswa - Available for this student
```

### Jadwal Pribadi Endpoints
```
GET    /api/jadwal-pribadi          - Get user's personal schedules
POST   /api/jadwal-pribadi          - Create
PUT    /api/jadwal-pribadi/{id}     - Update
DELETE /api/jadwal-pribadi/{id}     - Delete
POST   /api/jadwal-pribadi/import   - Import single jadwal
POST   /api/jadwal-pribadi/import-relevan - Bulk import relevant
```

### Notifikasi Endpoints
```
GET    /api/notifikasi              - Get all user's notifications
GET    /api/notifikasi/{id}         - Get by ID
POST   /api/notifikasi              - Create
PUT    /api/notifikasi/{id}         - Update (mark as read)
DELETE /api/notifikasi/{id}         - Delete
PUT    /api/notifikasi/baca-semua   - Mark all as read
PUT    /api/notifikasi/{id}/baca    - Mark single as read
```

### Umpan Balik Endpoints
```
GET    /api/umpan-balik             - List all
GET    /api/umpan-balik/{id}        - Get by ID
POST   /api/umpan-balik             - Create
PUT    /api/umpan-balik/{id}        - Update
DELETE /api/umpan-balik/{id}        - Delete
```

### Profile Endpoints
```
GET    /api/profile                 - Get current user profile
PUT    /api/profile                 - Update profile
PUT    /api/profile/password        - Change password
```

### System Endpoints
```
GET    /api/system/status           - System status
GET    /api/csrf-token              - Get CSRF token
```

---

## 🔄 HELPER CLASSES

### Response
- `sukses(data, message, status)` - Success response
- `gagal(message, status, errors)` - Error response
- `badRequest()`, `unauthorized()`, `forbidden()`, `notFound()`
- `serverError()`

### Validator
- `required(fields)`
- `email(field)`
- `numeric(field)`
- `min(field, length)`, `max(field, length)`
- `pattern(field, regex, message)`
- `fails()`, `errors()`

### Auth
- `start()` - Start session
- `check()` - Check if authenticated
- `user()` - Get current user
- `role()` - Get user role
- `isAdmin()`, `isDosen()`, `isMahasiswa()`
- `login(userData)`, `logout()`
- `requireAuth()`, `requireRole(role)`, `requireAdmin()`

### CsrfToken
- `generate()` - Generate token
- `get()` - Get current token
- `verify()` - Verify incoming token
- `regenerate()` - Regenerate token

### CrudHelper
- Generic CRUD handler untuk models
- Auto-detect create/read/update/delete operations

---

## 📋 DATA SAMPLE

### Users (10 total):
1. admin (admin, password: admin123)
2-4. 3x Teachers (dosen)
5-7. 3x Students (mahasiswa)
+ 4 more in sample data

### Prodi (4):
- Ilmu Komputer (53)
- Sistem Informasi (54)
- Bisnis Digital (55)
- Manajemen Bisnis (56)

### Ruangan (3):
- A101, B202, C303

### Matkul (3):
- TI101 (Algoritma)
- SI201 (Sistem Basis Data)
- TE301 (Elektronika)

### Jadwal (1+):
- Various schedules for different days/times

---

## ⚙️ KONFIGURASI PENTING

### Database
```
Host: localhost
Database: fbi_scheduling
Charset: utf8mb4
Collation: utf8mb4_unicode_ci
```

### Password Hashing
- Algorithm: bcrypt
- PHP: `password_hash()`, `password_verify()`
- Django: `make_password()`, `check_password()`

### CSRF Protection
- Token storage: PHP $_SESSION['_csrf_token']
- Header name: X-CSRF-Token
- Applied to: POST, PUT, DELETE
- Exemptions: login, logout, csrf-token endpoint

### Session
- Lifetime: 86400 seconds (24 hours)
- HttpOnly: true
- SameSite: Lax
- Secure: false (development)

---

## 🎯 KONVERSI KE DJANGO

Setiap model PHP → Django Model dengan:
1. Fields yang sama
2. Validators yang setara
3. Relationships (FK, M2M)
4. Meta options (db_table, ordering, permissions)

Setiap endpoint → Django REST Framework ViewSet/APIView dengan:
1. Proper serializers
2. Permission classes (IsAuthenticated, custom role-based)
3. Pagination & filtering
4. Error handling

Session auth Django:
- `request.user` sebagai ganti `$_SESSION['pengguna']`
- `@login_required` decorator untuk auth check
- Custom permission classes untuk role-based access

---

## ✅ CHECKLIST KONVERSI

- [ ] Setup Django project structure
- [ ] Configure MySQL database
- [ ] Create all Django models
- [ ] Generate & apply migrations
- [ ] Seed sample data
- [ ] Create serializers
- [ ] Create viewsets/views
- [ ] Setup URL routing
- [ ] Implement authentication
- [ ] Implement authorization (role-based)
- [ ] Setup CSRF middleware
- [ ] Test all endpoints
- [ ] Verify MySQL integration
- [ ] Documentation

---

**Siap untuk konversi ke Django! 🚀**
