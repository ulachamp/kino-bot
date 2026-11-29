# 🎬 Kino Bot — qisqa yo'riqnoma

## 1. Tayyorlash (bir marta)

1. **Bot oching:** [@BotFather](https://t.me/BotFather) → `/newbot` → nom va username bering → **tokenni** nusxalang.
2. **ID'ingizni oling:** [@userinfobot](https://t.me/userinfobot) ga `/start` yozing → **Id** raqamini nusxalang.
3. Papkadagi `.env.example` faylidan nusxa olib, nomini **`.env`** qiling va to'ldiring:

```env
BOT_TOKEN=bu_yerga_token
ADMIN_ID=bu_yerga_id
BOT_NAME=Kino Bot
CHANNEL=
```

`CHANNEL` majburiy emas: kino kanalingiz bo'lsa, `@kanal_nomi` deb yozing.

## 2. Ishga tushirish

Kompyuterga [Python](https://www.python.org/downloads/) 3.9 yoki yangirog'ini o'rnating. Keyin papka ichida terminalda:

```bash
pip install -r requirements.txt
python main.py
```

Bot terminal ochiq turgan paytda ishlaydi. Baza (`database.db`) birinchi ishga tushganda o'zi yaratiladi.

## 3. Kino joylash

1. Botga `/panel` → **Kino qo'shish** → videoni yuboring → kod bering → tavsif yozing.
2. Oxirida **«💎 VIP kino qilish (⭐️)»** tugmasi chiqadi:
   - pullik qilish uchun tugmani bosib, Stars sonini yozing (masalan `50`);
   - bepul qolsin desangiz, tugmani bosmang.
3. Narxni keyin o'zgartirish uchun kino kodini botga yuboring va kino ostidagi «💎 VIP kino» tugmasini bosing (`0` yozilsa, kino bepul bo'ladi).

## 4. To'lovlar (Telegram Stars ⭐️)

- Hech qanday sozlash kerak emas, Stars to'lovi darhol ishlaydi.
- **VIP kino:** foydalanuvchi Stars bilan bir marta to'laydi, kino unga doim ochiq bo'ladi.
- **VIP obuna:** 1, 3, 6 yoki 12 oyga beriladi va barcha VIP kinolarni bepul ochadi. To'lovdan keyin avtomatik faollashadi.
- Karta orqali to'lov ham bor: foydalanuvchi chek yuboradi, admin tasdiqlaydi. Buning uchun `/panel` → 💎 VIP → 💳 Kartalar bo'limida karta qo'shing.
- Har bir to'lov haqida adminga xabar keladi.
- Yig'ilgan Stars'ni yechib olish: @BotFather → botingiz → **Balance**.

## 5. Admin panel: `/panel` → 💎 VIP obuna

| Tugma | Nima qiladi |
|---|---|
| 💰 Tariflar | Obuna narxlari: so'mda va ⭐️ da |
| 🎬 VIP kinolar | Pullik kinolar ro'yxati va qancha sotilgani |
| ⭐️ Stars: yoqish/o'chirish | Stars to'lovini yoqadi yoki o'chiradi |
| ↩️ Stars qaytarish | Obuna to'lovini qaytaradi va VIP'ni bekor qiladi |
| ➕ / ➖ VIP | Foydalanuvchiga VIP'ni qo'lda beradi yoki oladi |
| ✅ VIP rejimi | Yoqilsa, **hamma** kinolar faqat VIP'lar uchun bo'ladi |

Foydalanuvchini to'g'ridan-to'g'ri VIP bo'limiga olib boradigan havola (reklama uchun):
`https://t.me/<bot_username>?start=vip`

> ℹ️ Admin barcha kinolarni to'lovsiz ko'radi. To'lov qanday ishlashini ko'rish uchun boshqa akkauntdan sinang.

## ⚠️ Xavfsizlik

- `.env` va `database.db` fayllarini hech kimga bermang.
- Token tarqalib ketsa: @BotFather → `/revoke` orqali yangisini oling.
