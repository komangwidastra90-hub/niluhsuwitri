# Bab 1: Sistem Operasi Modern

## 1.1 Pendahuluan Sistem Operasi
Sistem operasi (SO) adalah perangkat lunak yang mengelola semua sumber daya perangkat keras dan perangkat lunak komputer.

## 1.2 Tujuan dan Fungsi Utama SO
Fungsi utamanya adalah sebagai perantara antara pengguna dan perangkat keras komputer.

## 1.3 Jenis-jenis Sistem Operasi
Ada berbagai jenis, seperti Windows, Linux, dan macOS.

## 1.4 Evolusi Sistem Operasi
SO telah berevolusi dari sistem batch sederhana menjadi sistem multitasking yang kompleks.
---
---

## 1.5 Struktur Komponen Sistem Operasi
Sistem operasi modern terdiri dari beberapa komponen inti, seperti Kernel, manajemen proses, manajemen memori, dan sistem berkas (file system). *Kernel* adalah jantung dari SO, berfungsi sebagai perantara antara perangkat keras dan perangkat lunak aplikasi.

## 1.6 Layanan Sistem Operasi
SO menyediakan berbagai layanan untuk pengguna dan program. Contohnya termasuk eksekusi program, operasi I/O (Input/Output), manajemen komunikasi, deteksi kesalahan (error detection), dan perlindungan sumber daya. Layanan ini memudahkan programmer dan menjamin efisiensi sistem.

## 1.7 System Call
*System call* adalah antarmuka yang disediakan oleh SO kepada program yang sedang berjalan. Program menggunakannya untuk meminta layanan dari SO (misalnya, membuat berkas, membaca dari disk, atau mengakhiri proses). Ini bertindak sebagai pintu gerbang antara mode pengguna (user mode) dan mode kernel.

## 1.8 Sistem Operasi Monolitik vs. Mikrokernel
* *Sistem Monolitik:* Seluruh layanan SO berjalan dalam satu ruang alamat (kernel space). Model ini cepat tetapi sulit di-debug dan diubah.
* *Mikrokernel:* Hanya fungsi inti (manajemen memori, penjadwalan proses) yang berada di kernel. Layanan lain (seperti driver perangkat) berjalan sebagai program pengguna. Model ini lebih modular dan aman, tetapi bisa lebih lambat karena komunikasi antar proses (IPC) yang intens.
*