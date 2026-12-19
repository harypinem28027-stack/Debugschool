# Contributing Guide

Selamat datang di proyek **[NAMA PROYEK]**! Dokumen ini adalah standar penggunaan Git yang wajib diikuti seluruh anggota tim, supaya riwayat repository rapi, mudah dibaca, dan proses review berjalan lancar.

> **Stack proyek:** [ISI STACK, contoh: React + Node.js (Express) + MySQL]
> **Anggota tim:** [Nama 1], [Nama 2], [Nama 3]

---

## 📌 Branch Convention

Format: `<type>/<nomor-tiket>-<short-description>`

| Type | Kegunaan | Contoh |
|------|----------|--------|
| `feature/` | Fitur baru | `feature/123-user-login` |
| `fix/` | Perbaikan bug | `fix/cart-total` |
| `hotfix/` | Perbaikan darurat di production | `hotfix/payment-down` |
| `refactor/` | Merapikan kode tanpa mengubah perilaku | `refactor/order-service` |
| `docs/` | Dokumentasi | `docs/api-reference` |
| `test/` | Menambah atau memperbaiki test | `test/checkout-flow` |
| `chore/` | Maintenance (dependency, konfigurasi) | `chore/update-deps` |

**Aturan:**
- Huruf kecil semua
- Gunakan hyphen (`-`), bukan spasi atau underscore
- Sertakan nomor tiket bila ada
- Maksimal 50 karakter
- Selalu dibuat dari `main` yang sudah di-pull terbaru

**Contoh benar vs salah:**

| ❌ Salah | ✅ Benar | Alasan |
|---------|---------|--------|
| `Feature/Login` | `feature/123-user-login` | Huruf besar, tidak ada tiket |
| `fix_cart_bug` | `fix/cart-total` | Pakai underscore, tidak ada prefix `/` |
| `budi-branch` | `feature/45-product-search` | Tidak deskriptif |
| `fix/perbaikan bug harga di halaman detail produk yang error` | `fix/product-detail-price` | Terlalu panjang, ada spasi |

---

## 📝 Commit Convention

Kami memakai standar [Conventional Commits](https://www.conventionalcommits.org/).

Format: `<type>(<scope>): <subject>`

**Type:**

| Type | Kegunaan |
|------|----------|
| `feat` | Fitur baru |
| `fix` | Perbaikan bug |
| `docs` | Perubahan dokumentasi |
| `style` | Format kode (spasi, titik koma), tanpa perubahan logika |
| `refactor` | Perubahan struktur kode tanpa mengubah perilaku |
| `perf` | Peningkatan performa |
| `test` | Menambah atau memperbaiki test |
| `build` | Perubahan build system atau dependency |
| `ci` | Perubahan konfigurasi CI/CD |
| `chore` | Tugas rutin lainnya |
| `revert` | Membatalkan commit sebelumnya |

**Scope** adalah bagian proyek yang diubah, misalnya `auth`, `cart`, `user`, `readme`, `api`.

**Contoh benar:**

```text
feat(auth): add JWT refresh token
fix(cart): correct total when discount applied
docs(readme): update installation steps
refactor(order): simplify price calculation logic
```

**Contoh salah:**

```text
fix bug login          ❌ tidak ada format type(scope)
Update README          ❌ tidak ada type, huruf kapital
feat(auth): Add Login. ❌ subject kapital dan ada titik di akhir
wip                    ❌ tidak deskriptif
asdf                   ❌ tidak bermakna
```

**Aturan:**
- Subject huruf kecil, imperative mood (`add`, bukan `added`/`adds`), tanpa titik di akhir
- Maksimal 50 karakter untuk subject
- Body (jika ada) dipisah 1 baris kosong dari subject, menjelaskan *apa* dan *mengapa*
- Referensi issue di footer: `Closes #123`
- Satu commit = satu perubahan logis (commit atomik)

**Contoh commit dengan body:**

```text
fix(auth): resolve login failure on expired session

Session yang kedaluwarsa tidak dihapus dari cookie sehingga
pengguna terus diarahkan ke halaman error.

Closes #87
```

---

## 🔀 Pull Request

- Judul PR mengikuti format commit message, contoh: `feat(search): add product search endpoint`
- Ukuran PR kurang dari 400 baris perubahan
- Wajib minimal **1 reviewer approval**
- Wajib lolos CI (lint dan test)
- Gunakan **Squash and merge**
- Hapus branch setelah merge

**Template deskripsi PR:**

```markdown
## Deskripsi
Jelaskan singkat tujuan perubahan.

## Perubahan
- [x] file/fitur yang diubah

## Tipe Perubahan
- [ ] Bug fix
- [ ] Fitur baru
- [ ] Breaking change

## Checklist
- [ ] Test lulus
- [ ] Self-review
- [ ] Tidak ada konflik

## Referensi
Closes #nomor-issue
```

---

## 👀 Code Review

Reviewer dan author wajib bersikap sopan dan fokus pada kode, bukan orangnya. Gunakan label pada komentar:

| Label | Arti | Contoh |
|-------|------|--------|
| `blocking:` | Harus diperbaiki sebelum merge | `blocking: password belum di-hash` |
| `nit:` | Saran kecil, opsional | `nit: nama variabel bisa lebih jelas` |
| `question:` | Butuh klarifikasi | `question: kenapa memakai setTimeout di sini?` |
| `praise:` | Apresiasi | `praise: refactor-nya rapi, mantap!` |

Target: review selesai maksimal **1 x 24 jam** sejak PR dibuat.

---

## ⚙️ Workflow

1. `git checkout main && git pull origin main`
2. `git checkout -b feature/123-nama-fitur`
3. Kerjakan perubahan, commit secara atomik
4. `git push -u origin feature/123-nama-fitur`
5. Buat Pull Request di GitHub memakai template di atas
6. Tunggu review dan CI hijau, perbaiki jika ada `blocking:`
7. **Squash and merge**
8. Hapus branch remote dan lokal:
   ```bash
   git checkout main
   git pull origin main
   git branch -d feature/123-nama-fitur
   ```

---

## 🚫 Yang Dilarang

- Push langsung ke `main`
- Commit message tidak jelas (`wip`, `test`, `asdf`, `fix bug`)
- Commit file `.env`, `node_modules/`, atau credentials (gunakan `.gitignore`)
- Rebase atau force-push branch yang sudah di-push dan dipakai orang lain
- Merge PR sendiri tanpa review dari anggota lain
- Mencampur banyak perubahan tidak terkait dalam satu PR

---

## ❓ Bantuan

Jika ada pertanyaan terkait standar ini, buka issue dengan label `question` atau tanyakan di grup tim.
