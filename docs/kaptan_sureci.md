# Kaptan Süreci – Eğitim Dönemi · v2 (ClickUp düzeni)

**Kimin için:** Yusuf (kaptan ve proje mühendisi).
**Kapsam:** üç haftalık eğitim dönemi (07.12.2026 – 27.12.2026). Sonrasında ÖTR üretim hattına geçilir.
**Sürüm notu:** v1 takibi Google E-Tablo üzerinden anlatıyordu. Takip ClickUp'a taşındı; bu sürüm onun yerine geçer.
PDF hali: `Kaptan_Isletme_Kilavuzu_ClickUp.pdf`.

**Temel ilke:** Hesabı üye yapar, ilk kararı lider verir, **son söz kaptanındır.** Kaptan her raporu görür; onaylar ya da baştan çalışılmasını ister.

**Liderler de öğrenci:** Sezen Ezgi Eroğlu (Mekanik), Sıla Doğan (Aviyonik), Eren Aras (Yazılım ve GÖ) hem kendi konularını çalışır hem üye raporlarına ilk kararı verir. İlk haftalarda kontrol tamamen kaptandadır; lider kararları tatbikattır ve kaptan düzeltirken gerekçesini yazar.

---

## 1. Üç yer, üç iş

Tek kural: **bir bilgi tek yerde yaşar.**

| Yer | İşi | İçinde ne var |
|---|---|---|
| **ClickUp** | Takip | Kim ne yapıyor, hangi aşamada, onaylandı mı. Görevler, durumlar, teslimler, kararların gerekçesi. |
| **Google Drive** | Belgeler | Şartname, ÖTR şablonu, parkur çizimi, öğrenme rehberleri, rapor şablonu, Ana Dosya, Proje Planı, doldurulmuş raporlar. |
| **Depo (GitHub)** | Kurallar | Ajan tanımları, şablonların aslı, süreç belgeleri. Değişiklik burada yapılır, Drive kopyası sonra güncellenir. |

Üyenin akışı: görevi ClickUp'ta açar → raporu Drive şablonundan doldurur → çıktıyı ClickUp görevine ekler.

## 2. ClickUp yapısı ve durumlar

Alan **Semrük Defence – Çelikkubbe 2027** → klasör **Eğitim Dönemi** → listeler: Mekanik, Aviyonik, Yazılım ve Görüntü İşleme.
Görev = bir kişi × bir konu. Ad konu numarasını taşır (`Meka-01`, `Avi-05`, `Kodi-18`). Hafta etiketten okunur (`h1 · 13.12`, `h2 · 20.12`, `h3 · 27.12`, `ocak · 17.01`).

| Durum | Anlamı, kim taşır | Görev kime geçer |
|---|---|---|
| Açık | Oluşturuldu, başlanmadı | Üye |
| Çalışmada | Üye çalışıyor; üye taşır | Üye |
| Lider incelemesinde | Rapor eklendi; üye taşır | Departman lideri |
| Kaptan onayında | Lider yeterli buldu; lider taşır | Kaptan |
| Tekrar | Yetersiz; lider ya da kaptan taşır, sürüm +1 | Üye |
| Onaylandı | Kaptan onayladı | — |

**Gerekçe kuralı:** Her Tekrar ve her Onaylandı kararının gerekçesi görev yorumuna yazılır.

## 3. Haftalık döngü: Cumartesi seansı

Çalışma kaptanın bizzat gözetiminde ortak seansta yürür (K-05). Dağıtılmış bireysel ödev düzeni kaldırıldı.

| Dönem | Düzen | Süre |
|---|---|---|
| Eğitim dönemi (07-27.12) | Her Cumartesi | 10:00-16:00 (6 saat) |
| Yarıyıl tatili (25.01-14.02) | Birebir; uzaktakilerle uzaktan | kaptan belirler |
| Bahar dönemi (16.02 sonrası) | Cumartesi *ve* Pazar | 10:00-17:00 (haftada 14 saat) |

**Seans takvimi:** **12.12 H1** - **19.12 H2** - **26.12 H3** - 28.12-22.01 seans yok (final hazırlığı, finaller, bütünleme) - 25.01'den itibaren birebir ve uzaktan çalışma. **Eğitim dönemi 27 Aralık'ta biter.**

