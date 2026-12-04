# 1-maktab — elektron davomat tizimi

Tayyor static sayt (HTML + JS). Barcha maʼlumotlar brauzerning `localStorage`ida saqlanadi.

## Fayllar

- `index.html` — butun ilova
- `favicon.svg` — sayt ikonkasi
- `robots.txt`, `sitemap.xml` — qidiruv tizimlari uchun

## Bepul nashr qilish (Cloudflare Pages)

1. https://dash.cloudflare.com → **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
2. Papkani (shu fayllarni) drag-and-drop qiling yoki GitHub repositoriyasini ulang.
3. **Project name** qisqa qilib: `1-davomat` (natija: `https://1-davomat.pages.dev`).
4. Build command yozmang (static). Deploy tugmasini bosing.
5. Tayyor bo‘lgach `sitemap.xml` va `robots.txt` ichidagi domen bilan bir xil ekanligini tekshiring.

Agar `1-davomat` band bo‘lsa: `davomat1`, `maktab1-davomat` kabi qisqa nom tanlang va `index.html`, `robots.txt`, `sitemap.xml` ichidagi `1-davomat.pages.dev` ni yangi nomga almashtiring.

## Kirish

- Administrator: `admin daler` tugmasi yoki `anorboyevramazon108@gmail.com`
- Ustoz demo: `ustoz (demo)` tugmasi

## Administrator imkoniyatlari

- Ustoz qo‘shish/tahrirlash/o‘chirish: F.I.Sh., fan, email, telefon, malaka, tajriba, **rasim URL yoki kompyuterdan rasm yuklash**, sinf rahbarligi.
- Sinf qo‘shish/tahrirlash/o‘chirish: sinf (1–11), harf, xona, smena, sinf rahbari. Sinf o‘chirilsa uning o‘quvchilari va davomat yozuvlari ham o‘chadi.
- O‘quvchi qo‘shish/tahrirlash/o‘chirish: ism, familiya, otasi ismi, onasi ismi, telefon, sinf.
- AI yordamchi: sayt maʼlumotlari Gemini ga kontekst sifatida yuboriladi (`gemini-2.0-flash`, zaxira modellar bilan); internet/API ishlamasa mahalliy bazadan javob beradi. API kaliti `index.html` ichida ochiq saqlangan — sayt ommaga chiqqach uni hamma ko‘ra oladi, shuning uchun kalitni o‘g‘irlatib qo‘ymang va zarur bo‘lsa almashtiring.
- AI ga ZIP/CSV/JSON fayl yuklab o‘quvchi va ustozlarni bazaga qo‘shish.

## ZIP fayl formati

`oquvchilar.csv` ustunlari:

```
sinf,ism,familiya,otasi,onasi,telefon
5-a,alisher,abdullayev,bahodirov,abdullayeva,+998 90 111 22 33
```

`ustozlar.csv` ustunlari:

```
fan,ism,familiya,rasim,telefon,sinf_rahbari
matematika,dilnoza,karimova,,+998 90 345 12 88,1-a
```

- `rasim` ustuniga rasm URL yoki ZIP ichidagi rasm fayli nomi yozilishi mumkin.
- Sarlavhalar o‘zbekcha yoki inglizcha bo‘lishi mumkin (`sinf/class`, `telefon/phone` va h.k.).
- AI yordamchi bo‘limidagi **⬇️ namuna ZIP** tugmasi tayyor namunani yuklab beradi.

Eslatma: ZIP ichidagi deflate-fayllarni ochish uchun zamonaviy Chrome/Edge kerak (`DecompressionStream`).
