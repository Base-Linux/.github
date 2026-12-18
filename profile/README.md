# baseOS

**baseOS**, Arch Linux tabanlı ve **KDE Plasma 6** masaüstü ortamıyla gelen bir Linux dağıtımıdır. Temel amacı, paketleri doğrudan işlemci mimarinize göre optimize ederek donanım performansını artırmaktır.

## Öne Çıkan Özellikler

* **Mimariye Özel Depolar (`x86-64-v2`, `v3`, `v4`):** Paketler işlemci komut setinize uygun olarak derlenir.
* **Break ve BreakC:** Paket yönetimi için **Break**, paketleri kaynaktan derlemek için ise kendi aracımız olan **BreakC** kullanılır.
* **12 Saatlik Güncelleme Döngüsü:** Upstream (yukarı akış) güncellemeleri sunucularımızda 12 saatte bir kontrol edilip derlenir ve depolara aktarılır.
* **KDE Plasma 6:** Özelleştirmelerle boğulmamış, güncel ve sade bir Plasma 6 kurulumu sunar.

## Desteklenen Mimari Depoları

| Mimari Seviyesi | Hedef İşlemciler | Durum |
| :--- | :--- | :--- |
| **`x86-64-v2`** | Nehalem ve sonrası (2009+) | Aktif (12s döngü) |
| **`x86-64-v3`** | Haswell / Excavator ve sonrası (AVX2) | Aktif (12s döngü) |
| **`x86-64-v4`** | Skylake-X / Zen 4 ve sonrası (AVX-512) | Aktif (12s döngü) |
