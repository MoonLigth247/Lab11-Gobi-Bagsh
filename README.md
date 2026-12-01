# Lab 11: Mutation Testing with PIT

## Оюутны мэдээлэл

- **Овог нэр:** Н.Мөнхбаяр

- **Оюутны код:** B242270058

- **java -version:** 

debain13@debian:~/Lab11-Gobi-Bagsh/starter/lab11-pit$ java -version

openjdk version "21.0.13" 2026-10-20

OpenJDK Runtime Environment (build 21.0.13+9-1-deb13u2-Debian)

OpenJDK 64-Bit Server VM (build 21.0.13+9-1-deb13u2-Debian, mixed mode, sharing)

- **mvn -version:**

debain13@debian:~/Lab11-Gobi-Bagsh/starter/lab11-pit$ mvn -version

Apache Maven 3.9.9

Maven home: /usr/share/maven

Java version: 17.0.21, vendor: Eclipse Adoptium, runtime: /usr/lib/jvm/temurin-17-jdk-amd64

Default locale: en_US, platform encoding: UTF-8

OS name: "linux", version: "6.12.117+deb13-amd64", arch: "amd64", family: "unix"


## 1. Эхний хэмжилт ба зөрүүний тайлбар

### JaCoCo (Line Coverage)
- **Line Coverage:** 100% (25/25)
- **Branch Coverage:** 38/41
- `results/jacoco-start.csv` файлаас үзэхэд `LINE_MISSED=0`, `LINE_COVERED=25` байна.

### PIT (Mutation Coverage)
- **Generated:** 63 mutations
- **Killed:** 17 (27%)
- **Test Strength:** 27%
- Гаралтын файл: `results/pit-start.txt`

### Зөрүүний тайлбар
Line coverage 100% байсан ч mutation coverage ердөө **27%** байсан нь тестийн багцын assertion-ууд хэт сул байгааг харуулж байна. Анхны тестүүд нь зөвхөн `assertNotNull`, `assertTrue(муж)` зэрэг сул шалгалтууд хийсэн тул кодын мөрүүд гүйцэтгэгдэж байгаа ч, мутацилагдсан кодын буруу зан төлөвийг илрүүлж чадахгүй байна.

---

## 2. Хэсэг A: Амьд үлдсэн (SURVIVED) мутантуудын ангилал

`results/pit-start.txt` файлын дагуу анхны хэмжилтэд **46 мутант** амьд үлдсэн. PIT тайланд SURVIVED гэж тэмдэглэгдсэн мутантуудыг мөр, мутацийн төрлөөр нь дараах байдлаар ангилав (нийт 46):

