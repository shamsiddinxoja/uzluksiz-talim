# Birgalikda ishlash yoriqnomasi

## 1. Asosiy qoida
`main` — doim ishlaydigan holat. Unga to'g'ridan-to'g'ri push qilinmaydi: har bir o'zgarish
alohida branch → Pull Request → ikkinchi kishi ko'rib chiqadi → merge.

> Bu qoidani GitHub majburlaydi ("main himoyasi" ruleset): `main` ga push, force-push va uni o'chirish
> taqiqlangan; merge uchun **ikkinchi kishining tasdig'i** va barcha izohlar hal qilingan bo'lishi shart.
> Qoida repo egasiga ham amal qiladi — o'z PR ingizni o'zingiz tasdiqlay olmaysiz.

## 2. Ish tartibi
```bash
git checkout main
git pull                          # eng so'nggi holatni olish
git checkout -b vazifa/12-kirish-sahifasi

# ... ishlash ...
git add .
git commit -m "Kirish sahifasi qo'shildi"
git push -u origin vazifa/12-kirish-sahifasi
```
So'ng GitHub'da **Pull Request** oching, tavsifga `Closes #12` yozing — merge bo'lganda vazifa avtomatik yopiladi.

## 3. Branch nomlari
| Prefiks | Qachon | Misol |
|---|---|---|
| `vazifa/` | Yangi funksiya | `vazifa/12-kirish-sahifasi` |
| `xato/` | Xatoni tuzatish | `xato/15-sana-formati` |
| `hujjat/` | Faqat hujjat | `hujjat/readme-yangilash` |

Raqam — issue raqami.

## 4. Commit xabarlari
- Qisqa, nima qilinganini aytadi: `Kurslar ro'yxati sahifasi qo'shildi`
- Bitta commit — bitta mantiqiy o'zgarish.

## 5. Ko'rib chiqish (review)
- Har bir PR ni ikkinchi kishi ko'rib chiqadi (CODEOWNERS avtomatik belgilaydi).
- Kamida 1 ta tasdiq (Approve) bo'lmasa merge qilinmaydi.
- Izohlar hal qilingach merge — **Squash and merge** tavsiya etiladi.
- Merge'dan keyin branch o'chiriladi (avtomatik yoqilgan).

## 6. Vazifalar
- Har bir ish — Issue. Shablonlar: **Vazifa** va **Xato**.
- Ishni boshlaganda o'zingizni **Assignee** qiling — ikki kishi bir ishni qilmasin.
- Belgilar: `vazifa`, `xato`, `muhim`, `muhokama`, `hujjat`, `dizayn`, `baza`.

## 7. Maxfiylik
**Repo ochiq (public)** — kodni va butun commit tarixini istalgan kishi ko'ra oladi.

- `.env*` fayllar `.gitignore` da — faqat `.env.example` (qiymatsiz) repozitoriyada.
- Haqiqiy shaxsiy ma'lumotlar (F.I.Sh., telefon, JSHSHIR va h.k.) repozitoriyaga qo'yilmaydi — test uchun faqat to'qima ma'lumot.
- GitHub **push protection** yoqilgan: ma'lum turdagi kalit/tokenlarni push qilishga urinish bloklanadi.
  Bu yordamchi vosita, kafolat emas — o'zingiz ehtiyot bo'ling.
- Parol yoki kalit tasodifan push qilinsa: darhol xabar bering va o'sha parol/kalitni **almashtiring**
  (tarixdan o'chirish yetarli emas).

## 8. Konflikt bo'lsa
```bash
git checkout main && git pull
git checkout <sizning-branch>
git merge main                    # konfliktlarni tuzating
git add . && git commit
git push
```
