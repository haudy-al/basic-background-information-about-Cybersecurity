# 🏴‍☠️ Roadmap Belajar CTF (Capture The Flag)

## 📌 Pendahuluan
CTF (Capture The Flag) adalah kompetisi keamanan siber di mana peserta harus menyelesaikan berbagai challenge untuk mendapatkan "flag".  
Kategori yang biasanya muncul meliputi: **Web Exploitation, Cryptography, Reverse Engineering, Forensics, Steganography, dan Binary Exploitation (Pwn)**.  

Roadmap ini dibuat untuk membantu pemula hingga tingkat lanjut.

---

## 1️⃣ Dasar-Dasar yang Harus Dikuasai
Sebelum masuk ke dunia CTF, kuasai dulu fondasi berikut:

- **Linux Basics**
  - Command line, permission, file system, process.
  - Latihan: [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/).
- **Networking Basics**
  - TCP/IP, UDP, HTTP, DNS.
  - Tools: `Wireshark`, `tcpdump`.
- **Programming**
  - Python (automation & exploit).
  - C (reverse engineering & binary exploit).
- **Git**
  - Wajib untuk ambil tools open source di GitHub.

---

## 2️⃣ Kategori CTF

### 🔐 Cryptography
- Dasar: XOR, Caesar, Vigenere, Base64, Hash (MD5, SHA).
- Advanced: RSA, AES, Diffie-Hellman, padding oracle.
- Tools: [CyberChef](https://gchq.github.io/CyberChef/), `hashcat`, `John the Ripper`.

### 🖼️ Steganography
- Menyembunyikan pesan dalam gambar/audio/video.
- Tools: `steghide`, `zsteg`, `exiftool`, `binwalk`, `strings`.

### 🌐 Web Exploitation
- Teknik: XSS, SQL Injection, LFI, RFI, SSTI, CSRF, Command Injection.
- Tools: [Burp Suite](https://portswigger.net/burp), `sqlmap`.
- Latihan: [PortSwigger Web Security Academy](https://portswigger.net/web-security).

### 🔍 Forensics
- Analisis memory dump, PCAP, log.
- Tools: `Wireshark`, `Volatility`, `Autopsy`.

### ⚙️ Reverse Engineering
- Membongkar binary, memahami assembly.
- Tools: [Ghidra](https://ghidra-sre.org/), `radare2`, `IDA Free`.
- Target: crackme, keygenme.

### 💥 Pwn / Binary Exploitation
- Buffer Overflow, Format String, Use After Free.
- Tools: `pwntools`, `gdb`, `gef/pwndbg`.
- Latihan: [pwnable.kr](http://pwnable.kr), Exploit Education.

---

## 3️⃣ Platform Latihan

- 🎯 [OverTheWire](https://overthewire.org/wargames/) → dasar Linux & exploit.  
- 🎯 [PicoCTF](https://picoctf.org/) → beginner friendly.  
- 🎯 [HackTheBox](https://www.hackthebox.com/) → real machine hacking.  
- 🎯 [TryHackMe](https://tryhackme.com/) → step-by-step guide.  
- 🎯 [CTFtime](https://ctftime.org/) → jadwal lomba CTF global.  

---

## 4️⃣ Tahapan Belajar

### 🟢 Level Pemula
- Kuasai Linux command line & dasar jaringan.
- Main **Bandit** di OverTheWire.
- Main **PicoCTF** kategori beginner.

### 🟡 Level Menengah
- Mulai eksplor **Web Exploit, Crypto, Stegano**.
- Ikut CTF online dengan tim kecil.
- Ikut **TryHackMe room intermediate**.

### 🔴 Level Lanjutan
- Fokus **Pwnable & Reverse Engineering**.
- Aktif ikut lomba **CTFtime**.
- Tulis **writeup** & kontribusi tools ke GitHub.

---

## 5️⃣ Tips Supaya Cepat Jago
- 📖 Selalu baca **writeup** orang lain kalau stuck.
- 📝 Simpan catatan pribadi (cheatsheet).
- 🎮 Sering latihan di platform real challenge.
- 🤝 Gabung komunitas CTF (Telegram, Discord, Forum).

---

## 📚 Resource Tambahan
- [Awesome CTF (GitHub)](https://github.com/apsdehal/awesome-ctf) → daftar resource CTF lengkap.
- [CTF Field Guide](https://trailofbits.github.io/ctf/) → panduan CTF untuk pemula.
- [CryptoHack](https://cryptohack.org/) → belajar cryptography interaktif.
- [Reverse Engineering for Beginners (free ebook)](https://beginners.re/).

---

## 🚀 Penutup
Belajar CTF itu seperti belajar seni problem solving.  
Semakin sering latihan, semakin terbiasa dengan pola challenge yang ada.  
Jangan lupa berbagi ilmu lewat **writeup**, supaya komunitas makin berkembang.  

Selamat belajar & semoga dapat banyak flag! 🏴‍☠️
