# Talabalar reyestri (lokal versiya)

Bu sayt **to'liq mustaqil** ishlaydi: server, backend, ma'lumotlar bazasi va tashqi API yo'q.
Barcha ma'lumotlar (foydalanuvchilar, talabalar, fakultetlar, guruhlar, qoidabuzarliklar, sozlamalar)
faqat brauzerning **localStorage** xotirasida saqlanadi va hech qayerga yuborilmaydi.

## Ishga tushirish

`index.html` faylini brauzerda oching (ikki marta bosish kifoya). Internet ham shart emas.
Fayllar: `index.html`, `app.js` — ikkalasi bir papkada turishi kerak.

## Bosh administrator (main_admin)

| Login | Parol |
|-------|-------|
| `admin` | `Admin12345` |

Bu akkaunt birinchi ochilishda avtomatik yaratiladi. Unga to'liq huquq berilgan: foydalanuvchilarni
tasdiqlash, administrator huquqini berish/bekor qilish, parol o'zgartirish, tyutorga guruh biriktirish,
fakultet/guruh, talabalar va qoidabuzarliklarni boshqarish.
Kirgandan keyin parolni «Foydalanuvchilar» bo'limida o'zgartirishni tavsiya qilamiz.

## Rollar

- **Bosh administrator** — hamma narsa.
- **Administrator** — talabalar, fakultetlar/guruhlar, qoidabuzarliklarni ko'rish/tahrirlash/o'chirish.
- **Tyutor** — faqat o'ziga biriktirilgan guruhlar va ularning talabalari.
- **Qalqon** — qoidabuzarlik haqida xabar yuborish va faqat o'z xabarlarini ko'rish.

Yangi foydalanuvchi «Ro'yxatdan o'tish» orqali ariza yuboradi; bosh administrator tasdiqlagach kira oladi.

## Muhim eslatmalar

- Ma'lumotlar **shu brauzer va shu qurilmada** saqlanadi. Boshqa brauzer yoki kompyuterda bo'sh baza ochiladi.
  Brauzer ma'lumotlarini (cookie/site data) tozalasangiz, hamma narsa o'chadi.
- localStorage hajmi odatda ~5 MB. Shuning uchun suratlar (talaba surati va qoidabuzarlik rasmi) 20 MB gacha
  qabul qilinadi, lekin saqlashdan oldin brauzer ichida avtomatik siqiladi (JPG, katta tomoni 1920 px gacha).
  PDF/DOC/DOCX hujjatlar siqilmaydi, ularning chegarasi 2 MB. Juda ko'p fayl yuklansa, «xotira to'ldi» xabari chiqishi mumkin.
- Parollar ochiq holda saqlanmaydi (tuz + SHA-256 xesh). Lekin bu faqat brauzer ichidagi himoya:
  qurilmaga kira olgan odam brauzer xotirasini ko'ra oladi.
- **Bosh administrator parolini unutsangiz**: brauzerda saytni oching, F12 → Application → Local Storage
  bo'limidan `student-registry-db-v1` va `student-registry-session-v1` kalitlarini o'chiring.
  Sayt qayta `admin` / `Admin12345` bilan boshlanadi (barcha ma'lumotlar o'chadi).
