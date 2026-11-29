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