| Мөр | Мутацийн төрөл (PIT mutator) | Ангилал | Арга хэмжээ |
| :--- | :--- | :--- | :--- |
| 20 | `ConditionalsBoundaryMutator` (score < 0 → score <= 0) | Тест дутуу | `letterGrade(-0.01)` болон `letterGrade(-1)` зааг тест нэмнэ |
| 20 | `RemoveConditionalMutator_EQUAL_IF` (score < 0 бүхэлдээ хасагдах) | Тест дутуу | Сөрөг онооны тест нэмнэ |
| 23 | `ConditionalsBoundaryMutator` (score >= 90 → score > 90) | Тест дутуу | `letterGrade(90)` → "A" гэж шалгана |
| 24 | `ConditionalsBoundaryMutator` (score >= 80 → score > 80) | Тест дутуу | `letterGrade(80)` → "B" гэж шалгана |
| 25 | `ConditionalsBoundaryMutator` (score >= 70 → score > 70) | Тест дутуу | `letterGrade(70)` → "C" гэж шалгана |
| 26 | `ConditionalsBoundaryMutator` (score >= 60 → score > 60) | Тест дутуу | `letterGrade(60)` → "D" гэж шалгана |
| 27 | `RemoveConditionalMutator_ORDER_IF` (score >= 60 салаа хасагдах) | Тест дутуу | `letterGrade(60)` → "D" гэж шалгана |
| 36 | `EmptyObjectReturnValsMutator` (return "A" → return "") | Тест дутуу | `assertEquals("A", ...)` яг утга шалгана |
| 38 | `PrimitiveReturnsMutator` (return 4 → return 0) | Тест дутуу | `assertEquals(4.0, gpa({95}), ...)` |
| 40 | `PrimitiveReturnsMutator` (return 3 → return 0) | Тест дутуу | `assertEquals(3.0, gpa({85}), ...)` |
| 44 | `PrimitiveReturnsMutator` (return 2 → return 0) | Тест дутуу | `assertEquals(2.0, gpa({75}), ...)` |
| 48 | `PrimitiveReturnsMutator` (return 1 → return 0) | Тест дутуу | `assertEquals(1.0, gpa({65}), ...)` |
| 51 | `ConditionalsBoundaryMutator` (gpa >= 3.8 → gpa > 3.8) | Тест дутуу | `scholarship(3.8, 15, false)` → 100 |
| 52 | `ConditionalsBoundaryMutator` (credits >= 15 → credits > 15) | Тест дутуу | `scholarship(3.8, 15, false)` → 100 |
| 52 | `ConditionalsBoundaryMutator` (gpa >= 3.4 → gpa > 3.4) | Тест дутуу | `scholarship(3.4, 12, false)` → 70 |
| 52 | `RemoveConditionalMutator_ORDER_ELSE` (credits >= 12 салаа хасагдах) | Тест дутуу | `scholarship(3.4, 12, false)` → 70 |
| 53 | `ConditionalsBoundaryMutator` (gpa >= 3.0 → gpa > 3.0) | Тест дутуу | `scholarship(3.0, 0, false)` → 50 |
| 53 | `RemoveConditionalMutator_ORDER_IF` (gpa >= 3.0 салаа хасагдах) | Тест дутуу | `scholarship(3.0, 0, false)` → 50 |
| 54 | `PrimitiveReturnsMutator` (return 100 → return 0) | Тест дутуу | `assertEquals(100, ...)` яг утга шалгана |
| 54 | `PrimitiveReturnsMutator` (return 70 → return 0) | Тест дутуу | `assertEquals(70, ...)` яг утга шалгана |
| 54 | `PrimitiveReturnsMutator` (return 50 → return 0) | Тест дутуу | `assertEquals(50, ...)` яг утга шалгана |

**Ангиллын үндэслэл:**
- Бүх 46 мутант **"Тест дутуу"** гэж ангилагдсан, учир нь эдгээр өөрчлөлт нь програмын бодит зан төлөвийг өөрчилдөг (жишээ нь, зааг утгын тэгш байдал алдагдах, буцаах утга 0 болох). Анхны тестүүд нь `assertNotNull` болон `assertTrue(муж)` ашигласан тул эдгээрийг илрүүлж чадаагүй.
- PIT-ийн built-in filter-үүд (Trivial return vals, Equals shortcut) аль хэдийн зарим equivalent мутантыг хассан тул үлдсэн 46 нь бүгд бодит тест дутууг заасан.

---

## 3. Хэсэг B: Тестүүдийг хүчтэй болгох явц

### B1: Assertion-уудыг яг утга болгох
`assertNotNull`, `assertTrue(муж)` шалгалтуудыг `assertEquals` болгож өөрчилсөн.
- `letterGrade(95)` → `assertEquals("A", ...)`
- `gpa({95, 85})` → `assertEquals(3.5, ...)`
- `scholarship(3.9, 16, false)` → `assertEquals(100, ...)`

**B1-ийн дараах хэмжилт (`results/pit-B1.txt`):**
- **Generated:** 63 mutations
- **Killed:** 50 (79%)
- **Test Strength:** 79%
- *Ажиглалт:* Assertion-уудыг яг утга болгосноор ихэнх `return value` мутантууд (36, 38, 40, 44, 48, 54-р мөр) аглагдсан. Гэвч `ConditionalsBoundaryMutator` (boundary) мутантууд 23–27, 51–53-р мөрөнд хэвээр үлдсэн.

