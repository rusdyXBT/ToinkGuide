# ToinkGuide — Katalog Skill

Katalog skill buat bot Telegram **@ToinkGuide_Bot**.
Total: **704 skill, 12 kategori** (26 Des 2026).

## File
- `katalog.json` — data katalog (sumber kebenaran jumlah skill).
- `katalog.csv` — isi sama persis, format CSV.

Kolom: `kategori`, `nama`, `kegunaan`, `github` (link repo sumber asli).

## Kategori
- 🛡️ Bug Bounty — 267
- 🎬 Editor — 140
- 💻 Coder — 84
- 📱 Social Media — 48
- ✍️ Naskah — 43
- 📊 Analyst — 30
- 🎨 Designer — 25
- 📈 Trading — 25
- 🛍️ UGC — 18
- 🧠 Agent Learn — 12
- 🗂️ Office — 8
- ✂️ Clipper — 4

## Cara pakai
Ambil `katalog.json`, pilih skill sesuai jurusan, pasang dari link
`github`-nya. Kalau link-nya repo koleksi (banyak skill dalam satu repo),
arahan install wajib sebut nama folder skill tujuan:

```bash
npx skills add <owner>/<repo> --skill <nama-folder>
```

Jangan install satu repo koleksi utuh tanpa `--skill`, nanti semua
skill di repo itu ikut terpasang.
