# Lab11 — PIT тестийн чанар хэмжих

- Оюутан: Z.Ankhbayar
- Код: B232270029

## Алхам 1: Starter төсөл ба хоёр хэмжилт

### JaCoCo

- Line Coverage: **25/25 (100%)**
- Branch Coverage: **38/41 (92%)**

![JaCoCo эхний тайлан](docs/jacoco-start.png)

Нотолгоо: [`results/mvn-verify-start.txt`](results/mvn-verify-start.txt), [`results/jacoco-start.csv`](results/jacoco-start.csv)

### PIT (STRONGER операторууд)

```
>> Generated 63 mutations Killed 17 (27%)
```

Нотолгоо: [`results/pit-start.txt`](results/pit-start.txt)

### Эхний ажиглалт

Line Coverage 100% боловч Mutation Coverage ердөө 27% (63 мутантаас 46 нь амьд үлдсэн): тестүүд бүх мөрийг ажиллуулдаг ч үр дүнг нь бараг шалгадаггүй. `assertNotNull`, `0 <= gpa <= 4` зэрэг сул assertion-ууд буруу үсгэн дүн, буруу голч, буруу тэтгэлгийн хувь буцсан ч давна. Иймд Line Coverage нь код **ажилласныг** л харуулдаг, харин Mutation Coverage нь тест алдааг **илрүүлж чадах эсэхийг** хэмждэг.

## Хэсэг A: Амьд мутантуудыг ангилах

Starter багц дээр 63 мутантаас **46 нь SURVIVED**.

| Мөр | Мутаци (PIT-ийн тайлбар) | Тоо | Ангилал | Арга хэмжээ (нэмэх тест) |
|---|---|---|---|---|
| 20 | changed conditional boundary (`score < 0` → `<= 0`; `score > 100` → `>= 100`) | 2 | Тест дутуу (зааг) | `letterGrade(0)` = "F", `letterGrade(100)` = "A" |
| 23 | changed conditional boundary (`>= 90` → `> 90`) | 1 | Тест дутуу (зааг) | `letterGrade(90)` = "A", `letterGrade(89.99)` = "B" |
| 24 | changed conditional boundary (`>= 80` → `> 80`) | 1 | Тест дутуу (зааг) | `letterGrade(80)` = "B", `letterGrade(79.99)` = "C" |
| 25 | changed conditional boundary (`>= 70` → `> 70`) | 1 | Тест дутуу (зааг) | `letterGrade(70)` = "C", `letterGrade(69.99)` = "D" |
| 26 | changed conditional boundary (`>= 60` → `> 60`) | 1 | Тест дутуу (зааг) | `letterGrade(60)` = "D", `letterGrade(59.99)` = "F" |
| 23–26 | removed conditional - replaced comparison check with true / false (мөр бүрд 2) | 8 | Тест дутуу (сул assertion) | `assertNotNull`-ийг `assertEquals`-ээр солих |
| 23–27 | replaced return value with "" (`letterGrade`, мөр бүрд 1) | 5 | Тест дутуу (сул assertion) | "A", "B", "C", "D", "F"-ийг `assertEquals`-ээр шалгах |
| 36 | Changed switch default to be first case | 1 | Тест дутуу (сул assertion) | F дүнгийн голч: `gpa({40})` = 0.0 |
| 38, 40 | Replaced double addition with subtraction (B: `+= 3`, D: `+= 1`) | 2 | Тест дутуу (сул assertion) | `gpa({85})` = 3.0, `gpa({65})` = 1.0 |
| 44 | replaced double return with 0.0d (`gpa`) | 1 | Тест дутуу (сул assertion) | `gpa({95, 85})` = 3.5 |
| 48 | changed conditional boundary (`gpa < 0` → `<= 0`; `credits < 0` → `<= 0`) | 2 | Тест дутуу (зааг) | `scholarship(0.0, 10, false)` = 0, `scholarship(3.0, 0, false)` = 50 |
| 48 | removed conditional - replaced comparison check with true (`gpa < 0` шалгалт) | 1 | Тест дутуу (оролтын тест алга) | `scholarship(-0.1, 10, false)` → `IllegalArgumentException` |
| 51 | removed conditional - replaced equality check with true / false (`hasViolation`) | 2 | Тест дутуу (сул assertion) | `scholarship(4.0, 20, true)` = 0; зөрчилгүй үед `scholarship(3.8, 15, false)` = 100 |
| 52 | changed conditional boundary (`gpa >= 3.8` → `>`; `credits >= 15` → `>`) | 2 | Тест дутуу (зааг) | `scholarship(3.8, 15, false)` = 100 |
| 52 | removed conditional - replaced comparison check with true / false (хоёр нөхцөл тус бүр 2) | 4 | Тест дутуу (сул assertion) | `(3.8, 15)` = 100, `(3.79, 15)` = 70, `(3.8, 14)` = 70 |
| 52 | replaced int return with 0 (`return 100`) | 1 | Тест дутуу (сул assertion) | `(3.8, 15)` = 100 |
| 53 | changed conditional boundary (`gpa >= 3.4` → `>`; `credits >= 12` → `>`) | 2 | Тест дутуу (зааг) | `(3.4, 12)` = 70 |
| 53 | removed conditional - replaced comparison check with true / false (хоёр нөхцөл тус бүр 2) | 4 | Тест дутуу (сул assertion) | `(3.4, 12)` = 70, `(3.39, 12)` = 50, `(3.4, 11)` = 50 |
| 53 | replaced int return with 0 (`return 70`) | 1 | Тест дутуу (сул assertion) | `(3.4, 12)` = 70 |
| 54 | changed conditional boundary (`gpa >= 3.0` → `> 3.0`) | 1 | Тест дутуу (зааг) | `(3.0, 0)` = 50 |
| 54 | removed conditional - replaced comparison check with true / false | 2 | Тест дутуу (сул assertion) | `(3.0, 0)` = 50, `(2.99, 20)` = 0 |
| 54 | replaced int return with 0 (`return 50`) | 1 | Тест дутуу (сул assertion) | `(3.0, 0)` = 50 |

### Ангиллын үндэслэл

- **Тест дутуу (зааг):** харьцуулалтын тэмдэг өөрчлөгдөхөд яг зааг утга дээрх үр дүн эсвэл exception өөрчлөгддөг боловч starter багц тэр утгыг шалгаагүй (эсвэл үр дүнг нь нарийн шалгаагүй) тул тест дутуу.
- **Тест дутуу (сул assertion):** эдгээр өөрчлөлт буцаах дүн, голч эсвэл тэтгэлгийн хувийг өөрчилдөг боловч `assertNotNull` болон мужийн шалгалт буруу утгыг ч зөвшөөрдөг тул тест дутуу.
- **Тест дутуу (оролтын тест алга):** `gpa < 0` шалгалтгүй бол сөрөг голч exception шидэхээ больдог тул зан төлөв өөрчлөгдөх боловч starter багцад сөрөг голчийн тест байхгүй.
- **Equivalent: 0.** 46 мутант бүрд эх кодоос өөр үр дүн өгөх оролт байгаа тул нэгийг нь ч equivalent гэж ангилаагүй (хүснэгтийн төрлийн оролтуудтай түр туршилтын тестээр PIT 63/63 мутантыг устгасан; энэ тест репод ороогүй).
