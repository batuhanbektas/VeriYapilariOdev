# Veri Yapıları 1. Ödev: Bağlı Listelerle Şekil Sahnesi

C++ ile yazılmış, konsolda çalışan bir şekil editörü. Sahne, **iç içe bağlı listeler** ile tutuluyor: ana liste düğümlerden, her düğüm de kendi şekil listesinden oluşuyor. Şekiller (dikdörtgen, üçgen, yıldız) konsol ekranına çiziliyor, klavyeyle hareket ettirilip silinebiliyor.

## Özellikler

- **İç içe bağlı liste:** `MainList` → `MainNode` → `ShapeList` → `ShapeNode`
- **Kalıtım ve polimorfizm:** `Shape` temel sınıfından türeyen `Rectangle`, `Triangle`, `Star`
- **Sahne yükleme:** `data.txt` dosyasından ya da rastgele 20 düğümlük sahne
- **İki mod:**
  - *Liste modu:* Düğümler arasında gezin, düğüm seç
  - *Şekil modu:* `w/a/s/d` ile şekli taşı, `q/e` ile önceki/sonraki şekle geç, `c` ile sil, `g` ile liste moduna dön
- **Kaydetme:** `0` ile çıkınca sahne `data.txt` dosyasına kaydediliyor

## Proje Yapısı

```
include/   # Başlık dosyaları (.hpp)
src/       # Kaynak dosyalar (.cpp)
lib/       # Derleme sırasında oluşan .o dosyaları
doc/       # Ödev raporu (PDF)
data.txt   # Örnek sahne verisi
```

## Derleme ve Çalıştırma

Windows (MinGW g++) üzerinde:

```bash
make          # derle ve çalıştır
make derle    # sadece derle
make calistir # sadece çalıştır
make clean    # .o ve .exe dosyalarını sil
```

> Not: Klavye girişi için `_getch()` (`conio.h`) kullanıldığından program Windows'a özgüdür.

## Rapor

Ayrıntılı açıklama: [doc/Veri Yapilari 1.Odev Raporu.pdf](doc/)

## Geliştirici

Batuhan Bektaş, G231210379, Sakarya Üniversitesi Bilgisayar Mühendisliği, Veri Yapıları 2-A
