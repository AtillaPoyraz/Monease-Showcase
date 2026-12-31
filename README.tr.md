<div align="center">

<img src="assets/monease-icon.png" alt="Monease uygulama logosu" width="180" />

# Monease 2.0

### Paranı yönet. Kontrol sende.

![Platform](https://img.shields.io/badge/Platform-iOS-152238?style=for-the-badge&logo=apple&logoColor=white)
![Durum](https://img.shields.io/badge/Durum-%C4%B0ncelemeye%20G%C3%B6nderildi-D97706?style=for-the-badge)
![Yerel veri](https://img.shields.io/badge/Veri-Yerel%20%C3%96ncelikli-166853?style=for-the-badge)

[English](README.md) · [Türkçe](README.tr.md) · [Geliştirme günlüğü](DEVLOG.tr.md) · [Gizlilik politikası](https://github.com/AtillaPoyraz/monease-site/blob/main/privacy-tr.html) · [Destek](https://github.com/AtillaPoyraz/monease-site/blob/main/support-tr.html)

</div>

## Proje hakkında

Monease 2.0, kişisel finans yönetimi için bağımsız olarak geliştirdiğim yerel bir iPhone uygulamasıdır. Manuel girilen gelir ve giderleri, bütçeleri, düzenli ödemeleri, nakit akışı senaryolarını ve harcama analizlerini yerel öncelikli bir deneyimde birleştirir.

2.0 sürümü eski Flutter uygulamasından farklı olarak yerel SwiftUI mimarisiyle geliştirilmiştir. Tasarımın odağında şeffaflık ve kullanıcı kontrolü vardır: banka bağlantısı gerekmez, tahminler kullanıcının kendi kayıtlarına dayanır.

<div align="center">

| Desteklenen para birimi | Tahmin dönemleri | Uygulama dilleri |
| :---: | :---: | :---: |
| **7** | **7 / 30 / 90 gün** | **Türkçe / English** |

</div>

## Ürün özellikleri

| Alan | Deneyim |
| --- | --- |
| İşlemler | Gelir/gider kaydetme, kategorilere ayırma, düzenleme, geçmişi inceleme; özel kategoriler ve hızlı kayıt akışı. |
| Akıllı bütçe analizi | Kategori limitlerini ve harcamaları izleme; yeterli veri olduğunda limite yakın veya tahmini limit aşımı olan kategorileri belirleme. |
| Düzenli faturalar ve planlama | Planlanan ödemeleri, beklenen gelirleri ve yaklaşan fatura dönemlerini düzenleme. |
| Akıllı fatura eşleştirme | Planlanan ödemeye karşılık gelebilecek mevcut giderleri önerme; kullanıcı onayıyla bağlayarak çift sayımı önleme. |
| Nakit akışı tahmini | Kayıtlı bakiye ve güvenlik payıyla 7, 30 veya 90 günlük temkinli ve beklenen gelir dahil senaryoları inceleme. |
| Harcama analizi ve Koç | Harcama eğilimlerini karşılaştırma; bütçe ve yaklaşan faturalar için yerel, kural tabanlı çalışma göstergeleri. |
| Çoklu para birimi ve dil | TRY, USD, EUR, GBP, CHF, CAD ve AUD için ayrı yerel kayıt defterleri; Türkçe/İngilizce dil seçimi. |
| Gizlilik ve Premium | Uygulama içi gizlilik merkezi, isteğe bağlı Premium özellikleri, RevenueCat ve App Store üzerinden satın alma geri yükleme ve erişim yönetimi. |

## Mühendislik odağı — Akıllı Fatura Eşleştirme

Manuel kaydedilmiş bir gider, yaklaşan düzenli bir faturaya karşılık gelebilir. İki kaydı birbirinden bağımsız çıkışlar olarak saymak nakit akışı tahminini bozabilir. Uygulama tutar, kategori ve tarih bilgilerine göre eşleşme adaylarını sıralar; gerçek bir banka ödemesi oluşturmaz veya doğrulamaz.

```mermaid
flowchart LR
    A["Planlanan fatura dönemi"] --> B["Aday sıralama"]
    C["Mevcut gider kayıtları"] --> B
    B --> D["Önerilen eşleşmeler"]
    D --> E{"Kullanıcı onaylıyor mu?"}
    E -->|Evet| F["Fatura ile gider bağlantısını kaydet"]
    E -->|Hayır| G["Kayıtları değiştirme"]
    F --> H["Bağlı ödemeyi ikinci kez sayma"]
```

Bağlantı kullanıcı kontrolündedir ve geri alınabilir. Aday önerileri, fatura dönemi kontrolü ve kalıcı eşleştirme ayrı sorumluluklar olarak ele alınır; öneriler kayıt defterini sessizce değiştirmez.

## Mühendislik odağı — Nakit Akışı Senaryoları

Tahmin motoru kayıtlı nakit profilini, işlem geçmişini, planlanan ödemeleri, beklenen gelirleri ve onaylı fatura eşleşmelerini birlikte değerlendirir. **Temkinli senaryoda** beklenen gelirler hesaba katılmaz; isteğe bağlı **beklenen gelir dahil senaryoda** bu kayıtlar hesaplamaya eklenir. Her ikisi de doğrulanmış banka bakiyesi değil, tahmindir.

- 7 günlük tahmin Premium gerektirmez; 30 ve 90 günlük genişletilmiş görünüm Premium erişim politikasına tabidir.
- 30 günlük harcanabilir tutar tahmini, beklenen gelirleri saymadan planlanan ödemeleri ve yapılandırılan güvenlik payını çıkarır.
- Para birimlerinin kayıt defterleri ayrıdır; para birimi değiştirildiğinde kayıtlar otomatik dönüştürülmez veya birleştirilmez.

## Sistem mimarisi

Aşağıdaki genel mimari güncel yerel geliştirme kaynaklarını temel alır; özel algoritma ayrıntıları, hizmet yapılandırması ve erişim anahtarları paylaşılmaz.

```mermaid
flowchart TD
    A["SwiftUI · başlangıç ve beş ana sekme"] --> B["İşlemler ve bütçeler"]
    A --> C["Fatura ve gelir planlama"]
    A --> D["Ana sayfa ve analiz"]
    A --> E["Ayarlar ve gizlilik merkezi"]
    B --> F["SwiftData · ayrı para birimi defterleri"]
    C --> F
    F --> G["Planlama ve ödeme eşleştirme"]
    F --> H["Tahmin ve bütçe motorları"]
    G --> H
    H --> I["Swift Charts ve hesaplanan göstergeler"]
    D --> I
    A --> J["RevenueCat SDK / App Store satın alma"]
    J --> K["Üyelik durumu ve Premium politikası"]
    K --> A
```

| Katman | Uygulama yaklaşımı |
| --- | --- |
| Yerel arayüz | Swift, SwiftUI ve Swift Charts; başlangıç deneyimi, ana sayfa, işlem listesi, planlama, analiz ve ayarlar. |
| Veri kalıcılığı | Para birimine göre ayrılan SwiftData model container'ları; işlemler, bütçeler, düzenli faturalar, beklenen gelirler, nakit profilleri ve ödeme bağlantıları. |
| Parasal temsil | Saklanan tutarların en küçük para birimiyle tamsayı olarak tutulması, ondalık duyarlı biçimleme ve tahminde sınır kontrollü aritmetik. |
| Planlama ve eşleştirme | Takvim tabanlı fatura dönemleri, aday sıralama ve kullanıcının onayladığı fatura-gider bağlantıları. |
| Analitik | Ayrı bütçe, tahmin, harcama eğilimi ve kural tabanlı Koç motorları; hesaplama ile sunumun modüler ayrımı. |
| Abonelik katmanı | RevenueCat satış seçeneklerini, satın alma ve geri yüklemeyi yönetir; ayrı erişim politikası Premium özelliklerini sınırlar ve test/üretim yapılandırmasını ayırır. |
| Yerelleştirme ve gizlilik | Türkçe/İngilizce metinler, yerel tercihler, gizlilik manifestosu, uygulama içi gizlilik merkezi ve HTTPS politika/destek bağlantıları. |

## Mühendislik kalitesi ve tasarım kararları

- **Yerel öncelikli kayıtlar:** Finans kayıtları cihazda saklanır; farklı birimlerdeki tutarların karışmaması için ayrı para birimi defterleri kullanılır.
- **Banka entegrasyonu yok:** Uygulama banka hareketlerini doğrulamaz ve ödeme gerçekleştirmez. Tahminler manuel kayıtlara dayanır.
- **Abonelik ve finans verilerinin ayrımı:** RevenueCat abonelikle ilgili bilgileri işler; manuel finans kayıtları bu sisteme gönderilmez.
- **Açık kullanıcı onayı:** Önerilen fatura eşleşmeleri otomatik olarak onaylanmış ödeme sayılmaz.
- **Doğrulama:** Özel geliştirme kaynaklarında parasal aritmetik, kalıcılık, tahmin davranışı, bütçe durumu, eşleştirme, özel kategoriler, Premium yapılandırması, onboarding ve yayın hazırlığı için bağımsız regresyon kontrolleri bulunur. Bu kontrollerin varlığı güncel sürümde yeniden bağımsız test yapıldığı anlamına gelmez.

## Teknoloji altyapısı

![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white) ![SwiftUI](https://img.shields.io/badge/SwiftUI-007AFF?style=flat-square&logo=swift&logoColor=white) ![SwiftData](https://img.shields.io/badge/SwiftData-147EFB?style=flat-square&logo=apple&logoColor=white) ![Swift Charts](https://img.shields.io/badge/Swift%20Charts-152238?style=flat-square&logo=apple&logoColor=white) ![RevenueCat](https://img.shields.io/badge/RevenueCat-F2545B?style=flat-square&logo=revenuecat&logoColor=white) ![Python](https://img.shields.io/badge/Python%20%28release%20checks%29-3776AB?style=flat-square&logo=python&logoColor=white)

## Yayın durumu

31 Aralık 2026 itibarıyla geliştiricinin bildirdiği üzere yerel iOS uygulaması App Store incelemesine gönderilmiştir. Henüz mağaza onayı veya herkese açık App Store bağlantısı bu showcase için doğrulanmamıştır. Güncel aşama [geliştirme günlüğünde](DEVLOG.tr.md) kayıtlıdır.

Monease kişisel kayıt tutma ve planlama aracıdır; bankacılık hizmeti değildir ve gelecekteki finansal sonuçları garanti etmez. Ek ayrıntılar için yayımlanan gizlilik ve destek sayfalarını inceleyebilirsiniz.

## Repository hakkında

Bu açık ürün ve mühendislik vitrini, yerel uygulamayı kaynak kodunu, özel algoritmaları, abonelik yapılandırmasını, erişim anahtarlarını veya kişisel finans kayıtlarını dağıtmadan belgeler.

Geliştirici: [Atilla Poyraz](https://github.com/AtillaPoyraz) — Bilgisayar Mühendisi, bağımsız yazılım geliştirici ve yüksek lisans öğrencisi.

[LinkedIn](https://linkedin.com/in/atilla-poyraz-864406145/) · [Gizlilik](https://github.com/AtillaPoyraz/monease-site/blob/main/privacy-tr.html) · [Destek](https://github.com/AtillaPoyraz/monease-site/blob/main/support-tr.html)
