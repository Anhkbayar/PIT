# Lab11 — PIT тестийн чанар хэмжих

- Оюутан: Z.Ankhbayar
- Код: B232270029

## Орчин

```
$ java -version
openjdk version "25.0.5.1" 2026-11-17
OpenJDK Runtime Environment (build 25.0.5.1+2-1-26.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 25.0.5.1+2-1-26.04.1-Ubuntu, mixed mode, sharing)

$ mvn -version
Apache Maven 3.9.12
Maven home: /usr/share/maven
Java version: 25.0.5.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-25-openjdk-amd64
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "7.0.0-44-generic", arch: "amd64", family: "unix"
```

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

## Хэсэг B: Тестүүдийг хүчтэй болгох

| Хэмжилт | Тестэд хийсэн өөрчлөлт | PIT-ийн мөр | Test Strength | Нотолгоо |
|---|---|---|---|---|
| Эхлэл | Starter багц | `>> Generated 63 mutations Killed 17 (27%)` | 27% | [`results/pit-start.txt`](results/pit-start.txt) |
| B1-ийн дараа | Сул assertion-уудыг `assertEquals` болгосон (оролт хэвээр) | `>> Generated 63 mutations Killed 45 (71%)` | 71% | [`results/pit-B1.txt`](results/pit-B1.txt) |
| B2-ийн дараа (эцсийн) | Зааг утгын тест нэмсэн | `>> Generated 63 mutations Killed 63 (100%)` | 100% | [`results/pit-B2.txt`](results/pit-B2.txt) |

### B1: яг утгын assertion

`assertNotNull` болон мужийн `assertTrue`-г яг утгын `assertEquals` болгоход шинэ оролт нэмэлгүйгээр 28 мутант нэмж устсан (17 → 45). Үлдсэн 18 нь 20–26 ба 48–54-р мөрийн харьцуулалтууд: 13 нь «changed conditional boundary», 5 нь «removed conditional - replaced comparison check with true». Эдгээрийг илрүүлэх оролт тестэд байгаагүй.

### B2: зааг утгын тест

- `letterGrade`: 100, 90/89.99, 80/79.99, 70/69.99, 60/59.99, 0
- `scholarship`: 3.8/3.79 ба кредит 15/14; 3.4/3.39 ба кредит 12/11; 3.0/2.99; хүчинтэй хязгаар gpa 0, 4.0, кредит 0; хүчингүй gpa −0.1
- `gpa`: A, B, C, D, F дүн тус бүрийг дангаар нь

Үлдсэн 18 мутант бүгд устсан (45 → 63). JaCoCo-ийн Branch Coverage мөн 38/41-ээс 41/41 болсон.

## Хэсэг C: Гараар нэг мутант — PIT-гүйгээр

### Гар мутант: `gpa >= 3.8` → `gpa > 3.8`

`scholarship()`-ийн 52-р мөрийг гараар өөрчилж `mvn -B test` ажиллуулахад 31 тестээс 1 нь унаж, мутант **баригдсан**.

- **Унасан тест:** `ScholarshipCalculatorTest.scholarship_boundaries(double, int, int)[1]` (оролт `3.8, 15`, хүлээсэн 100)
- **Алдааны мөр:**

```
[ERROR]   ScholarshipCalculatorTest.scholarship_boundaries:92 expected: <100> but was: <70>
```

`gpa` яг 3.8 үед мутант код эхний нөхцөлийг алгасаж 70 буцаадаг тул зааг тест үүнийг илрүүлсэн. Дараа нь `git restore src/main`-ээр буцаасан; мутацитай код commit хийгдээгүй.

### Өөрийн зохиосон equivalent мутант

`gpa()`-ийн 31-р мөр:

```java
if (scores == null || scores.length == 0)   // эх код
if (scores == null || scores.length <= 0)   // мутант
```

Java-д массивын урт хэзээ ч сөрөг байдаггүй тул `scores.length <= 0` нь зөвхөн урт 0 үед үнэн болж, `scores.length == 0`-тэй бүх боломжит оролт дээр ижил үр дүн өгнө. Эх код ба мутантыг ялгах оролт байхгүй учраас ямар ч тест үүнийг барьж чадахгүй.

Түр өөрчилж ажиллуулахад 31 тест бүгд давсан (дараа нь `git restore src/main`-ээр буцаасан). Тест давсан нь дангаараа equivalent гэдгийг батлахгүй; баталгаа нь дээрх үндэслэл юм.

## Дүгнэлт

Starter буюу эхлэл дээр Line Coverage 100%-тай байсан ч mutation score нь ердөө 27% (17/63) байсан тул өндөр coverage нь тест сайн гэдгийг батлахгүй. Coverage нь код ажилласныг харуулдаг бол mutation testing нь кодод алдаа орвол тест унаж чадах эсэхийг шалгадаг. Шинэ оролт нэмэлгүй, сул assertion-уудыг яг утгын `assertEquals` болгоход score 71% (45/63), дараа нь зааг утга болон хүчингүй оролтын тест нэмэхэд 100% (63/63) болсон. AI-аар бичүүлсэн тест алдаагүй ажиллаж, өндөр coverage өгөөд итгэл төрүүлэхүйц харагдсан ч `assertNotNull` шиг сул шалгалттай эсвэл зааг утгыг орхисон байж болох тул ногоон build болон coverage-д нь найдаж болохгүй. Mutation score нь ийм тест үнэхээр алдаа барьдаг эсэхийг хэн бичсэнээс үл хамааран бодитоор хэмжиж, амьд мутант бүрээр аль мөрөнд ямар шалгалт дутууг заадаг. Гэхдээ AI хүлээгдэх утгыг спецификацаас бус кодын одоогийн үр дүнгээс авбал кодын алдааг «зөв» гэж батлаад score өндөр хэвээр байж болзошгүй тул хүлээгдэх утгуудыг хүн спецификацтай тулгаж шалгах ёстой. Мөн `scores.length <= 0` шиг equivalent мутантыг ямар ч тест ялгаж чадахгүй тул амьд үлдсэн мутант бүрийг тестийн дутагдал уу, эсвэл equivalent уу гэдгийг шинжлэх шаардлагатай.
