# Öğrenme Geri Dönüt Raporu – [Konu no ve adı]

**Kimler doldurur:** Mekanik, Aviyonik, Yazılım ve Görüntü İşleme departmanlarının üyeleri ve liderleri. Bu süreç ajan sisteminden bağımsızdır.
**Akış:** Üye raporu departman liderine gider; lider karar verir, kaptan onaylar. Liderin kendi raporuna kaptan karar verir. Ayrıntı: Öğrenme Denetim Akışı (https://claude.ai/artifact/KYRjTEmnL2xZs2AyVSXGHJ). Rapor departman klasörüne kaydedilir (03_Mekanik, 04_Elektronik, 05_Yazılım).
Dosya adı: `OGR_<Meka/Avi/Kodi>_<konu no>_<ad soyad baş harfleri>`, örnek `OGR_Meka_05_SK`.
Rapor 1–2 sayfadır (ekler hariç). Hesapları ve çizimleri kendin yaparsın.

**Hazırlayan:** [ad] · **Departman:** [Mekanik / Aviyonik / Yazılım ve Görüntü İşleme] · **Tarih:** [gg.aa.yyyy]
**Eğitim içeriği:** [eğitim dosyasının adı ve bölümü] · **Öğrenme rehberindeki konu:** [örn. 10 Meka, konu 5]
**Harcanan süre:** [saat]

## 1. Konunun ÖTR ile bağı
- Bu konu hangi ÖTR bölümüne ya da iş paketine girdi veriyor? [örn. ÖTR §3.2, Ö1 – yan eksen/yükseliş açı aralığı]

## 2. Ne öğrendim (kendi cümlelerimle)
- [3–6 madde. Kavramı kendi cümlelerinle anlat; kaynaktan kopyalama.]

## 3. Yapabildiğimin kanıtı
Öğrenme rehberindeki "Yapabildiğini nasıl anlarsın" ölçütü: [rehberdeki cümle]

**Yalnızca kendi departmanının kutusunu doldur; diğer ikisini sil.**

### 3A. Mekanik
- **Problem:** [parkur çizimi -01, şartname ya da M1'den gelen gerçek bir veri ile kurulan soru]
- **Serbest cisim diyagramı / kinematik çizim:** [ek olarak]
- **Hesap:**

| Büyüklük | Değer | Birim | Formül / kaynak |
|---|---|---|---|
| | | | |

- **Birim ve büyüklük mertebesi kontrolü:** [sonuç mantıklı mı, neden]
- **CAD veya çizim çıktısı (varsa):** [ekran görüntüsü]

### 3B. Aviyonik
- **Problem:** [Meka'nın kütle/tork tahmini ya da şartname kuralından gelen gerçek bir veri ile kurulan soru]
- **Şema / blok şema parçası:** [elle ya da araçla çizilmiş; güç, sinyal, e-stop hatları ayrı]
- **Veri sayfasından okunan değerler:**

| Parça (model) | Parametre | Değer | Birim | Veri sayfası, sayfa no |
|---|---|---|---|---|
| | | | | |

- **Hesap (tork, akım, güç, kablo kesiti vb.):** [formül, değer, birim; marj]
- **Güvenlik kontrolü:** [e-stop, sigorta, yasak alan açısından ne değişir]

### 3C. Yazılım ve Görüntü İşleme
- **Problem:** [şartnamedeki bir aşama kuralı ya da kamera/menzil verisi ile kurulan soru]
- **Diyagram:** [aktivite, sekans ya da durum makinesi; şartname kuralı dalları (ceza, menzil, dost/düşman, e-stop, yasak alan, 0°/0°) gösterilmiş]
- **Hesap (piksel/menzil, FOV, gecikme vb.):**

| Büyüklük | Değer | Birim | Formül / kaynak |
|---|---|---|---|
| | | | |

- **Yöntem karşılaştırması (varsa):** [en az iki yaklaşım; artı, eksi, ÖTR'de hangisini neden önerirsin]

## 4. Uygulama: bunu ÖTR işinde nasıl kullanacağım
- [Bu bilgiyle ÖTR'deki hangi tabloyu, şemayı ya da hesabı yapabilirim? Somut bir cümle.]
- [Diğer departmana vermem ya da onlardan almam gereken bilgi: örn. Meka → Avi kütle/atalet, Avi → Kodi kamera FOV]

## 5. Kullandığım kaynaklar
Şartnamedeki kaynak gösterme biçimiyle:
- Basılı: Soyadı, Adın baş harfi., (Basım tarihi) Başlık, (varsa) dergi adı, sayısı, sayfa numarası.
- Dijital: Soyadı, Adın baş harfi., Yazının başlığı, Yazının tarihi, Erişim tarihi, Erişim adresi.

1. [ ]
2. [ ]

## 6. Yardım ve araç kullanımı
- Kimden ya da hangi araçtan yardım aldım, ne için? [kitap, video, takım arkadaşı, yapay zekâ, hesap programı]
- Hesabı ya da çizimi kendim yaptım mı? [evet / kısmen – açıkla]
- Kontrolde bulunan hata veya düzeltme: [ ]

## 7. Zorlandığım yerler ve açık sorular
- [Anlamadığım nokta, çözemediğim adım]
- [Takıma veya Soru & Cevap'a sorulması gereken bir konu varsa]

## 8. Öz değerlendirme (1 = hiç, 5 = tamamen)
| Ölçüt | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Konuyu başkasına anlatabilirim | | | | | |
| Benzer bir hesabı/çizimi yardımsız yaparım | | | | | |
| ÖTR'deki ilgili bölüme katkı verebilirim | | | | | |

Sonraki adım: [bir sonraki konu ya da tekrar edilecek yer]

---

## Değerlendirme (üye raporunda departman lideri, lider raporunda kaptan doldurur)
- Kanıt yeterli mi (3. bölüm): [evet / eksik – ne eksik]
- Uygulama somut mu (4. bölüm): [evet / hayır]
- Kaynaklar şartname biçiminde mi: [evet / hayır]
- Geri bildirim: [ ]
- Sonuç: [TAMAM / TEKRAR] · Değerlendiren: [ad] · Tarih: [gg.aa.yyyy]
- Departmanın denetim sekmesine işlendi (Durum Tablosu, "Denetim – <departman>"): [ ]
- Kaptan onayı (yalnız üye raporunda): [ONAYLANDI / DÜZELTİLSİN] · Tarih: [gg.aa.yyyy]
