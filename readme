# FormülAI-DeltaZip: Rasyonel Sönümlü Öngörü ve IEEE-754 Bayt-Düzlemi Kayıpsız Veri Sıkıştırma Algoritması

## 1. Özet

Standart veri sıkıştırma algoritmaları (`zlib/DEFLATE`, `bzip2`, `LZMA`) ikili akışlarda birebir tekrar eden bayt dizilerini aradığı için sensör telemetrisi, ses/biyomedikal dalgalar, finansal zaman serileri ve bilimsel `float32` akışlarında düşük sıkıştırma oranında kalır.

**FormülAI-NS** tarafından geliştirilen **FormülAI-DeltaZip**, üç aşamalı hibrit bir kayıpsız sıkıştırma mimarisidir:

1. **Rasyonel Sönümlü Öngörücü:** Sinyalin yerel eğrilik değişimini ($\kappa$) rasyonel bir sönümleyiciyle sınırlayarak hem düzgün eğrilerde yüksek öngörü doğruluğu sağlar hem de ani sıçramalarda taşmayı önler.
2. **Bit-Düzeyinde IEEE-754 XOR Kalıntısı:** $r_{32} = \text{bits}(x_n) \oplus \text{bits}(\hat{x}_n)$ işlemiyle **%100 bit-bit kayıpsız** (`BIT_EXACT_LOSSLESS = True`) kalıntı üretir.
3. **Bayt-Düzlemi Karıştırma (*Byte-Plane Shuffling*):** 32-bit XOR kalıntılarının işaret/üs baytlarını (`MSB`) ayrı, anlamlılık baytlarını (`LSB`) ayrı akışlarda gruplayarak `zlib` entropi kodlayıcısının yüksek sıfır-koşularını yakalamasını sağlar.

## 2. Keşfedilen Algoritma Denklemi (`FormülAI-DeltaZip`)

Ardışık örnekler $(x_{n-1}, x_{n-2}, x_{n-3})$ için $\Delta_1 = x_{n-1} - x_{n-2}$, $\Delta_2 = x_{n-2} - x_{n-3}$ ve $\kappa = \Delta_1 - \Delta_2$ olmak üzere ($c_1 = -0{,}002352$, $c_2 = -0{,}137885$, $\beta = 27{,}858865$):

$$
\hat{x}_n = x_{n-1} + c_1\,\Delta_1 + \frac{c_2\,\kappa}{1 + \beta\,\kappa^2}, \qquad r_n = \text{uint32}(\text{float32}(x_n)) \oplus \text{uint32}(\text{float32}(\hat{x}_n))
$$

## 3. 4 Farklı Veri Akışında Kayıpsız Sıkıştırma Kıyaslaması (`Ham = 1953 KB`)

| Veri Akışı | `zlib` (DEFLATE) | `bzip2` (BWT) | `LZMA` (xz) | `Delta1 + zlib` | **FormülAI-DeltaZip** | Sıkıştırma Oranı |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **IoT Sensör** | 1353,0 KB | 1622,3 KB | 988,5 KB | 1202,8 KB | **902,4 KB** | **2,16x** |
| **Biyomedikal / Ses** | 1741,7 KB | 1773,1 KB | 998,4 KB | 1370,8 KB | **869,9 KB** | **2,25x** |
| **Sıçramalı Finans** | 1063,8 KB | 1400,1 KB | 828,9 KB | 931,4 KB | **721,7 KB** | **2,71x** |
| **Bilimsel Dalga** | 1731,9 KB | 1839,5 KB | 1148,4 KB | 1325,9 KB | **884,9 KB** | **2,21x** |
