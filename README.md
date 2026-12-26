# Sayısal Devre Tasarımı · Decoder, OR ve MUX

Sakarya Üniversitesi Elektrik-Elektronik Mühendisliği Bölümü Sayısal Devre Tasarımı dersi için hazırladığım kombinasyonel lojik devre. Üç DIP anahtar girişi (A, B, C) dört lojik çıkış (F1–F4) üretir. İki ek anahtar (X, Y), bu çıkışlardan hangisinin MUX LED’ine aktarılacağını belirler.

![5 V ile test edilen devrenin prototipi](Gorseller/Prototip.png)

[Ödev raporu (PDF)](SDT_Raporu.pdf) · [KiCad projesi](ProjeDosyalari/Decoder-MUX/SDT.kicad_pro) · [İlk NAND şeması](ProjeDosyalari/NAND-Taslak/SDT.kicad_sch)

## Devre nasıl çalışıyor?

74HC238, A, B ve C girişlerine karşılık gelen sekiz minterm hattından birini lojik 1’e çeker. 74HC32 OR kapıları, her fonksiyonun minterm hatlarını birleştirir. F1–F4 ayrı LED’lerle gösterilir ve aynı anda 74HC153’ün 4’e 1 MUX kanalına bağlanır. A ve X, kendi giriş gruplarının en anlamlı bitidir.

| Çıkış | Mintermler | XY seçimi |
| --- | --- | --- |
| F1 | 0, 2, 6, 7 | 00 |
| F2 | 0, 3, 4, 6 | 01 |
| F3 | 0, 1, 4, 6 | 10 |
| F4 | 0, 1, 2, 5 | 11 |

<details>
<summary>Doğruluk tablosu</summary>

| ABC | F1 | F2 | F3 | F4 |
| --- | :-: | :-: | :-: | :-: |
| 000 | 1 | 1 | 1 | 1 |
| 001 | 0 | 0 | 1 | 1 |
| 010 | 1 | 0 | 0 | 1 |
| 011 | 0 | 1 | 0 | 0 |
| 100 | 0 | 1 | 1 | 0 |
| 101 | 0 | 0 | 0 | 1 |
| 110 | 1 | 1 | 1 | 0 |
| 111 | 1 | 0 | 0 | 0 |

</details>

![Decoder, OR kapıları ve MUX içeren KiCad devre şeması](Gorseller/Devre-Semasi.png)

## Temel malzemeler

| Bileşen | Adet | Görev |
| --- | ---: | --- |
| 74HC238 | 1 | 3’ten 8’e kod çözücü |
| 74HC32 | 3 | İki girişli OR kapıları |
| 74HC153 | 1 | Çift 4’e 1 MUX, devrede bir kanal kullanılıyor |
| DIP anahtar | 2 | A, B ve C için 3’lü, X ve Y için 2’li |
| 2,2 kΩ direnç | 5 | Anahtar girişlerinde pull-down |
| 330 Ω direnç | 5 | KiCad şemasındaki LED seri dirençleri |
| LED | 5 | F1–F4 ve MUX çıkışı |
| İki pinli klemens | 1 | 5 V DC besleme girişi |

Prototipin entegreleri rapordaki HC malzeme listesine göre verilmiştir. KiCad şemasında U2–U4 için 74LS32, U5 için 74LS153 sembol adları kayıtlıdır.

## PCB ve montaj

KiCad yerleşimindeki alt katman tek yüzlü bakır plakete toner transferiyle aktarıldı. Yerleşimdeki üst katman yolları prototipte köprü telleriyle tamamlandı. İlk NAND taslağı da raporda yer alıyor. Decoder ve OR kapılarına geçiş, kullanılan entegre sayısını beşte tutarken kart üzerindeki bağlantıları sadeleştirdi.

![KiCad PCB yerleşimi](Gorseller/PCB-Yerlesimi.png)

- [Prototipin bakır ve lehim yüzü](Gorseller/PCB-Bakir-Yuzu.png)
- [Alt bakır katmanın baskı PDF’si](ProjeDosyalari/Decoder-MUX/Baski/SDT-B_Cu.pdf)
- [Ön yüz komponent baskısı PDF’si](ProjeDosyalari/Decoder-MUX/Baski/SDT-F_Silkscreen.pdf)

Rapor, Karnaugh haritalarını, Proteus simülasyonlarını, yapım aşamalarını ve prototip testini içeriyor. KiCad 9 ile hazırlanan düzenlenebilir kaynaklar ProjeDosyalari klasöründe.

**Kaan Furkan Kaya** · Sakarya Üniversitesi
