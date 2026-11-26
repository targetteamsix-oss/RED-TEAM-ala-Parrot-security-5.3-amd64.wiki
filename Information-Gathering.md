Apa itu Information Gathering?
Information Gathering adalah proses mengumpulkan informasi mengenai suatu target untuk memahami karakteristik, infrastruktur, teknologi, aset, dan kemungkinan titik paparan keamanannya.

Dalam cybersecurity, Information Gathering merupakan salah satu tahapan awal sebelum melakukan pengujian keamanan.

Contohnya, kamu mendapatkan izin untuk melakukan security assessment terhadap:

example.com

Kamu belum melakukan eksploitasi apa pun. Kamu ingin mengetahui:
- Siapa pemilik atau pengelola domain?
- Kapan domain didaftarkan?
- Apa saja subdomain-nya?
- Server apa yang digunakan?
- IP address-nya berapa?
- Teknologi apa yang digunakan?
- Apakah ada port yang terbuka?
- Apakah ada layanan yang terekspos?
- Apakah ada informasi sensitif yang tidak sengaja dipublikasikan?
Semua pertanyaan tersebut termasuk bagian dari Information Gathering.

***

Dua metode utama Information Gathering

A. Passive Information Gathering

Mengumpulkan informasi dari sumber yang sudah tersedia tanpa berinteraksi langsung dengan sistem target.

Contoh:
- WHOIS
- DNS records publik
- Search engine
- Certificate Transparency
- Arsip website
- Informasi publik perusahaan

B. Active Information Gathering

Mengumpulkan informasi melalui interaksi langsung dengan sistem target yang telah diizinkan untuk diuji.

Contoh:
- DNS queries langsung
- HTTP header inspection
- Service detection
- Port scanning
- Technology fingerprinting

Perbedaan utamanya: Passive berusaha memperoleh informasi dari sumber yang sudah ada. Active melibatkan komunikasi langsung dengan target dan bisa menghasilkan jejak aktivitas atau dampak operasional.

***

Apa saja yang harus dikumpulkan? Ini adalah kategori yang perlu kamu kuasai.No. 

| Kategori | Informasi

1 | Domain | Domain utama, registrar, WHOIS
2 | DNS | A, AAAA, MX, NS, TXT, CNAME
3 | Subdomain | Subdomain yang ditemukan
4 | IP Address | IPv4, IPv6, ASN
5 | Hosting | Provider, server, cloud
6 | Technology | CMS, framework, bahasa pemrograman
7 | Web Server | Apache, Nginx, IIS
8 | Network | Port dan service
9 | SSL/TLS | Sertifikat dan konfigurasi
10 | Exposure | Informasi atau layanan yang terekspos
11 | Organization | Perusahaan dan aset publik
12 | Public Data | Dokumen dan informasi publik

Jangan langsung menganggap semua temuan merupakan kerentanan. Information Gathering bertujuan mengumpulkan fakta terlebih dahulu.