**Hafta içi hazırlık (Perşembe akşamı, 20 dk):** görevleri üç listede aç, bitiş tarihi **seans günü**, hafta etiketi ekli. Duyuru görevine föyü ekle. Liderlerden konu dağılımını iste; seansa dağılım belli gelsin. **İlk haftalarda kişi başı bir konu** - rapor sayısı kişi x konudur.

**Cumartesi 10:00-16:00:**
- 10:00-10:20 açılış: haftanın konuları, teslim ölçütü, devredenler.
- 10:20-12:30 çalışma: herkes kendi konusunda, kaptan dolaşır. Aviyonik'te kaptan da çalışır ama hesabı üye yapar (bölüm 5).
- 13:30-15:30 çalışma ve yazım: raporlar bu dilimde yazılır. "Evde yazarım" kabul edilmez.
- 15:30-16:00 kapanış: raporlar göreve eklenir, lider kararını girer, kaptan onaylar, gelecek haftanın konuları atanır.

**Pazar-Cuma:** seansta bitmeyen iş bireysel sürer; takılınan nokta görev yorumuna yazılır. Teknik soru lidere, şartname sorusu Ana Dosya'daki Soru & Cevap'a. Hafta içi üyelerin üstüne gidilmez.

**Aynı odada olmak kaydın yerine geçmez.** İnceleme yüz yüze yapılsa da ClickUp'taki durum değişikliği ve gerekçe yorumu yazılır; ÖTR yazılırken "bu sayı nereden geldi" sorusunun cevabı oradadır. Lider raporlarında kararı doğrudan kaptan verir. Tekrar verilen görevde yeni görev açılmaz; aynı görev devam eder, sürüm +1.

## 4. Kaptan denetim kontrol listesi

| # | Soru | Nereye bakılır |
|---|---|---|
| 1 | Kanıt gerçek mi (hesap, çizim, diyagram)? | Rapor bölüm 3 |
| 2 | Sayıların birimi ve kaynağı var mı? VARSAYIM işaretli mi? | Rapor bölüm 3 tablosu |
| 3 | Ölçüt karşılanmış mı? | Görev açıklaması |
| 4 | Uygulama somut mu? | Rapor bölüm 4 |
| 5 | Kaynaklar şartname biçiminde mi? | Rapor bölüm 5 |
| 6 | Yardım dürüstçe yazılmış mı? | Rapor bölüm 6 |

- **1 veya 3 eksikse → Tekrar.** Taviz yok.
- **2, 4, 5, 6 eksikse → Onaylandı** + yorumda düzeltme isteği.
- Hesapta hata gördüysen sonucu sen düzeltme; yerini göster, üye düzeltsin.

## 5. Aviyonik'e yardım ettiğin işler

Yusuf elektrik-elektronik mühendisi olarak Aviyonik'e teknik destek verir. Üç risk, üçü de yönetilebilir:

1. **Öğrenme yerine ikame.** Yöntemi göster, formülü birlikte kur, **sayıyı üye koysun.** Üyenin kendi denemesini görmeden çözümü anlatma.
2. **Kendi işini kendin onaylaman.** Yardım ettiğin kalemi görev yorumuna yaz (hangi adım, ne kadar); üye de raporun 6. bölümüne yazar. Bu görevlerde **Sıla'nın kararı kayıttaki asıl bağımsız incelemedir.** ÖTR hesaplarında Konti doğrulaması yaparken katkı verdiğin kalemi tek başına doğrulama (`docs/kapi_protokolu.md`).
3. **Departman sınırı.** Aviyonik'in kararını Sıla verir. Gerekçeyi sorgularsın, yerine geçmezsin.

## 6. Hafta kapanış notu (Pazar akşamı, takıma)

```
<n>. hafta kapandı.
Onaylanan konu sayısı: Mekanik x, Aviyonik y, Yazılım ve GÖ z.
Tekrar edilecek: <kişi – konu> (gerekçe tek cümle).
Gelecek seans: <tarih>, 10:00-16:00. Konular: <departman başına konu numaraları>. Görevler Perşembe açılacak.
```

## 7. Drive dosyaları: hangisi ne zaman açılır

**Haftalık rutinde Drive'da doldurulması gereken dosya yoktur.** Haftalık iş tamamen ClickUp'tadır.

