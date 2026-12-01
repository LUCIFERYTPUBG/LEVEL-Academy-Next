# LEVEL Academy — Next

LEVEL Academy platformasining yangi GitHub repozitoriyasi.

## Sayt fayllari
- `index.html` — bosh sahifa
- `auth.html`, `auth.css`, `auth.js` — kirish va ro‘yxatdan o‘tish
- `courses.html`, `courses.css`, `courses.js` — kurslar va dars interfeysi
- `dashboard.html`, `dashboard.css`, `dashboard.js` — o‘quvchi paneli
- `style.css`, `fresh-ui.css`, `menu-fix.css` — dizayn va mobil navigatsiya
- Eski `reset-design.css` (rasmlarni yashiruvchi/kulrang override) va ishlatilmayotgan `header-nightscape.css` olib tashlandi.
- `script.js` — umumiy sahifa navigatsiyasi

## Ishga tushirish
Repo rootidagi `index.html` ni statik sayt sifatida joylashtiring. Render uchun:
- Branch: `main`
- Root Directory: bo‘sh (repo root)
- Build Command: bo‘sh yoki `echo "Static site"`
- Publish Directory: `.`

## Assetlar
SVG logotiplar `assets/` ichida. Hozircha katta PNG anime fonlari va kurs rasmlari eski repozitoriyadagi `assets/` papkasidan raw GitHub URL orqali yuklanadi:
https://github.com/LUCIFERYTPUBG/LEVEL-Academy/tree/main/assets

Mobil pastki menyu havolalari `index.html` va `courses.html` da bir xil bo‘limlarga yo‘naltiriladi. `Platforma`, `Imkoniyatlar` va `Haqida` endi takroriy manzilga olib bormaydi.

Shuning uchun eski repo assetlari hozircha o‘chirilmasin. PNG fayllarni ham Next repo ichiga ko‘chirish keyingi bosqichda to‘liq mustaqil qilish uchun kerak.
