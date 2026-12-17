# CONTRIBUTING.md

# Panduan Standar Penggunaan Git

**Nama:** Muhammad Ihsan Akbar Karunia  
**NIM:** E41252183

## 1. Standar Branch

Branch digunakan untuk memisahkan pekerjaan setiap anggota kelompok agar pengembangan proyek lebih terorganisir.

Aturan penggunaan branch:
- `main`: branch utama untuk menyimpan kode yang stabil.
- `feature/nama-fitur`: untuk mengembangkan fitur baru.
- `fix/nama-bug`: untuk memperbaiki kesalahan.
- `docs/nama-dokumentasi`: untuk perubahan dokumentasi.
- `refactor/nama-kode`: untuk merapikan struktur kode.

Ketentuan:
- Nama branch menggunakan huruf kecil.
- Gunakan tanda hubung (-) untuk memisahkan kata.
- Jangan melakukan pengembangan langsung pada branch `main`.
- Buat branch pekerjaan dari branch utama yang terbaru.

## 2. Standar Commit

Setiap perubahan kode harus memiliki pesan commit yang jelas dan mengikuti format Conventional Commits:

`type(scope): description`

Jenis commit yang digunakan:

| Type | Keterangan |
|---|---|
| feat | Menambahkan fitur |
| fix | Memperbaiki bug |
| docs | Mengubah dokumentasi |
| style | Mengubah format kode |
| refactor | Merapikan kode |
| test | Menambahkan pengujian |
| chore | Pemeliharaan proyek |

Contoh:
- `feat(auth): add login feature`
- `fix(user): fix validation error`
- `docs(readme): update project documentation`
- `test(auth): add login unit test`
- `refactor(user): simplify user service`

Ketentuan:
- Pesan commit harus menjelaskan perubahan.
- Gunakan huruf kecil pada deskripsi.
- Hindari pesan yang tidak jelas seperti `update` atau `perbaikan`.
- Satu commit sebaiknya memiliki satu tujuan.

## 3. Standar Pull Request (PR)

Pull Request digunakan untuk mengajukan perubahan sebelum digabungkan ke branch utama.

Aturan:
1. Push branch pekerjaan ke repository remote.
2. Buat Pull Request menuju branch `main`.
3. Gunakan judul PR yang jelas.
4. Jelaskan perubahan yang dilakukan.
5. Sertakan hasil pengujian jika tersedia.
6. Minta minimal satu anggota kelompok melakukan review.
7. Pastikan perubahan sudah diperiksa sebelum digabungkan.

Contoh judul PR:

`feat(auth): add login feature`

## 4. Standar Code Review

Setiap anggota yang melakukan review harus:
- Memeriksa kesesuaian kode dengan kebutuhan.
- Memastikan tidak terdapat kesalahan.
- Memberikan komentar yang jelas dan membangun.
- Meminta perbaikan jika ditemukan masalah.
- Memberikan persetujuan jika perubahan sudah sesuai.

## 5. Aturan Tambahan

- Jangan mengunggah file `.env`, password, token, atau kredensial.
- Jangan mengunggah folder `node_modules/`.
- Perbarui branch dengan perubahan terbaru sebelum mulai bekerja.
- Hindari menggabungkan kode yang belum diperiksa.
- Komunikasikan perubahan yang berpengaruh terhadap pekerjaan anggota lain.

## 6. Kesimpulan

Standar penggunaan Git dibuat agar seluruh anggota kelompok memiliki pedoman kerja yang sama. Penerapan aturan branch, commit, Pull Request, dan code review dapat membantu menjaga keteraturan pengembangan proyek serta mempermudah pemeliharaan kode.