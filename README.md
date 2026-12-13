BLM101 Bilgisayar Mühendisliğine Giriş dersi dönem projesi.

## Öğrenci Bilgileri

**Ceylin Ertürk** 
 **26360859058** 
** Bilgisayar Mühendisliği**

## Proje Konusu

**4. Proje: Makine Döngüsü ve Akümülatör (Accumulator) CPU Simülatörü**

Kitap referansı: Chapter 2, 2.1 Computer Architecture ve 2.3 Program Execution (Fetch, Decode, Execute).

Program, tek yazmaçlı (akümülatör tabanlı) basit bir işlemciyi taklit eder. Kullanıcının girdiği komutlar belleğe yazılır. İşlemci bu komutları makine döngüsüyle (Fetch → Decode → Execute) tek tek çalıştırır ve her döngünün sonunda Program Sayacı (PC) ile Akümülatör (ACC) değerlerini ekrana yazar.

## Kurulum ve Çalıştırma

```bash
git clone https://github.com/KULLANICI_ADI/BLM101_OgrenciNo_AdSoyad.git
cd BLM101_OgrenciNo_AdSoyad
python src/cpu_simulator.py
```

Bazı Linux ve macOS sistemlerinde komut `python3 src/cpu_simulator.py` şeklinde yazılır.

Program açıldığında bir menü gelir:

```
1- Kendi programımı gir ve çalıştır
2- Örnek programı çalıştır (LOAD 10, ADD 5, SUB 3, MUL 2, HALT)
3- Çıkış
```
## Desteklenen Komutlar
| Komut | Anlamı | Akümülatöre etkisi |
|---|---|---|
| `LOAD X` | Akümülatöre X sayısını yükle | `ACC = X` |
| `ADD X` | Akümülatöre X sayısını ekle | `ACC = ACC + X` |
| `SUB X` | Akümülatörden X sayısını çıkar | `ACC = ACC - X` |
| `MUL X` | Akümülatördeki sayıyı X ile çarp | `ACC = ACC * X` |
| `HALT` | Programı durdur | değişmez |
X bir tam sayıdır, negatif de olabilir (`MUL -2`). Komutlar büyük ya da küçük harfle yazılabilir.
## Örnek Çalışma
Girdi: `LOAD 10`, `ADD 5`, `SUB 3`, `HALT`
```
--- Makine Döngüsü 1 ---
 FETCH : Adres 0 okundu -> IR = 'LOAD 10', PC = 1
 DECODE : İşlem = LOAD, İşlenen = 10
 EXECUTE : ACC = 10
 >> PC: 1 | Akümülatör: 10
--- Makine Döngüsü 2 ---
 FETCH : Adres 1 okundu -> IR = 'ADD 5', PC = 2
 DECODE : İşlem = ADD, İşlenen = 5
 EXECUTE : ACC = 10 + 5 = 15
 >> PC: 2 | Akümülatör: 15
--- Makine Döngüsü 3 ---
 FETCH : Adres 2 okundu -> IR = 'SUB 3', PC = 3
 DECODE : İşlem = SUB, İşlenen = 3
 EXECUTE : ACC = 15 - 3 = 12
 >> PC: 3 | Akümülatör: 12
--- Makine Döngüsü 4 ---
 FETCH : Adres 3 okundu -> IR = 'HALT', PC = 4
 DECODE : İşlem = HALT, İşlenen = yok
 EXECUTE : Program durduruldu (HALT)
 >> PC: 4 | Akümülatör: 12
```
## Proje ve Algoritma Açıklaması
### Mimari
Simülatör üç parçadan oluşur:

 - `PC` (Program Sayacı): Sıradaki komutun adresi. 0'dan başlar.
 - `IR` (Komut Yazmacı): O an işlenen komut.
 - `ACC` (Akümülatör): Tüm hesaplamaların yapıldığı tek yazmaç. 0'dan başlar.
- **Kontrol birimi:** `calistir()` fonksiyonundaki `while` döngüsü. Her tur bir makine döngüsüdür.
### Makine Döngüsü
```+-----------------------------+
 | PC belleğin sonunda mı? |--- evet --> dur (uyarı ver)
 +-----------------------------+
 | hayır
 v
 FETCH : IR <- bellek[PC] , PC <- PC + 1
 |
 v
 DECODE : IR'yi işlem koduna ve işlenene ayır ("ADD 5" -> ADD, 5)
 |
 v
 EXECUTE : işlemi ACC üzerinde uygula
 |
 v
 durum raporu: PC | Akümülatör
 |
 HALT mı? --+-- hayır --> başa dön
 |
 evet --> dur
```
PC, Fetch adımında artırılır. Bu yüzden durum raporunda görünen PC, **bir sonraki** çalıştırılacak komutun adresidir. Ders kitabındaki makine döngüsü de bu şekildedir.
### Fonksiyonlar
| Fonksiyon | Görevi |
|---|---|
| `sayi_mi(metin)` | Metnin tam sayıya çevrilip çevrilemeyeceğini kontrol eder. |
| `komutu_dogrula(satir)` | Komutun adını ve işlenen sayısını kontrol eder. Hata varsa açıklamasını döndürür. |
| `programi_al()` | Kullanıcıdan komutları alıp belleğe yazar. HALT gelince ya da bellek dolunca durur. |
| `cpu_olustur()` | PC, IR ve ACC yazmaçlarını başlangıç değerleriyle oluşturur. |
| `fetch(cpu, bellek)` | PC'deki komutu IR'ye kopyalar ve PC'yi 1 artırır. |
| `decode(ir)` | Komutu işlem kodu ve işlenen olarak ikiye ayırır. |
| `execute(cpu, opcode, operand)` | İşlemi akümülatöre uygular. HALT gelirse `False` döndürür. |
| `islem_aciklamasi(...)` | Yapılan işlemi `ACC = 10 + 5 = 15` gibi okunabilir hale getirir. |
| `durum_yazdir(cpu)` | `PC: 2 \| Akümülatör: 15` biçimindeki durum raporunu basar. |
| `bellegi_yazdir(bellek)` | Çalıştırmadan önce belleği adres-komut tablosu olarak gösterir. |
| `calistir(bellek)` | Makine döngüsünü `while` içinde HALT görülene kadar tekrarlar. |
| `main()` | Menüyü gösterir ve seçime göre programı alır ya da örneği çalıştırır. |
### Hata Kontrolleri
- Bilinmeyen komut (`FOO 3`), eksik işlenen (`ADD`), fazla işlenen (`HALT 3`), sayı olmayan işlenen (`ADD x`, `ADD 2.5`) ve boş satır reddedilir. Kullanıcıdan aynı adres için yeniden giriş istenir.
- Program HALT olmadan biterse, PC belleğin sonuna geldiğinde işlemci uyarı vererek durur. Böylece listenin dışına okuma yapılmaz.
- Menüde 1, 2 ve 3 dışındaki seçimler reddedilir. Ctrl+C ile program hata vermeden kapanır.
## Dosya Yapısı
```
.
├── src/
│ └── cpu_simulator.py # Simülatörün kaynak kodu
├── sunum.pdf # Konu anlatım sunumu
└── README.md # Bu dosya

