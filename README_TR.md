<p align="right"><a href="https://github.com/enesthedev/spring-midterm-assignment/blob/master/README.md" title="View this page in English" target="_blank">English</a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.svg">
    <img src=".github/assets/logo.svg" alt="Spring Midterm Assignment logosu" width="160">
  </picture>
</p>

<h1 align="center">Spring Boot Vize Ödevi</h1>

<p align="center">
  Altı metin, sayı ve matematik sorusunu çözen küçük bir Spring Boot web servisi.
</p>

<p align="center">
  <a href="#sorular">Sorular</a> ·
  <a href="#uç-noktalar">Uç noktalar</a> ·
  <a href="#gereksinimler">Gereksinimler</a> ·
  <a href="#başlarken">Başlarken</a> ·
  <a href="#proje-yapısı">Proje yapısı</a>
</p>

Medipol Üniversitesi'nde Serkan İŞLEYEN tarafından vize değerlendirmesi için verilen ödevdir. Öğretim görevlisinin her sorusu, JSON dönen bir `GET` uç noktasıdır. Uç noktalar Swagger UI'da belgelenmiştir ve oradan denenebilir; `/` adresindeki başlangıç sayfasında Swagger UI bağlantısı vardır.

## Sorular

Öğretim görevlisinin verdiği sorular aşağıdadır.

| Puan | Soru |
|---|---|
| 10 | Verilen cümleyi boşluk karakterine göre bölün ve kelimeleri liste olarak dönün. |
| 10 | Cümledeki en uzun kelimeyi ve uzunluğunu dönün. |
| 10 | Verilen sayıyı ters çevirin ve yeni sayıyı eski sayıyla birlikte dönün. |
| 35 | Verilen eleman sayısı kadar sayıdan oluşan tek boyutlu bir dizi oluşturun. Dizinin elemanlarını 1-9 arasındaki sayılardan rastgele atayın. Bu dizideki tek sayıları 2. satıra, çift sayıları 3. satıra atayarak üç diziyi de dönün. |
| 10 | Yarıçapı ve yüksekliği verilen koninin hacmini virgülden sonra 2 basamak hassasiyetle dönün. |
| 25 | Verilen i sayısına kadar (i dahil) olan sayıların faktöriyel değerlerini (özyinelemeli yöntemle hesaplamak +5 puan) oluşturacağınız factorial.txt dosyasına satır satır yazın. İşlemin sonucunu (başarılı / başarısız) ve dosyanın adresini dönün. |

## Uç noktalar

| Soru | Metot ve yol | Parametreler |
|---|---|---|
| Cümleyi bölme | `GET /string/split` | `text`, isteğe bağlı `separator` (varsayılan: boşluk) |
| En uzun kelime | `GET /string/longest` | `text` |
| Sayıyı ters çevirme | `GET /number/reverse` | `number` |
| Tek ve çift sayılara ayrılan rastgele dizi | `GET /math/array/create/random` | `number` (dizi uzunluğu) |
| Koni hacmi | `GET /math/cone` | `r`, `h` |
| Faktöriyelleri dosyaya yazma | `GET /math/factorial` | `number` |

- Her yanıtta `message` ve `code` alanı bulunur (başarılıysa `200`, hata varsa `500`).
- Faktöriyel uç noktası `BigInteger` değerler kullanır ve bunları uygulamanın çalıştığı dizine göre `src/main/resources/static/faktoriyel.txt` dosyasına yazar. Yanıtta durum ve dosyanın tam yolu yer alır.
- Koni hacmi iki ondalık basamağa yukarı yuvarlanır (half up).

## Gereksinimler

| Araç | Sürüm |
|---|---|
| JDK | 17 (`pom.xml` içinde `java.version` olarak tanımlı). Spring Boot 2.7.5'in getirdiği Lombok sürümü JDK 21 ile derlenmiyor. |
| Maven | Gerekmez, Maven wrapper (`mvnw`) projeyle birlikte gelir |
| Spring Boot | 2.7.5 |
| Swagger | Springfox 3.0.0 |
| Lombok | Sürümü Spring Boot belirler |

## Başlarken

1. Depoyu klonlayın.
2. Uygulamayı başlatın:

   ```bash
   ./mvnw spring-boot:run
   ```

   Windows'ta `./mvnw` yerine `mvnw.cmd` kullanın.

3. Başlangıç sayfası için `http://localhost:8080/`, uç noktaları denemek için `http://localhost:8080/swagger-ui/` adresini açın.

Diğer komutlar:

```bash
./mvnw test      # testleri çalıştırır
./mvnw package   # jar dosyasını target/ altına derler
```

## Proje yapısı

```text
src/main/java/com/medipol/h5210017/midterm/
  config/        Swagger ayarları ve / adresinden index.html'e yönlendirme
  controller/    metin, sayı ve matematik uç noktaları
  model/         yanıt modelleri ve rastgele dizi
  repository/    faktöriyel sonuçlarını tutar
  service/       her sorunun iş mantığı
  util/          metin, matematik ve dosya yardımcıları, yanıt sabitleri
src/main/resources/static/index.html   Swagger UI bağlantılı başlangıç sayfası
```
