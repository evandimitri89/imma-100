# 👨‍👩‍👧‍👦 Family 100 - Web Game 🏆

Proyek ini adalah implementasi digital dari permainan kuis populer **Family 100** (atau Family Feud), dibuat menggunakan HTML, CSS, dan JavaScript murni. Skor pemain diakumulasikan antar Match menggunakan `localStorage`, memberikan pengalaman turnamen yang berkelanjutan.

---

## 🚀 Instalasi & Setup

Untuk menjalankan game ini, Anda hanya perlu mengunduh semua file dan membukanya di browser web modern.

### 1. Struktur File Wajib

Pastikan Anda mengunduh semua file yang tersedia. 

### 2. Cara Menjalankan Turnamen

1.  **Mulai Match 1:** Buka **`index.html`** di browser.
2.  **Lanjut ke Match 2:** Setelah Match 1 selesai, browser akan menampilkan prompt. Buka **`match2.html`** secara manual.
3.  **Lanjut ke Match 3 (Final):** Setelah Match 2 selesai, buka **`match3.html`** secara manual.
4.  **Hasil Akhir:** Setelah Match 3 selesai, skor total akan dihitung, dan memori skor di `localStorage` akan dihapus.

---

## 🎮 Cara Bermain (Sebagai Operator/Game Master)

Game ini dirancang untuk dioperasikan oleh satu orang (Game Master) sementara dua tim bersaing.

### 1. Mengelola Jawaban (Poin)

* Ketika tim aktif memberikan jawaban yang benar, **klik pada baris jawaban yang sesuai** untuk mengungkap teks dan skornya.
* Skor jawaban akan ditambahkan ke **Poin Ronde** (Round Score).
* **KLIK `GANTI TIM AKTIF`** (Switch Team) setelah jawaban benar terungkap, kecuali jika tim tersebut berada dalam fase Steal.

### 2. Mengelola Strike (Salah)

* Ketika tim aktif memberikan jawaban yang salah (tidak ada di daftar):
    * **Klik tombol `❌ Strike`**.
    * Strike akan ditambahkan ke tim tersebut.
    * Setelah strike, **klik tombol `GANTI TIM AKTIF`** untuk menyerahkan giliran ke tim lawan.

### 3. Diskualifikasi & Steal (Mencuri)

* Jika sebuah tim mencapai **3 Strike**, tim tersebut **Didiskualifikasi**.
* Tim lawan segera masuk ke fase **STEAL** (Mencuri) untuk mencoba mengamankan **semua Poin Ronde** (Round Score) yang terkumpul.
* **Jika Tim Steal berhasil** mengungkap **satu jawaban benar lagi** (selain yang sudah terbuka), mereka mendapatkan semua poin, dan ronde berakhir.
* **Jika Tim Steal gagal** (mendapat 1 strike), mereka didiskualifikasi, dan poin diberikan kepada tim yang pertama kali didiskualifikasi.

### 4. Mengakhiri Ronde & Match

| Fase              | Kondisi Akhir                                        | Tindakan Operator                                         |
| :---------------- | :--------------------------------------------------- | :-------------------------------------------------------- |
| **Ronde Selesai** | Semua jawaban terungkap / Steal berhasil/gagal.      | Klik tombol **`LANJUT KE PERTANYAAN BERIKUTNYA`**.        |
| **Match Selesai** | Ronde terakhir dalam Match (`Ronde 2/2`) telah selesai. | Klik tombol **`LANJUT KE MATCH BERIKUTNYA`** (atau Lihat Hasil Akhir). |

---

## 💾 Akumulasi Skor Total (LocalStorage)

Skor Match sebelumnya **secara otomatis** dibawa ke Match berikutnya menggunakan memori lokal browser:

| Data Poin Akumulasi         | Keterangan                                                          |
| :-------------------------- | :------------------------------------------------------------------ |
| `family100_total_score1`    | **Total Poin Akumulasi** untuk Tim 1 (misalnya: Tim A, Tim C, Tim E). |
| `family100_total_score2`    | **Total Poin Akumulasi** untuk Tim 2 (misalnya: Tim B, Tim D, Tim F). |

**PENTING:** Setelah game **TOTAL** berakhir di `match3.html`, data ini akan otomatis dihapus.
