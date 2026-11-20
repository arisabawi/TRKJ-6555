## Modul Praktikum 8: Inisialisasi Project Flutter

**Tujuan Pembelajaran:**
Mahasiswa mampu membuat project Flutter baru, memahami struktur dasar direktori, dan membangun antarmuka statis untuk halaman Splash Screen, Login, serta Home sebelum diintegrasikan dengan RESTful API Laravel.

---

### 1. Membuat Project Flutter Baru

Buka terminal atau command prompt, lalu jalankan perintah berikut untuk membuat project baru:

```bash
flutter create flutweb
cd flutweb

```

Buka project tersebut menggunakan IDE (Visual Studio Code atau Android Studio).

### 2. Menyiapkan Struktur Direktori

Untuk menjaga kode tetap rapi, buat folder baru bernama `screens` di dalam folder `lib/`. Struktur folder akan terlihat seperti ini:

```text
lib/
├── screens/
│   ├── splash_screen.dart
│   ├── login_screen.dart
│   └── home_screen.dart
└── main.dart

```

### 3. Membuat Halaman Splash Screen (`splash_screen.dart`)

Splash screen berfungsi sebagai halaman transisi saat aplikasi pertama kali dibuka. Buat file `splash_screen.dart` di dalam folder `lib/screens/` dan tambahkan kode berikut:

```dart
import 'package:flutter/material.dart';
import 'dart:async';
import 'login_screen.dart';

class SplashScreen extends StatefulWidget {
  const SplashScreen({super.key});

  @override
  State<SplashScreen> createState() => _SplashScreenState();
}

class _SplashScreenState extends State<SplashScreen> {
  @override
  void initState() {
    super.initState();
    // Berpindah ke LoginScreen setelah 3 detik
    Timer(const Duration(seconds: 3), () {
      Navigator.of(context).pushReplacement(
        MaterialPageRoute(builder: (context) => const LoginScreen()),
      );
    });
  }

  @override
  Widget build(BuildContext context) {
    return const Scaffold(
      backgroundColor: Colors.blue,
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Icon(Icons.school, size: 100, color: Colors.white),
            SizedBox(height: 20),
            Text(
              'Aplikasi Kampus',
              style: TextStyle(
                fontSize: 24,
                fontWeight: FontWeight.bold,
                color: Colors.white,
              ),
            ),
          ],
        ),
      ),
    );
  }
}

```

### 4. Membuat Halaman Home (`home_screen.dart`)

Halaman ini akan menjadi dashboard setelah user berhasil login. Buat file `home_screen.dart` di dalam folder `lib/screens/`:

```dart
import 'package:flutter/material.dart';
import 'login_screen.dart';

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Dashboard Utama'),
        actions: [
          IconButton(
            icon: const Icon(Icons.logout),
            onPressed: () {
              // Kembali ke halaman login
              Navigator.of(context).pushReplacement(
                MaterialPageRoute(builder: (context) => const LoginScreen()),
              );
            },
          )
        ],
      ),
      body: const Center(
        child: Text(
          'Selamat Datang di Aplikasi!',
          style: TextStyle(fontSize: 20),
        ),
      ),
    );
  }
}

```

### 5. Membuat Halaman Login (`login_screen.dart`)

Halaman ini berisi form input untuk email dan password. Pada modul ini, tombol login akan langsung mengarahkan pengguna ke `HomeScreen` (integrasi HTTP ke Laravel API akan dilakukan pada modul berikutnya). Buat file `login_screen.dart`:

```dart
import 'package:flutter/material.dart';
import 'home_screen.dart';

class LoginScreen extends StatefulWidget {
  const LoginScreen({super.key});

  @override
  State<LoginScreen> createState() => _LoginScreenState();
}

class _LoginScreenState extends State<LoginScreen> {
  final TextEditingController _emailController = TextEditingController();
  final TextEditingController _passwordController = TextEditingController();

  void _login() {
    // TODO: Implementasi HTTP POST ke Laravel API pada modul selanjutnya
    // Untuk saat ini, langsung arahkan ke HomeScreen
    Navigator.of(context).pushReplacement(
      MaterialPageRoute(builder: (context) => const HomeScreen()),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SafeArea(
        child: Padding(
          padding: const EdgeInsets.all(24.0),
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
              const Text(
                'Silakan Login',
                textAlign: TextAlign.center,
                style: TextStyle(fontSize: 28, fontWeight: FontWeight.bold),
              ),
              const SizedBox(height: 40),
              TextFormField(
                controller: _emailController,
                decoration: const InputDecoration(
                  labelText: 'Email',
                  border: OutlineInputBorder(),
                  prefixIcon: Icon(Icons.email),
                ),
                keyboardType: TextInputType.emailAddress,
              ),
              const SizedBox(height: 16),
              TextFormField(
                controller: _passwordController,
                decoration: const InputDecoration(
                  labelText: 'Password',
                  border: OutlineInputBorder(),
                  prefixIcon: Icon(Icons.lock),
                ),
                obscureText: true,
              ),
              const SizedBox(height: 24),
              ElevatedButton(
                onPressed: _login,
                style: ElevatedButton.styleFrom(
                  padding: const EdgeInsets.symmetric(vertical: 16),
                ),
                child: const Text('LOGIN', style: TextStyle(fontSize: 16)),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

```

### 6. Mengatur Routing Utama (`main.dart`)

Terakhir, modifikasi file bawaan `main.dart` agar aplikasi memulai dari `SplashScreen` dan membuang kode counter bawaan Flutter.

```dart
import 'package:flutter/material.dart';
import 'screens/splash_screen.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Aplikasi Client API',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.blue),
        useMaterial3: true,
      ),
      debugShowCheckedModeBanner: false,
      home: const SplashScreen(),
    );
  }
}

```
