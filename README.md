# Beres.ya — Pusat Admin (GitHub Pages)

Repository siap tayang untuk **Pusat Admin Beres.ya (Januari 2027+)**.

## Cara Online-kan ke GitHub Pages
1. Buat repository baru di GitHub bernama `beresya-admin` (Public).
2. Ekstrak seluruh isi folder ini ke komputer, lalu unggah ke repo tersebut:
   - Cara mudah (browser): **Add file → Upload files → Commit changes**.
   - Atau lewat terminal:
     ```bash
     git init
     git add .
     git commit -m "Rilis awal Pusat Admin Beres.ya 2027"
     git branch -M main
     git remote add origin https://github.com/<USERNAME>/beresya-admin.git
     git push -u origin main
     ```
3. Di GitHub, buka **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main** · Folder: **/ (root)** → **Save**
4. Tunggu ~1–2 menit, dashboard siap diakses di:
   `https://<USERNAME>.github.io/beresya-admin/`
