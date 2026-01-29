# Project Management

Sistem manajemen proyek berbasis web yang dibangun dengan Laravel, Filament, dan modern technology stack.

## 📋 Daftar Isi

- [Fitur Utama](#fitur-utama)
- [Persyaratan Sistem](#persyaratan-sistem)
- [Instalasi](#instalasi)
- [Konfigurasi](#konfigurasi)
- [Penggunaan](#penggunaan)
- [Testing](#testing)
- [Struktur Proyek](#struktur-proyek)
- [Kontribusi](#kontribusi)
- [Lisensi](#lisensi)

## ✨ Fitur Utama

- **Autentikasi & Otorisasi**: Sistem login dengan role-based access control
- **Admin Panel**: Dashboard interaktif dengan Filament
- **Manajemen Pengguna**: Kelola pengguna dan role dengan mudah
- **Permission Management**: Sistem permission granular untuk kontrol akses
- **API Support**: Dukungan API untuk integrasi
- **Real-time Updates**: Livewire untuk update real-time

## 🖥️ Persyaratan Sistem

- **PHP**: ^8.2
- **Composer**: ^2.0
- **Node.js**: ^18.0
- **npm**: ^9.0
- **Database**: MySQL 8.0+ atau PostgreSQL 13+
- **Mail**: SMTP Server (untuk fitur email)

## 📥 Instalasi

### 1. Clone Repository

```bash
git clone <repository-url>
cd project-management
```

### 2. Install Dependencies

```bash
# Install PHP dependencies
composer install

# Install Node.js dependencies
npm install
```

### 3. Setup Environment

```bash
# Copy file .env
cp .env.example .env

# Generate application key
php artisan key:generate
```

### 4. Database Setup

```bash
# Run migrations
php artisan migrate

# Seed database (opsional)
php artisan db:seed
```

### 5. Build Assets

```bash
# Development mode
npm run dev

# Production mode
npm run build
```

## ⚙️ Konfigurasi

### Database Connection

Edit file `.env`:

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=project_management
DB_USERNAME=root
DB_PASSWORD=
```

### Mail Configuration

```
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=your_username
MAIL_PASSWORD=your_password
MAIL_FROM_ADDRESS=your@email.com
```

### Filament Setup

```bash
php artisan filament:install
```

## 🚀 Penggunaan

### Menjalankan Development Server

```bash
# Terminal 1: Laravel development server
php artisan serve

# Terminal 2: Vite dev server
npm run dev
```

Server akan berjalan di `http://localhost:8000`

### Akses Admin Panel

Kunjungi `http://localhost:8000/admin` untuk mengakses Filament admin panel.

### Membuat Resource Baru di Filament

```bash
php artisan make:filament-resource ResourceName
```

### Membuat Migration

```bash
php artisan make:migration create_table_name
```

## 🧪 Testing

Jalankan test suite dengan Pest:

```bash
# Run all tests
php artisan test

# Run specific test file
php artisan test tests/Feature/ExampleTest.php

# Run with coverage
php artisan test --coverage
```

## 📁 Struktur Proyek

```
project-management/
├── app/
│   ├── Filament/          # Filament resources dan components
│   ├── Http/
│   │   └── Controllers/   # Request handlers
│   ├── Models/            # Eloquent models
│   ├── Policies/          # Authorization policies
│   └── Providers/         # Service providers
├── config/                # Configuration files
├── database/
│   ├── factories/         # Model factories
│   ├── migrations/        # Database migrations
│   └── seeders/           # Database seeders
├── resources/
│   ├── css/               # CSS files
│   ├── js/                # JavaScript files
│   └── views/             # Blade templates
├── routes/                # Route definitions
├── storage/               # File storage
├── tests/                 # Test files
├── bootstrap/             # Bootstrap files
├── public/                # Public assets
└── vendor/                # Composer dependencies
```

## 🔐 Keamanan

- Implementasi CSRF protection
- Password hashing dengan bcrypt
- SQL injection protection (Eloquent ORM)
- XSS protection
- Authorization dengan policies dan roles

## 📦 Dependencies Utama

- **Laravel 11**: Web framework
- **Filament**: Admin panel
- **Livewire**: Real-time components
- **Spatie Permissions**: Role & permission management
- **Pest**: Testing framework
- **Vite**: Asset bundler

## 🤝 Kontribusi

1. Fork repository ini
2. Buat feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buat Pull Request

## 📝 Lisensi

Proyek ini dilisensikan di bawah lisensi MIT - lihat file [LICENSE](LICENSE) untuk detail.

## 📧 Support

Untuk pertanyaan atau masalah, silakan buat issue di repository ini atau hubungi tim development.

---

**Last Updated**: 29 January 2026
