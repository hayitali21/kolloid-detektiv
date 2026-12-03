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

# Biz OITSga qarshimiz

Kolloid kimyo fanidan interaktiv dastur: 3 ta slayd + 3 ta jamoaviy o'yin (2–3 jamoa). Fayl: `oits/index.html`.

**Onlayn:** https://hayitali21.github.io/kolloid-detektiv/oits/

| № | Bo'lim | Vaqt | Mazmuni |
|---|---|---|---|
| 1–3 | Slaydlar | 4,5 daq | OIV va OITS farqi · OIV — kolloid zarracha · Uchta kolloid qurol (sovun, kolloid oltin, lateks) + jonli “sovun tomizish” animatsiyasi |
| 4 | Kolloid doskasi | 10 daq | 6 mavzu × 3 = 18 savol (100/200/300), har savoldan keyin navbat keyingi jamoaga o'tadi, xato bo'lsa “o'g'irlash”, 1 ta yashirin ×2 katak |
| 5 | Laboratoriya sirlari | 4 daq | 4 ta ish: test kassetasini o'qish (C/T qoidasi ekranda), koagullangan oltin zoli; har ishda 💡 maslahat |
| 6 | Tezkor raund | 6 daq | 12 ta savol, 20 soniya, +100 to'g'ri, +50 eng tez |
| 7 | Yakun | 2 daq | G'olib, konfetti, xulosalar |

Ovoz effektlari bor (🔊 tugmasi yoki M tugmasi bilan o'chiriladi). Telefon (vertikal/gorizontal), planshet va katta ekranga moslashadi. iPhone'da to'liq ekran uchun: Safari → Ulashish → “Bosh ekranga qo'shish”.

Tugmalar: `→/←` bo'limlar, `Space` o'yin ichida keyingi qadam, `1–3` jamoaga +100 (`Shift` bilan −100), `T` taymer, `F` to'liq ekran.
Savollar kod boshidagi `BOARD`, `CASES`, `FAST` massivlarida tahrirlanadi.

# Biz giyohvandlikka qarshimiz

Profilaktika mavzusidagi interaktiv dastur: 3 ta slayd + 3 ta jamoaviy o'yin (2–3 jamoa). Tuzilishi OITS dasturi bilan bir xil. Fayl: `giyohvandlik/index.html`.

**Onlayn:** https://hayitali21.github.io/kolloid-detektiv/giyohvandlik/ (`main`ga qo'shilgandan keyin ishlaydi)

| № | Bo'lim | Vaqt | Mazmuni |
|---|---|---|---|
| 1–3 | Slaydlar | 4,5 daq | Giyohvandlik nima? · Miya, dopamin va qaramlik zanjiri (sinaps animatsiyasi) · Uchta himoya qalqoni + jonli “dopamin grafigi” (modda vs sport) |
| 4 | Bilim doskasi | 10 daq | 6 mavzu × 3 = 18 savol, navbat har savoldan keyin almashadi, “o'g'irlash”, 1 ta yashirin ×2 katak |
| 5 | Hayotiy vaziyatlar | 4 daq | 4 ta vaziyat telefon xabari ko'rinishida: bayramdagi tabletka, “oson pul” e'loni, o'zgargan do'st, boshqaning dorisi; 💡 maslahat |
| 6 | Tezkor raund | 6 daq | 12 ta savol (asosan “mif yoki fakt”), 20 soniya |
| 7 | Yakun | 2 daq | G'olib, konfetti, xulosalar |

Ovoz, klaviatura va telefon moslashuvi OITS dasturidagidek.
