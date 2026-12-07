# World Anime Telegram Bot

## Imkoniyatlar
- Anime qo'shish: nomi, tavsifi, janri, yili, tili va poster.
- Anime ma'lumotlarini tahrirlash va anime o'chirish.
- Video yoki hujjat ko'rinishida qismlarni ketma-ket qo'shish.
- Kod orqali ko'rish, qidiruv, barcha animelar, sevimlilar.
- Majburiy obuna kanallari va post kanallarini boshqarish.
- Kanalga darhol post va belgilangan/takroriy postlar.
- Kuniga 5 yoki 10 ta anime'ni 09:00–23:00 oralig'ida tasodifiy vaqtlarda post qilish.
- Adminlar, statistika, stikerlar va ommaviy xabar.
- Admin so'roviga ko'ra .db backup yaratish va bot egasi orqali backup tiklash.
- Menyu tugmasi tanlanganda avvalgi kiritish jarayoni bekor qilinadi.

## Render sozlamalari
1. GitHub repo'ga ZIP ichidagi fayllarni joylang.
2. Render'da **Web Service** yarating.
3. Build Command: `pip install -r requirements.txt`
4. Start Command: `python bot.py`
5. Environment Variables:
   - `BOT_TOKEN` = BotFather bergan token
   - `ADMIN_IDS` = bot egasining Telegram ID raqami (bir nechta bo'lsa vergul bilan)
   - `DB_PATH` = `bot.db`
   - `TIMEZONE` = `Asia/Tashkent`

## Backup
Admin paneldagi **📦 Backup yaratish** tugmasi bosilganda bot .db faylini yuboradi. Faylni telefoningizga yoki boshqa xavfsiz joyga saqlang.

Tiklash uchun **♻️ Backup tiklash** tugmasini bosing va `.db` faylini yuboring. Tiklash faqat `ADMIN_IDS` dagi bot egasiga ruxsat etiladi. Tiklash joriy bazani backup bilan almashtiradi.

## Render Free haqida muhim eslatma
Render Free Web Service diskidagi SQLite ma'lumotlari deploy/restart paytida yo'qolishi mumkin. Kod buni bartaraf eta olmaydi. Shu sabab deploy qilishdan oldin backup yaratib, o'zingizda saqlang; yangi deploydan keyin backupni tiklang. Backup bo'lmasa, o'chib ketgan ma'lumotlarni qaytarib bo'lmaydi.

## Eslatma
Bot kanalga post joylashi uchun post kanalida admin bo'lishi kerak. Majburiy obuna tekshiruvi ishlashi uchun botga kanalda kerakli ko'rish ruxsatlari berilishi lozim.
