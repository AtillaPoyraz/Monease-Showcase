<div align="center">

<img src="assets/monease-icon.png" alt="Monease uygulama logosu" width="180" />

# Monease

### Paranı yönet. Kontrol sende.

![Platform](https://img.shields.io/badge/Platform-iOS-152238?style=for-the-badge&logo=apple&logoColor=white)
![Durum](https://img.shields.io/badge/Durum-Yay%C4%B1n%20Haz%C4%B1rl%C4%B1%C4%9F%C4%B1-D97706?style=for-the-badge)
![Yerel veri](https://img.shields.io/badge/Veri-Yerel%20%C3%96ncelikli-166853?style=for-the-badge)

[English](README.md) · [Türkçe](README.tr.md) · [Gizlilik politikası](https://github.com/AtillaPoyraz/monease-site/blob/main/privacy-tr.html) · [Destek](https://github.com/AtillaPoyraz/monease-site/blob/main/support-tr.html)

</div>

## Proje hakkında

Monease, iOS için bağımsız geliştirilen bir kişisel finans takip uygulamasıdır. Kullanıcının manuel olarak girdiği finans kayıtlarını düzenlemesine, harcamalarını incelemesine ve yaklaşan ödemelerini planlamasına yardımcı olur.

## Özellikler

- Gelir ve gider kayıtları, kategoriler.
- Bütçe oluşturma ve harcamaları inceleme.
- Düzenli faturalar ve beklenen gelir planları.
- Nakit bakiyesi ve kayıtlara dayalı nakit akışı tahminleri.
- İsteğe bağlı Premium abonelik özellikleri.

## Teknik yaklaşım

Aşağıdaki işlevsel mimari, kamuya açık ürün davranışını özetler; uygulamanın özel kaynak kodu veya uygulama ayrıntılarını göstermez.

```mermaid
flowchart TD
    A["Monease iOS"] --> B["Gelir, gider ve bütçe kayıtları"]
    A --> C["Planlı faturalar ve beklenen gelir"]
    B --> D["Cihaz üzerinde SwiftData depolama"]
    C --> D
    D --> E["Harcama özetleri ve nakit akışı tahminleri"]
    A --> F["Apple uygulama içi satın alma"]
    F --> G["RevenueCat"]
    G --> H["Premium erişim durumu"]
    H --> A
```

| Bileşen | İşlev |
| --- | --- |
| SwiftData | Finans kayıtlarının cihaz üzerinde saklanması |
| iOS uygulaması | Finans kayıtlarının düzenlenmesi ve görüntülenmesi |
| Apple uygulama içi satın alma | Abonelik işlemleri |
| RevenueCat | Satın alma doğrulaması, geri yükleme ve Premium erişim yönetimi |

## Ürün tasarım kararları

- **Yerel öncelikli finans kayıtları:** Manuel finans kayıtları kullanıcının cihazında saklanır.
- **Banka bağlantısı yok:** Uygulama banka hesaplarına bağlanmaz.
- **Finans verileri ve abonelik işlemlerinin ayrımı:** Manuel finans kayıtları RevenueCat'e aktarılmaz; satın alma verileri ayrı olarak işlenir.
- **Şeffaf tahminler:** Nakit akışı tahminleri girilen kayıtlara dayanır; gelecekteki sonuçları garanti etmez.

Abonelik işlemlerine ilişkin veri akışları ve diğer ayrıntılar [gizlilik politikasında](https://github.com/AtillaPoyraz/monease-site/blob/main/privacy-tr.html) açıklanır.

## Yayın durumu

Uygulama yayın hazırlığı aşamasındadır. Herkese açık App Store bağlantısı bu tanıtım sayfası için henüz doğrulanmamıştır.

## Repository hakkında

Bu repository yalnızca ürün tanıtımı ve genel teknik değerlendirme amacıyla oluşturulmuştur. Uygulama kaynak kodları, özel yapılandırmalar, algoritma uygulama ayrıntıları, kişisel finans kayıtları veya erişim anahtarları içermez.

Geliştirici: [Atilla Poyraz](https://github.com/AtillaPoyraz)

[LinkedIn](https://linkedin.com/in/atilla-poyraz-864406145/) · [Gizlilik](https://github.com/AtillaPoyraz/monease-site/blob/main/privacy-tr.html) · [Destek](https://github.com/AtillaPoyraz/monease-site/blob/main/support-tr.html)
