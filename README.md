# 🌟 My Profile App - Glassmorphism Edition

![Kotlin](https://img.shields.io/badge/kotlin-%237F52FF.svg?style=for-the-badge&logo=kotlin&logoColor=white)
![Compose Multiplatform](https://img.shields.io/badge/Compose%20Multiplatform-000000?style=for-the-badge&logo=jetbrains&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Desktop](https://img.shields.io/badge/mac%20os-000000?style=for-the-badge&logo=macos&logoColor=F0F0F0)

Aplikasi profil interaktif lintas platform (Android, iOS, dan Desktop) yang dibangun menggunakan **Compose Multiplatform**. Aplikasi ini merupakan pemenuhan **Tugas Praktikum Minggu 3 - Pengembangan Aplikasi Mobile (PAM) ITERA**.

Proyek ini menonjolkan desain UI modern bergaya **Glassmorphism** dengan animasi transisi yang mulus.

---

## 📸 Screenshots

<p align="center">
 <img width="1440" height="3120" alt="Screenshot_20260308_171959" src="https://github.com/user-attachments/assets/1e098fb4-eeb8-4fd7-b27e-818f70b0953d" />
</p>

---

## ✨ Fitur Utama

- **Glassmorphism UI:** Desain antarmuka tembus pandang yang elegan menggunakan *Canvas* dan *Radial Gradients* kustom.
- **Animated Hero Section:** Header profil dengan animasi *pulsing mesh* di latar belakang dan *fade-in slide* pada detail nama.
- **Animated Visibility (+10% Bonus):** Kartu "Tentang Saya" (Bio) yang dapat di- *expand* dan di- *collapse* dengan animasi transisi yang halus.
- **Custom Reusable Composables:** Terdiri dari berbagai komponen modular yang rapi seperti `HeroSection`, `GlassCard`, `ContactSection`, dan `SkillsGrid`.
- **Material 3 Integration:** Menggunakan ikon dan komponen struktur standar Material 3 yang disesuaikan dengan tema kaca.

---

## 🛠️ Tech Stack

- **Bahasa:** Kotlin
- **Framework UI:** Compose Multiplatform
- **Arsitektur Layout:** `Column`, `Row`, `Box`
- **Styling:** Custom `Modifier`, `Brush` (Linear & Radial Gradients), `Canvas`

---

## 🚀 Cara Menjalankan Aplikasi

Aplikasi ini dapat dijalankan langsung melalui Android Studio atau IntelliJ IDEA.

### 📱 Android
1. Pilih target *Run Configuration* ke **`composeApp`** (dengan ikon Android).
2. Pilih emulator (contoh: Pixel 7 Pro) atau *device* fisikmu.
3. Klik tombol **Play (Run)** berwarna hijau di menu atas.
*(Atau gunakan perintah terminal: `./gradlew :composeApp:assembleDebug`)*

### 💻 Desktop (JVM)
Cara termudah dan paling aman untuk menjalankan versi Desktop:
1. Di panel *Project* Android Studio, buka file berikut:  
   `composeApp / src / jvmMain / kotlin / org / garis / pam / main.kt`
2. Temukan fungsi `fun main()` di dalam file tersebut.
3. Klik **ikon Play (segitiga hijau)** yang ada di angka baris sebelah kiri fungsi `main()`, lalu pilih **Run 'MainKt'**.

> **⚠️ TROUBLESHOOTING (Penting!)** > Jika kamu mengalami *error* `FAILURE: Build failed with an exception` (seperti error versi `25.0.2`) saat menggunakan terminal komputermu, itu berarti terminalmu menggunakan versi Java terbaru (Java 22/25) yang belum didukung penuh oleh Gradle Compose. 
> 
> **Solusinya:** Gunakan cara klik tombol **Play** langsung dari dalam Android Studio seperti langkah di atas, dan pastikan **Gradle JDK** di `Settings > Build, Execution, Deployment > Build Tools > Gradle` telah diatur ke versi **Java 17 atau 21**.

---
*Dibuat dengan ❤️ oleh Garis Rayya Rabbani menggunakan Compose Multiplatform.*