| Dosya | Ne zaman açılır | Durum |
|---|---|---|
| Durum Tablosu → Denetim sekmeleri (3) | — | **ClickUp'a taşındı, arşiv** |
| Durum Tablosu → Eğitim Eşleme | — | **ClickUp'a taşındı, arşiv** |
| Durum Tablosu → İP durumları | ÖTR hattı | Drive'da; ÖTR ClickUp'a geçince taşınır |
| Semrük Ana Dosya | Karar, varsayım, risk, soru çıktıkça | Drive'da kalır |
| Semrük Proje Planı | Tarih değişince | Drive'da kalır |
| 15 Öğrenme Geri Dönüt Raporu Şablonu | Üye her konuda kopyalar | Drive'da; çıktı ClickUp görevine eklenir |
| 16 Öğrenme Denetim Akışı | Referans | ClickUp durumları yerine geçti |
| Öğrenme rehberleri 10, 11, 12 | Hafta planlarken | Drive'da kalır |
| 13 Konti, 14 Sis rehberleri | ÖTR dönemi | Eğitimde kullanılmaz |
| Şartname, ÖTR şablonu, parkur çizimi | Birincil kaynak | Hep Drive'da |
| Çalışma föyleri (PDF) | Haftalık | Drive klasörü + ClickUp eki |

**Arşiv kuralı:** denetim ve eşleme sekmeleri artık doldurulmaz. İkisini birden canlı tutmak ikisini de güvenilmez yapar.

## 8. Kaptan tuzakları

1. Üyenin hesabını yapma. Hatayı göster, çözümü bırak.
2. Son söz sende, ama gerekçesiz değiştirme. Lider kararını değiştirmek yetkindir; her seferinde nedenini yaz.
3. Sözlü onay verme. Her karar ClickUp'ta durum ve yorum olarak kayda geçer.
4. Kapsam kuralını delme: ÖTR'ye kadar alım, üretim, maket, test, ölçüm, kod geliştirme, KTR ve video yok.
5. Katkı verdiğin kalemi tek başına doğrulama (bölüm 5).
6. Tarihi tek yerde değiştirme: ClickUp görev tarihleri ve Proje Planı birlikte güncellenir.
7. Eksik konuyu sessizce atlama; Ocak'a taşı ve kararı Ana Dosya'ya yaz.
8. İki sistemi birden yürütme. Takip ClickUp'ta.

## 9. ClickUp'ta nasıl yapılır

| İş | Nasıl |
|---|---|
| Görev atamak | Görev → Assignee → kişi. Toplu atama: görevleri seç, sağ tık. |
| Durum değiştirmek | Sol üstteki durum rozeti. |
| Gerekçe yazmak | Görev altındaki yorum kutusu; `@` ile kişi etiketlenir. |
| Rapor eklemek | Attachments'a dosya sürükle ya da Drive bağlantısını yoruma yapıştır. |
| Kaptan kuyruğu | Klasör görünümü → durum filtresi "Kaptan onayında" → filtreyi kaydet. |
| Kendi işlerin | Sol menü → Home / My Work. |
| Haftaya göre süzmek | Etiket filtresi (`h1 · 13.12` vb.). |
| Gecikenler | Bitiş tarihi geçmiş ve Onaylandı olmayanlar. |

## 10. Verilen kararlar

**K-01 · M1 v1 çakışması (05.12.2026).** Eğitim H3 ile Mekanik'in M1 v1 teslimi aynı haftaya denk geliyordu. Mekanik H3'te eğitim yapmaz, M1 v1'i yazar. Konu 6, 7, 17 Ocak'a (17.01.2027) taşındı. ÖTR takvimi değişmedi.

**K-02 · Hedef tarihler (05.12.2026).** Her konunun hedef tarihi, planlandığı haftanın Pazar günüdür: H1 13.12, H2 20.12, H3 27.12, Ocak 17.01.2027.

**K-03 · Takip ClickUp'a taşındı (05.12.2026).** Eğitim takibi ClickUp'ta yürür. Durum Tablosu'ndaki denetim ve eşleme sekmeleri arşivdir. ÖTR hattı ÖTR yazımına gelindiğinde taşınacak.

