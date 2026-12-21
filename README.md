# MRC Fonts · مخزن فونتهای برنامهٔ FontGram

فونتهای این مخزن به‌صورت **پوشهپوشه** بر اساس دسته سازماندهی شدهاند و برنامهٔ FontGram از روی فهرست `fonts.json` آنها را نمایش میدهد و هرکس هر فونتی را خواست دانلود میکند.

## دستهها

| پوشه | دسته |
|---|---|
| `text/` | متنی و رسمی (IRANSans، IRANYekan، Dana، Anjoman، Kalameh، Omid، IRANSansDN) |
| `display/` | تیتر و نمایشی (IRANBlack، IRANSharp، IRAN Rounded، Daal، Ebtekar، Ebtekar Inline، IRANDorandis، Fedra Arabic Display) |
| `handwriting/` | دستنویس (Maneli، NazaninRahmanian، Forogh Shojazadeh، Hoda Torabikhah، Hamideh Saeian، Rahrovan) |
| `calligraphy/` | خوشنویسی (Aviny، Atabay، Yekta، Zahra Roosta، Fateme Faramarzian، Mahboubeh Mehravar) |

## ساختار

```
<دسته>/<خانواده>/<خانواده>-<وزن>.ttf
```

همهٔ فونتها فرمت TrueType (`.ttf`) و مستقیماً در اندروید قابل بارگذاریاند. فهرست کامل با آدرس، حجم و وزن هر فایل در `fonts.json` است؛ برنامه از `base` + مسیر `file` هر وزن، آدرس دانلود را میسازد.
