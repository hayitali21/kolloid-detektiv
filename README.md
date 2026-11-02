# Kolloid Detektiv

Ochiq dars uchun vizual ta'limiy o'yin: **Kolloid eritmalarning koagullanishi** (jelatinani degidratlash yo'li bilan koagullash), 5-laboratoriya ishi.

**Onlayn:** https://hayitali21.github.io/kolloid-detektiv/

## Ishga tushirish

- `index.html` faylini ikki marta bosing — brauzerda ochiladi. Internet kerak emas.
- `F` — to'liq ekran (proyektor uchun 1366×768 ga moslangan).

## Bo'limlar (jami 22 daqiqa)

| № | Bo'lim | Vaqt |
|---|---|---|
| 1 | Sirli savol | 2 daq |
| 2 | Animatsiya va ikki qalqon | 5 daq |
| 3 | Qalqonni sina | 4 daq |
| 4 | Guruhlarga ajrat (asosiy o'yin) | 6 daq |
| 5 | Viktorina | 3 daq |
| 6 | Yakun | 2 daq |

Qo'shimcha: Asosiy menyudagi **⭐ Bonus** — "O'z probirkangni yasa".

## Klaviatura

| Tugma | Vazifa |
|---|---|
| `→` / `←` | Keyingi / oldingi bo'lim |
| `1`–`5` | Shu jamoaga +1 ball |
| `Shift` + `1`–`5` | Shu jamoadan −1 ball |
| `T` | Taymer start / pauza |
| `P` | Dars rejimi |
| `F` | To'liq ekran |
| `?` | Tugmalar ro'yxati |

## Sozlash

6-probirkaning pH qiymati kod boshidagi bitta o'zgaruvchidan olinadi:

```js
const TUBE6_PH = 4.1; // qo'llanma qiymati. Hisob bo'yicha ≈4.46 — o'qituvchi tasdiqlaydi
```

Jamoa nomlari, ballar va joriy bo'lim brauzerda (`localStorage`) saqlanadi.

> Animatsiyalar — jarayonning soddalashtirilgan ta'limiy modeli, haqiqiy o'lchov natijasi emas.

---

# Cu₂O Virtual Laboratoriya

Laboratoriya ishi: **Mis (I) oksid (Cu₂O) zarrachalarini glyukoza yordamida qaytarib sintez qilish** (“yashil kimyo”). Talabalar uchun interaktiv simulyator: realistik laboratoriya stoli.

**Onlayn:** https://hayitali21.github.io/kolloid-detektiv/cu2o/ · Fayl: [`cu2o/index.html`](cu2o/index.html) (internet kerak emas)

| № | Bosqich | Talaba nima qiladi |
|---|---|---|
| 1 | Eritmalar | Tarozida tortadi (qayiqcha + TARA), 50 ml suvda eritadi: 1.25 g CuSO₄·5H₂O, 0.90 g glyukoza, 2.00 g NaOH |
| 2 | Reaksiya | CuSO₄ ni quyadi, magnit aralashtirgichni yoqadi, byuretkadan NaOH tomizadi (≥ 12.5 ml), glyukoza qoʻshadi |
| 3 | Kuzatish | 60–70 °C da qizdiradi, rangni jurnalga yozadi, datalogger (T va A₄₉₀) orqali kinetikani kuzatadi |
| 4 | Ajratish | Sovutadi, rotorga muvozanatli joylaydi, sentrifugalaydi, suv/etanol bilan yuvadi, quritadi, tortadi |
| 5 | Natija | 100 ballik baho, unum va tozalik, kinetika grafigi, nazorat savollari, PDF hisobot |

Xato rejimlari (oʻquv maqsadida): NaOH kam boʻlsa qaytarilish toʻliq bormaydi; glyukozasiz qizdirilsa qora CuO hosil boʻladi; 85 °C dan yuqori haroratda ogohlantirish beriladi; muvozanatsiz rotor titraydi; havoda quritilganda mahsulot qisman oksidlanadi; yuvilmagan choʻkma massani oshirib koʻrsatadi.

> Simulyatsiya — jarayonning soddalashtirilgan taʼlimiy modeli, haqiqiy oʻlchov natijasi emas.
