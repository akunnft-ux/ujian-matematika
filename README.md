# Online Math Exam

A math exam web app (static HTML + JS + CSS) with a **Supabase (Postgres)** backend.
Multi-role: **Student**, **Teacher**, **Admin**. Anti-double-login, question bank, .docx/.xlsx upload,
and inline question editing.

## Quick Start (demo mode)

1. Open `index.html` → log in with username/password + exam code (demo: `budi`/`budi123` + code `EXM-2026-001`), then enter the exam token from the admin (demo: `TKN-DEMO`). Student records can also be created in `guru.html`.
2. Open `guru.html` → log in `guru` / `guru` → manage the question bank, upload, create exams.
3. Open `admin.html` → log in `admin` / `admin` → monitor, **activate exams & generate tokens**, reset logins, add teachers.

Without a backend (demo mode), all data is stored in the browser's **localStorage**. For a real multi-device backend: **Supabase** — see `docs/SETUP-SUPABASE.md` (run `supabase/schema.sql` + `supabase/seed.sql`, then fill in `js/config.js`).

## Pages

| File | Role |
|---|---|
| `index.html` | Student: login with username+password+exam code → verify details + token → exam → results |
| `guru.html` | Teacher: question bank, .docx/.xlsx upload, add/edit questions, create exams, view results, view student data |
| `admin.html` | Admin: live monitoring, activate exams & generate tokens, Student Reset tab (queue of reset requests from students), add teacher accounts, view all results & student data |

## Structure

```
ujian-matematika/
├── index.html / guru.html / admin.html
├── css/style.css
├── js/
│   ├── config.js        ← central config + FEATURE FLAGS + backend (mock/supabase)
│   ├── api.js           ← backend abstraction (mock/Supabase RPC) + retry queue
│   ├── auth.js          ← local session
│   ├── soal-render.js   ← renders blocks (text/LaTeX/image) via KaTeX
│   ├── block-editor.js  ← reusable block editor (add & edit questions)
│   ├── docx-parser.js   ← .docx → questions (OMML→LaTeX, JSZip)
│   └── xlsx-parser.js   ← .xlsx → student data (SheetJS)
├── supabase/
│   ├── schema.sql       ← tables + RLS + RPC functions (run in SQL Editor)
│   └── seed.sql         ← demo data
└── docs/                ← PRD, architecture, Supabase setup
```

## Exam Flow

1. The teacher uploads student data (`.xlsx`: Name, Number, Username, Password) in `guru.html`.
2. The teacher creates an exam from the question bank (with an **exam code**) — status remains `draft`.
3. The admin opens the **Exams** tab in `admin.html` → clicks **Activate** → status becomes `active` and
   **one token** (`TKN-XXXX`) is generated for that exam (shared by all students).
4. Students log in at `index.html` (username + password + exam code), verify their details, enter
   the token, then start the exam. Login/start is blocked while the exam is not active.

## Enabling / Disabling Features

All features are controlled in `js/config.js` → `FEATURES`. Set to `false` to hide a feature;
add new features as modules in `js/` and register their action in `js/api.js` (frontend)
and an RPC function in `supabase/schema.sql` (backend).

## Question Format (.docx)

Numbered questions (`1.`, `2.`, ...), options `A.`–`E.`, and a **ANSWER KEY** section at the end.
The `KODE SOAL` (Question Code), `JENJANG` (Level: SD/SMP/SMA/SMK), and `MAPEL` (Subject) lines
at the top of the document identify one question set:
```
KODE SOAL: M-2026-001
JENJANG: SMA
MAPEL: Matematika

1. Hitunglah ...
A. ...
B. ...
C. ...
...
KUNCI JAWABAN:
1. C
```
Native Word equations (`Alt+=`) are automatically converted OMML→LaTeX. Images are preserved;
equations that fail conversion are marked with a placeholder — the teacher fixes them via the
question editor in the question bank.