**K-04 · Takvim sınav programına göre kaydırıldı (06.12.2026).** EED 2026–2027 güz sınav programı plana işlendi. Sınav haftalarında çalışma yoktur: 2. ara sınav ve lab sınavı 07–11.12, finaller 04–15.01, bütünleme 18–22.01; ayrıca 28.12–03.01 final hazırlığına bırakıldı. Yeni düzen: **H1 14–20.12, H2 21–27.12, H3 25–31.01.2027.** Mekanik M1 v1'i H2'de yazar, konu 4 ve 16 aynı hafta yürür; **M1 v1 kapısı 27.12 → 03.01.2027.** Mekanik'in 6, 7, 17. konuları 17.01 yerine H3'e alındı. Sonraki kilometre taşları bir–iki hafta kaydı; telafi yarıyıl tatiline (25.01–14.02) yaslanıyor. Dış tarihler değişmedi: son başvuru 28.02.2027, ÖTR yükleme 17.03.2027. K-06 ile eğitim dönemi Aralık'a sığdığı için tampon geri geldi: Ö7 yeniden 21.02'de, son başvurudan bir hafta önce. Dayanak yarıyıl tatili (25.01-14.02) ile 21-22.02 ve 28.02-01.03 hafta sonlarıdır.

## 11. Bekleyen kurulum işleri

1. Üyeleri davet et: Sıla Doğan, Sezen Ezgi Eroğlu, Oğuzhan Şamil Avan ve kalan üç kişi.
2. Otomasyonlar: Lider incelemesinde → lidere ata, Kaptan onayında → kaptana ata. Liderler workspace'e girince kurulur.
3. Konu dağılımı gelince 13 görev sorumlularına atanacak.
4. Durum Tablosu sekmelerine arşiv notu düşülecek.
5. ÖTR hattı (Ö0–Ö9, R01–R18, kararlar, riskler, Soru & Cevap) ikinci fazda ClickUp'a eklenecek.

**K-05 · Çalışma ortak seansa taşındı (06.12.2026).** Eğitim, dağıtılmış bireysel ödev yerine takım kaptanının bizzat gözetimindeki ortak seanslarda yürür. Finallere kadar **her Cumartesi 10:00-16:00**; yarıyıl tatilinde seanslar sürer (toplantı ve ödevler ClickUp'ta); bahar döneminde **Cumartesi ve Pazar 10:00-17:00**, haftada 14 saat. Teslim günü Cuma değil seans günüdür; inceleme ve onay seansın son yarım saatinde yüz yüze yapılır, ama ClickUp kaydı yine tutulur. 1. hafta seansı **19.12.2026**.

**K-06 · Eğitim hafta sonuna alındı, üç hafta Aralık'a sığdı (06.12.2026).** Çalışma hafta içi değil hafta sonu yapılacağı için sınav haftası kaybedilmiyor: sınavlar hafta içi biter, 12-13 Aralık hafta sonu çalışmaya açıktır. Yeni düzen: **H1 07-13.12 (seans 12.12), H2 14-20.12 (seans 19.12), H3 21-27.12 (seans 26.12).** K-04'ün Ocak'a ittiği üçüncü hafta geri geldi; Mekanik M1 v1'i özgün planına göre H3'te yazar (K-01). Mekanik'in 6, 7 ve 17. konuları yarıyıl tatiline alındı ve kaptanla birebir çalışılacak. **Eğitim dönemi 27.12.2026'da biter.** 28.12-22.01 çalışma yoktur. Yarıyıl tatilinde (25.01-14.02) toplu seans yerine şehirde kalanlarla birebir, memleketine gidenlerle uzaktan çalışılır. Hafta içi fazladan çalışmak serbesttir, ama teslim ölçütü seansta yazılandır. Kilometre taşları: M1 v1 03.01 (değişmedi), T0 v2 24.01, M2 v0 31.01, A1 v0 07.02, tüm bölümler taslak 14.02, Ö7 **21.02** - son başvurudan bir hafta önce.

*Not (06.12.2026):* Üç çalışma föyünün "Teslim ve sonraki adım" bölümü eşitlendi; her birinde artık 2. hafta, 3. hafta ve sınav dönemi yazıyor. Önceden yalnızca Mekanik föyünde vardı, diğer ikisi 2. haftada bitiyordu.
