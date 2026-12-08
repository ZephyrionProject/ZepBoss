# ZepBoss

![Minecraft](https://img.shields.io/badge/Minecraft-1.21%2B-2ea043?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Paper%20%2F%20Purpur-3b82f6?style=flat-square)
![Java](https://img.shields.io/badge/Java-21%2B-f59e0b?style=flat-square)
![Lisans](https://img.shields.io/badge/Lisans-T%C3%BCm%20Haklar%C4%B1%20Sakl%C4%B1d%C4%B1r-64748b?style=flat-square)

Sunucularda planlı ve otomatik boss etkinlikleri yönetmek için geliştirilmiş boss eklentisi. Özel yetenekler, hasar sıralamasına göre ödül dağıtımı, tasma (leash) bölgesi koruması, hologramlar ve PlaceholderAPI desteği sunar.

> Bu depo yalnızca tanıtım ve bilgilendirme amaçlıdır. Eklentinin kaynak kodları ve derlenmiş `.jar` dosyası bu depoda yer almaz.

## Özellikler

- **Otomatik Doğma ve Zamanlama:** `bosses.yml` üzerinden birden fazla boss profili, doğma noktası ve zamanlama ayarı.
- **Özel Yetenekler ve Tasma (Leash) Kontrolü:** Boss'lara özel savaş yetenekleri tanımlama ve belirlenen alanın dışına çıkmasını engelleme.
- **Hasar Sıralaması ve Ödül Dağıtımı:** Savaşa katılan oyuncuların verdiği hasarı takip eder; sıralamaya göre ödül ve liderlik tablosu üretir.
- **Hologram ve Görsel Efektler:** Boss üzerinde özelleştirilebilir hologram, parlama (glow) ve doğma/ölüm bildirimleri.
- **MythicMobs, WorldGuard ve PlaceholderAPI:** MythicMobs köprüsü, WorldGuard bölge uyumu ve skor tablosu/menüler için PlaceholderAPI desteği.
- **Kayıt ve İstatistik Takibi:** Veritabanı tabanlı boss istatistikleri ve savaş geçmişi kayıtları.

## Gereksinimler ve Uyumluluk

| Bileşen | Durum |
| :--- | :--- |
| Paper / Purpur 1.21+ | Zorunlu |
| Java 21+ | Zorunlu |
| MythicMobs | Opsiyonel (özel boss modelleri/yaratıkları için) |
| PlaceholderAPI | Opsiyonel (placeholder değişkenleri için) |
| WorldGuard | Opsiyonel (bölge uyumu için) |

## Komutlar

| Komut | Kısaltmalar | Açıklama | Yetki |
| :--- | :--- | :--- | :--- |
| `/zepboss` | `/boss` | Boss yönetim, doğurma ve yapılandırma komutları | `zepboss.admin` |

## Yetkiler

| Yetki | Açıklama | Varsayılan |
| :--- | :--- | :--- |
| `zepboss.admin` | ZepBoss yönetim komutlarına erişim | OP |

## Satın Alma ve Destek

- **Web Sitesi:** [zephyrionproject.com](https://zephyrionproject.com)
- **GitHub:** [github.com/ZephyrionProject](https://github.com/ZephyrionProject)

---

© Zephyrion Project. Tüm hakları saklıdır. İzinsiz kopyalanamaz, dağıtılamaz veya yeniden paylaşılamaz.
