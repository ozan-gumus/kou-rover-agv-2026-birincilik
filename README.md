# KOU Rover AGV — TEKNOFEST 2026 Birincisi

> **Bu repo bir vitrindir.** Projelerin kaynak kodu ve tasarım dosyaları takım çalışmasının ürünü olduğu için özel (private) bir depoda tutulmaktadır. Bu sayfa, yapılan işi görseller ve teknik açıklamalarla tanıtmak için hazırlanmıştır. Kaynak dosyalar iş görüşmelerinde talep üzerine gösterilebilir.

## Bu vitrinde ne var?

**TEKNOFEST 2026 Sanayide Robotik Uygulamalar Yarışması'nda birinci olan KOU Rover takımının** elektronik ekibi üyesi **Ozan Gümüş**'ün araç için geliştirdiği iki proje:

1. [**Gömülü Yazılım**](#1-gömülü-yazılım) — Aracın STM32F407VG tabanlı gömülü yazılım mimarisinin tamamı
2. [**STM32 Shield Kartı**](#2-stm32-shield-kartı) — Mikrodenetleyici kartına takılan, kablolamayı düzenleyen özgün PCB

Araç, fabrika ortamında paletli yükleri forklift mekanizmasıyla bir noktadan diğerine taşıyan otonom bir yük taşıma aracıdır (AGV).

---

## 1. Gömülü Yazılım

Aracın gömülü yazılım mimarisinin tamamını STM32F407VG üzerinde, STM32 HAL kütüphanesi ile tek başıma geliştirdim. Mikrodenetleyici, aracın ana bilgisayarı (Intel NUC) ile donanım arasında köprü görevi görür: NUC'tan UART ile gelen komutları uygular, sensör ve batarya verilerini NUC'a geri gönderir.

### Sistem mimarisi

```mermaid
flowchart LR
    NUC["Intel NUC<br/>(ana yazılım)"] <-->|"UART 115200"| MCU["STM32F407VG"]
    SW["Otonom/Manuel anahtarı"] -->|"Harici kesme"| MCU
    US1["Ultrasonik sensör<br/>(çatal yüksekliği)"] -->|"TIM9 input capture"| MCU
    US2["Ultrasonik sensör<br/>(yük mesafesi)"] -->|"TIM3 input capture"| MCU
    LIM["Palet sınır anahtarı"] -->|"GPIO"| MCU
    BAT["Batarya"] -->|"ADC"| MCU
    MCU -->|"PWM (TIM2) + yön"| STEP["Step motor<br/>(forklift)"]
    MCU --> DC["DC motorlar"]
    MCU --> BUZ["Buzzer"]
```

### Neler yaptım?

| Modül | Ne yapar | Kullanılan yapı |
|---|---|---|
| Forklift kontrolü | Çatalı yukarı/aşağı hareket ettirir, alt ve üst sınırda otomatik durdurur | TIM2 PWM ile step sinyali, yön pini, ultrasonik ölçüme dayalı yazılımsal sınır |
| Motor kontrolü | Step motor ve DC motorların sürülmesi | PWM, GPIO |
| Mesafe ölçümü | İki ultrasonik sensörle çatal yüksekliğini ve yüke olan mesafeyi ölçer | TIM9 ve TIM3 input capture kesmeleri; sensörler birbirini bozmasın diye sırayla tetiklenir |
| Mod tespiti | Otonom/manuel anahtarının konumunu algılar ve NUC'a bildirir | Harici kesme (EXTI) + titreşim (debounce) filtresi |
| Palet algılama | Paletin çatala değdiğini algılar | Yazılımsal debounce ile filtrelenmiş GPIO okuma |
| Batarya izleme | Akü gerilimini ölçüp yüzde olarak NUC'a gönderir | ADC, 20 örnek ortalaması + EMA filtresi |
| Sesli uyarı | Buzzer'ı ana döngüyü bekletmeden çalıştırır | Zaman tabanlı (non-blocking) kontrol |
| Haberleşme | NUC ile komut alışverişi | UART kesmesi ile tek karakterlik komut protokolü |

### UART komut protokolü

NUC, mikrodenetleyiciye tek karakterlik komutlar gönderir:

| Komut | İşlev |
|---|---|
| `Y` / `A` / `D` | Forklift yukarı / aşağı / dur |
| `L` | Yük mesafesini ve palet sınır anahtarı durumunu gönder |
| `P` | Batarya yüzdesini gönder |
| `M` | Aktif modu (otonom/manuel) gönder |
| `B` / `S` | Buzzer aç / kapat |

### Tasarım yaklaşımı

- **Kesme + bayrak mimarisi:** Kesmeler yalnızca bir bayrak kaldırır, asıl işlem ana döngüde yapılır. Böylece kesmeler kısa kalır ve sistem hiçbir komutu kaçırmaz.
- **Güvenli forklift hareketi:** Motor, sınıra ulaşıldığında NUC'tan komut beklemeden kendisi durur. Sınırdayken gelen hatalı komutlar reddedilir.
- **Gürültüye dayanıklı ölçüm:** Mekanik anahtarlar için yazılımsal debounce, batarya ölçümü için ortalama alma ve EMA filtresi kullanıldı.

---

## 2. STM32 Shield Kartı

STM32F407G-DISC1 geliştirme kartının üzerine doğrudan oturan bir eklenti (shield) kartıdır. Mikrodenetleyicinin tüm pinlerini, üzerinde pin isimleri yazılı yaylı klemenslere taşır. Sensör ve motor kabloları jumper kablolar yerine bu klemenslere bağlanır.

**Sağladığı faydalar:**
- Araç üzerindeki kablolama hızlandı ve düzenli hale geldi.
- Titreşimde gevşeyen jumper kablolar yerine sağlam, vidasız klemens bağlantısı kullanıldı.
- Her klemensin yanında pin adı yazdığı için bağlantı hataları azaldı.

Kart Altium Designer ile tasarlandı ve **tamamen kendi imkânlarımızla üretildi:** ütü ile toner transferi, asitle aşındırma ve delme işlemleri elle yapıldı.

### Tasarım

| PCB yerleşimi (2D) | 3D görünüm |
|---|---|
| <img src="images/shield-pcb-2d.png" width="400"> | <img src="images/shield-pcb-3d.png" width="400"> |

### Üretim ve araç üzerinde kullanım

| Aşındırılmış kart | Konnektörler | Araç üzerinde |
|---|---|---|
| <img src="images/shield-etched.jpg" width="260"> | <img src="images/shield-connectors.jpg" width="260"> | <img src="images/shield-on-vehicle.jpg" width="260"> |

---

## Kullanılan araçlar

- **Gömülü yazılım:** STM32F407VG (ARM Cortex-M4), STM32CubeIDE, STM32CubeMX, STM32 HAL, C
- **Donanım tasarımı:** Altium Designer

## İletişim

**Ozan Gümüş** — Kocaeli Üniversitesi, Elektronik ve Haberleşme Mühendisliği
ozangumus166@gmail.com
