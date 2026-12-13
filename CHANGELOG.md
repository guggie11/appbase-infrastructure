# Changelog

Semua perubahan penting pada Appbase dicatat di berkas ini.

Format mengikuti [Keep a Changelog](https://keepachangelog.com/id/1.1.0/),
dan proyek ini memakai [Semantic Versioning](https://semver.org/lang/id/).

## [1.4.2] — 2026-12-13

Rilis perbaikan. Sumbernya satu tinjauan independen atas Category Management
yang menemukan enam cacat serius: semuanya lolos dari 26 test, sabotage, dan
verifikasi browser, karena ditinjau oleh penulisnya sendiri. Tiap perbaikan
ditinjau ulang sebelum digabung, dan tinjauan itu sendiri menemukan cacat
lanjutan di Roles.

### Perlu dilakukan saat memperbarui

```
alembic upgrade head
```

Dua migrasi data: `a1c2e3d4f5b6` (nama modul audit) dan `b2d3f4a5c6e7`
(slug role yang kosong). Keduanya hanya menyentuh baris yang salah dan aman
dijalankan ulang.

### Diperbaiki — Category Management

- **Error 500 di PostgreSQL untuk nama panjang.** Nama boleh 150 karakter,
  kolom kode hanya 100. SQLite di test tidak menegakkan panjang VARCHAR,
  sehingga semua test lolos. Kode kini dipotong sesuai kolom; `icon` dan
  `color` dibatasi di request (#103).
- **Kategori anak tidak bisa dipindah ke root**, dan `description`/`icon`/
  `color` tidak bisa dikosongkan: `null` yang dikirim disamakan dengan field
  yang tidak dikirim. Salah tempat induk menjadi permanen (#104).
- **Group yang dinonaktifkan tetap mengisi picker** fitur lain. Kini picker
  menerima daftar kosong (bukan 404, agar form pemakai tidak ikut rusak);
  kode group yang salah ketik tetap 404 (#105).
- **Men-deprecate induk tidak menyembunyikan turunannya.** Kini satu cabang
  ikut tersembunyi; memulihkan induk mengembalikan persis yang disembunyikan,
  dan anak yang di-deprecate dengan alasannya sendiri tetap demikian.
  Memulihkan anak di bawah induk yang masih deprecated ditolak (409), dan
  layar menjelaskan induk mana yang harus dipulihkan lebih dulu (#106, FE #87).
- **Kegagalan audit hilang tanpa jejak** (`contextlib.suppress`). Kini tercatat
  sebagai ERROR; perubahan yang sudah tersimpan tetap dijawab 200, termasuk
  bila koneksi database putus saat pemulihan (#107).
- **Dua permintaan serentak dengan kode yang sama menghasilkan 500.** Di
  PostgreSQL staging, 2 dari 100 permintaan gagal begitu. Kini 409, dengan
  pesan yang membedakan kode duplikat dari data terkait yang terhapus
  bersamaan; berlaku juga saat memindah induk (#108).
- **Audit kategori tercatat sebagai `categorys`**, sehingga filter
  `categories` tidak menemukan apa pun. Baris lama dimigrasikan (#116).

### Diperbaiki — Roles

- **Nama role di atas 100 karakter menghasilkan 500.** Membatasi nama saja
  tidak cukup: `"İ".lower()` menjadi dua karakter, sehingga nama 100 karakter
  bisa menghasilkan slug 199 karakter. Slug kini dipotong sendiri (#109).
- **Nama tanpa huruf atau angka** (`!!!`) tersimpan dengan slug kosong, lalu
  nama simbol berikutnya ditolak "sudah ada". Kini 400 dengan pesan yang
  jelas; baris lama diberi slug unik lewat migrasi (#118, #121).
- **Race slug unik pada create, update, dan duplicate menghasilkan 500.**
  Kini 409; menduplikasi role yang izinnya terhapus bersamaan tidak lagi
  disebut "nama sudah ada" (#118).

### Batasan yang diketahui

- Nama role yang seluruhnya beraksara non-Latin (mis. `中文`) ditolak, karena
  slug hanya menyerap a-z dan 0-9. Kategori bernama non-Latin perlu kode yang
  diisi manual.
- Pola audit yang ditelan masih ada di 28 tempat lain, termasuk generator
  modul CRUD (#114) — dijadwalkan untuk v1.4.3.
- Filter Module di halaman Audit Logs tidak cocok dengan modul yang ditulis
  backend: audit Category dan Profile tidak bisa difilter (FE #89) — v1.4.3.

## [1.4.1] — 2026-11-28

### Diperbaiki

- **Pemasangan baru hanya menerima satu entri menu.** Hasil clone v1.4.0 bisa
  masuk, lalu tidak punya jalan ke mana pun: permission lengkap 35, tetapi
  menunya hanya berisi Categories.

  Tiga hal bertumpuk. Seed tidak pernah membuat menu sama sekali — di
  lingkungan uji menu dibuat manual sejak awal, sehingga lubang ini tidak
  terlihat berbulan-bulan. Migrasi Appearance sengaja berhenti bila
  `/settings` belum ada, dan di pemasangan baru memang tidak pernah ada.
  Terakhir, cadangan menu statis di sidebar hanya aktif bila tabel benar-benar
  kosong, sehingga satu baris dari migrasi Categories sudah cukup
  mematikannya.

  Kini `seed_menus()` membuat menu baku dan dicocokkan berdasarkan `path`,
  jadi pemasangan yang sudah memilikinya tidak tergandakan. Migrasi
  menyertainya agar pemasangan yang terlanjur dibuat dari v1.4.0 ikut
  tertolong tanpa menunggu penyalaan ulang.

- **Menu Management masih memakai `menu.manage`.** Slug itu dipecah menjadi
  CRUD pada v1.3 dan tidak lagi memberi hak baca, sehingga gerbangnya tidak
  pernah cocok. Migrasi memperbaruinya menjadi `menu.read`.

## [1.4.0] — 2026-10-27

Dua tambahan yang mengubah Appbase dari aplikasi contoh menjadi template yang
menghemat pekerjaan sehari-hari, bukan hanya penyiapan awal.

### Ditambahkan

- **Generator modul CRUD** — satu perintah menghasilkan modul utuh di backend
  dan frontend:

  ```
  uv run python scripts/generate_module.py Product \
      --fields "name:str,price:int,note:text,is_active:bool" \
      --frontend ../appbase-frontend
  ```

  Menghasilkan model, schema, service, router, migrasi, test, permission CRUD,
  entri menu, lalu di sisi frontend queries, halaman daftar, dan modal form.
  Rute yang dihasilkan selalu dibungkus `PermissionRoute` — tanpa itu siapa pun
  bisa membuka halaman dengan mengetik URL. Tersedia `--dry-run`, dan generator
  menolak jalan bila berkas tujuan sudah ada.

- **Category Management** — data referensi generik yang dirujuk fitur lain,
  supaya proyek turunan berhenti menanam daftar status dan klasifikasi di kode.
  Group adalah wadah bertema dengan kode yang dipakai fitur lain; Category
  adalah item di dalamnya, bersarang sedalam apa pun.

  Fitur lain cukup memanggil `GET /categories/by-group/{code}` — hanya item
  aktif yang dikembalikan, jadi nilai yang sudah tidak boleh dipilih tidak
  pernah sampai ke pemilih mana pun.

  **Appbase tidak menyemai satu group pun.** Kosakata adalah milik proyek yang
  memakai template.

  Integritas referensi dijaga basis data: fitur menyimpan foreign key dengan
  `ON DELETE RESTRICT`, sehingga menghapus nilai yang masih dirujuk ditolak
  PostgreSQL — bukan oleh pemeriksaan di lapisan aplikasi yang bisa
  ketinggalan ketika tabel baru ditambahkan. Jalur normalnya **deprecate**:
  nilai hilang dari pemilih, alasannya wajib diisi, dan seluruh rujukan lama
  tetap utuh.

### Diperbaiki

- **Foreign key tidak pernah ditegakkan saat pengujian.** SQLite mengabaikan
  foreign key kecuali diminta, dan `PRAGMA foreign_keys` tidak pernah ada.
  Artinya setiap `ON DELETE` di skema selama ini hanya hiasan: pengujian yang
  menyatakan sebuah baris terlindungi akan lulus sementara basis data dengan
  senang hati menghapusnya.

- **Seed gagal diam-diam ketika beberapa pekerja menyala bersamaan.** Dua
  proses server menyemai serempak; keduanya melihat slug belum ada, keduanya
  menyisipkan, lalu transaksi yang kalah dibuang seluruhnya sehingga setiap
  baris berikutnya dilewati tanpa pesan apa pun.

- **Logo meleset saat sidebar dikecilkan** — baris brand memakai
  `space-between`, sehingga ketika menyempit dan hanya berisi logo, logonya
  terlempar ke tepi.

## [1.3.1] — 2026-10-06

### Diperbaiki

- **Pemasangan baru berakhir tanpa peran sama sekali.** Urutan yang
  didokumentasikan menjalankan aplikasi sebelum migrasi, sehingga seed saat
  mulai gagal pada basis data kosong dan tidak pernah diulang. Akibatnya
  `create_superadmin.py` berhenti dengan `role 'super-admin' not found`.
  Kini tersedia opsi `--seed` yang menyemai peran dan permission bila belum
  ada, dan README memakainya sebagai langkah baku.

## [1.3.0] — 2026-10-06

Rilis ini menjadikan Appbase benar-benar bisa dipakai sebagai template: sampai
versi sebelumnya, hasil clone **tidak bisa dijalankan sampai selesai**.

### Ditambahkan

- **Permission matrix RESOURCE × ACTION** — permission ditampilkan sebagai grid
  dengan kolom View / Create / Edit / Delete / Approve. Baris resource diambil
  dari katalog backend, jadi modul yang ditambahkan nanti muncul tanpa
  menyentuh frontend.
- **`GET /permissions/matrix`** — struktur grid, lengkap dengan penanda sel yang
  tidak berlaku untuk resource tertentu.
- **`scripts/create_superadmin.py`** — membuat administrator pertama. Idempoten,
  kredensial dari argumen atau variabel lingkungan, tanpa password bawaan.
- **Halaman Appearance** — lima preset warna, pemeriksaan kontras WCAG otomatis,
  pratinjau komponen sungguhan, dan status perubahan belum tersimpan.
- **Aksi massal pengguna** — ubah peran dan status beberapa pengguna sekaligus,
  impor CSV baris-per-baris, kolom aktivitas terakhir.
- **Menu berbasis permission** — menu terikat pada permission, bukan peran, plus
  pratinjau "lihat sebagai peran".
- **Admin Console bertab** — Users, Roles & Permissions, Menu Management,
  Appearance, Settings dalam satu halaman.
- **Peran dapat diduplikasi**, punya jenis (Platform / Built-in / Custom), dan
  menampilkan jumlah pemegangnya.

### Diubah

- **Permission diseragamkan menjadi CRUD.** `menu`, `settings`, dan
  `notifications` sebelumnya hanya punya satu permission borongan `.manage`,
  sehingga tidak mungkin memberi hak "boleh lihat dan ubah, tapi jangan hapus".
  Katalog bertambah dari 20 menjadi 31 permission.
- Permission `.manage` lama **tetap berlaku** — pemegangnya tidak kehilangan
  akses saat memperbarui. `.manage` tidak memberi hak melihat atau menyetujui.
- Peran platform dikunci di backend (HTTP 403), bukan sekadar disembunyikan di
  antarmuka.
- `.env.example` memakai nama service Docker (`db`, `redis`); `localhost` di
  dalam container merujuk container itu sendiri.
- `container_name` dihapus dari berkas compose sehingga beberapa instalasi
  Appbase bisa berjalan bersamaan di satu mesin.
- README diselaraskan dengan perintah yang benar-benar berfungsi.

### Diperbaiki

- **Hasil clone tidak bisa di-build** — compose menunjuk Dockerfile di dalam
  repositori backend, padahal berkasnya ada di repositori infrastructure.
- **Tidak ada cara membuat pengguna pertama** — seed membuat permission, peran,
  dan pengaturan, tetapi nol pengguna. Aplikasi terkunci dari dirinya sendiri.
- **Super Admin tidak memegang satu pun permission di basis data** — seed tidak
  pernah menempelkannya; sistem aman hanya karena ada jalur pintas super-admin.
- **`/auth/me` tidak mengirim peran dan permission**, sehingga pemeriksaan hak
  di frontend hanya tiruan yang selalu meluluskan.
- **`GET /permissions` mengembalikan senarai telanjang** tanpa pembungkus
  seperti endpoint lain, membuat matrix tampil kosong tanpa pesan kesalahan.
- **Migrasi tidak pernah masuk git** — `.gitignore` memblokir
  `alembic/versions/*.py`, termasuk skema awal. Hasil clone tidak bisa
  membangun basis data sama sekali.
- Kegagalan seed tidak lagi ditelan diam-diam; kini tercatat di log.
- Label permission yang diganti nama tidak pernah sampai ke basis data karena
  seed hanya memperbarui sebagian kolom.

### Keamanan

- Aksi massal menolak mengenai akun pemanggilnya sendiri — tidak ada yang bisa
  membatalkan admin yang mencabut aksesnya sendiri.
- `create_superadmin.py` menolak kata sandi di bawah 12 karakter dan menolak
  berjalan bila peran belum di-seed.

## [1.0.0] — 2026-09

Rilis pertama: autentikasi JWT, RBAC, menu dinamis, audit log, notifikasi,
undangan pengguna, OAuth/SSO, dan pengaturan tampilan aplikasi.

[1.3.1]: https://github.com/guggie11/appbase-infrastructure/releases/tag/v1.3.1
[1.3.0]: https://github.com/guggie11/appbase-infrastructure/releases/tag/v1.3.0
[1.0.0]: https://github.com/guggie11/appbase-infrastructure/releases/tag/v1.0.0
