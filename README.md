# Keshlashning-oldi-va-keyingi-tezligini-o-lchang
Men sizning shaxsiy GitHub repozitoriyangizda workflow'larni ishga tushira olmayman va Actions log'idan haqiqiy soniya qiymatlarini o‘qiy olmayman. Lekin **keshni o‘chirib** (1-run) va **kesh yoqilgan holda** (2-run) tekshirish uchun tayyor `.github/workflows/test.yml` kodini, logda qaysi satrlarga qarash kerakligini va hisobot shablonini keltiraman.

### 1. Kesh yoqilgan `backend` job namunasi (`actions/setup-python@v5` keshidan foydalanish)

Birinchi run'da keshni o‘chirish uchun `cache:` parametrini olib tashlang yoki `Settings -> Actions -> Caches` bo‘limidan eski keshni o‘chiring. Ikkinchi run'da esa quyidagi kabi `cache: "pip"` va `cache-dependency-path: backend/requirements.txt` qo‘shing:

```yaml
jobs:
  backend:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.10", "3.11", "3.12"]
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: "pip"
          cache-dependency-path: backend/requirements.txt

      - name: Install dependencies
        working-directory: backend
        run: |
          if [ -f requirements.txt ]; then pip install -r requirements.txt; fi

      - name: Run tests
        working-directory: backend
        run: pytest || python -m unittest discover

```

### 2. Logda qaysi holatni tekshirish kerak?

* **Kesh MISS (birinchi run / kesh o‘chirilgan):** `Set up Python` step'i logida `"Cache not found"` (yoki kesh tiklanmagani) ko‘rinadi; `Install dependencies` step'i paketlarni internetdan yuklab, o‘rnatgani sababli uzoqroq vaqt oladi.
* **Kesh HIT (ikkinchi run / kesh yoqilgan):** `Set up Python` step'i logida `"Cache restored from key: ..."` ko‘rinadi; `Install dependencies` step'i keshlangan paketlardan foydalanib tezroq yakunlanadi.

### 3. Kesh nima uchun build'ni sindirmaydi?

GitHub Actions kesh tizimi topilmasa yoki buzilsa, xato bilan to‘xtab qolmaydi, balki keshni o‘tkazib yuborib paketlarni yangidan yuklab oladi — shuning uchun kesh yo‘qligi yoki ishlamasligi build'ni sindirmaydi, faqat jarayonni sekinlashtiradi.

### 4. Hisobot uchun tayyor shablon (o‘z soniyalaringiz bilan to‘ldiring)

| Ko‘rsatkich | 1-run (Kesh o‘chirilgan) | 2-run (Kesh yoqilgan) | Farq |
| --- | --- | --- | --- |
| **Kesh holati (log satri)** | `Cache not found` | `Cache restored from key: ...` | — |
| **`Install dependencies` vaqti** | `<X> s` | `<Y> s` | `<X - Y> s` tezroq |

Agar siz o‘z run'laringizdagi haqiqiy soniyalar va log satrlarini shu yerga tashlasangiz, hisobot matnini tayyor ko‘rinishda yozib beraman.

Tayyorman — `1-run` va `2-run` uchun `Install dependencies` step'ining soniyalardagi davomiyligini hamda kesh log satrlarini (masalan, `Cache not found` yoki `Cache restored from key`) shu yerga yuboring.

Quyidagi tartibda yuborsangiz, tayyor hisobot jadvali va tahlilini darhol tuzib beraman:

* **1-run (keshsiz):** `Install dependencies` vaqti (masalan, `28s`) va logdagi kesh haqidagi satr.
* **2-run (kesh yoqilgan):** `Install dependencies` vaqti (masalan, `6s`) va logdagi `Cache restored from key` satri.
* **Qo‘shimcha (ixtiyoriy):** Qaysi Python versiyasi (`3.10`, `3.11` yoki `3.12`) yoki job ko‘rib chiqilayotgani.

Ma'lumotlarni kutyapman.