### B2: Зааг утгын тестүүд нэмэх
Дараах зааг утгуудад зориулсан тестүүдийг нэмсэн:
- `letterGrade`: 90, 89.99, 80, 79.99, 70, 69.99, 60, 59.99, 0, 100
- `gpa`: A, B, C, D, F бүх үсгэн дүнг тус тусад нь болон холимог байдлаар шалгах
- `scholarship`: (3.8, 15), (3.79, 15), (3.8, 14), (3.4, 12), (3.39, 12), (3.4, 11), (3.0, 0), (2.99, 100), (4.0, 15), (0.0, 0)

**B2-ийн дараах эцсийн хэмжилт (`results/pit-B2.txt`):**
- **Generated:** 63 mutations
- **Killed:** 63 (100%)
- **Test Strength:** 100%
- *Ажиглалт:* Зааг утгын тестүүд нэмснээр бүх `ConditionalsBoundaryMutator`, `RemoveConditionalMutator` мутантууд амжилттай аглагдсан. Мутацийн хамралт 100% болсон.

### Хэмжилтийн хураангуй хүснэгт
| Хэмжилт | Файл | Generated | Killed | Mutation Coverage | Test Strength |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Эхлэл | `results/pit-start.txt` | 63 | 17 | 27% | 27% |
| B1 дараа | `results/pit-B1.txt` | 63 | 50 | 79% | 79% |
| B2 дараа (эцсийн) | `results/pit-B2.txt` | 63 | 63 | **100%** | **100%** |

---

## 4. Хэсэг C: Гар мутацийн туршилт ба Equivalent мутант

### 4.1 Гар мутацийн туршилт
- **Мутаци:** `ScholarshipCalculator.java`-ийн 51-р мөрөнд `if (gpa >= 3.8 && credits >= 15)` гэснийг `if (gpa > 3.8 && credits >= 15)` болгож өөрчилсөн.
- **Үр дүн (`results/mvn-test-manual-mutant.txt`):**
  ```text
  ScholarshipCalculatorTest.scholarship_boundaryValues:80 expected: <100> but was: <70>

## 5. Дүгнэлт

Line coverage нь тестийн үед кодын мөр хэдэн хувь нь гүйцэтгэгдсэнийг хэмждэг бол mutation score нь кодод санаатайгаар оруулсан алдаа (мутант)-ыг тест хэдэн хувьд нь илрүүлж унадгийг хэмждэг. Манай starter багц JaCoCo-гоор 100% (25/25) мөр хамарсан ч PIT-ээр 63 мутантын ердөө 17 нь (27%) алагдсан нь мөр гүйцэтгэгдсэн ч assertion нь утгыг шалгаагүй бол алдаа илрэхгүй гэдгийг харуулав. Assertion-уудыг яг утга болгосноор (B1) оноо 79% болж return value мутантууд алагдсан бол, зааг утгын тест нэмснээр (B2) 100% (63/63) болж boundary болон conditional мутантууд алагдсан. Гар мутант (`gpa >= 3.8` → `gpa > 3.8`) `scholarship_boundaryValues` тестээр унасан нь B2-ийн тестүүд бодит алдааг барьж байгааг баталгаажуулав. AI-аар тест бичүүлбэл ихэвчлэн хэвийн (happy path) тохиолдлыг хамарсан, coverage өндөр боловч assertion сул, зааг утга дутуу тест гардаг. Тиймээс тест "ногоон" байгаа, coverage өндөр байгаа нь тестийн чанарыг баталдаггүй. Mutation score нь тест үнэхээр алдаа барьж чадаж байгааг тоогоор шалгаж, амьд үлдсэн мутантаар дутууг нь заадаг тул AI-ийн бичсэн тестийг заавал PIT-ээр өөрөө ажиллуулж шалгах хэрэгтэй.

## 6 screenshot(folder)
pit-test.png
jacoco.png
full-pit-test.png
