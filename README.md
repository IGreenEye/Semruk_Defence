# Semrük Defence – Çelikkubbe Proje Ajanları

TEKNOFEST Çelikkubbe Hava Savunma Sistemleri Yarışması (2027) için beş mühendislik ajanı (Meka, Avi, Kodi, Sis, Konti),
kapı protokolü, ÖTR rehberi, gereksinimler, şablonlar ve öğrenme rehberleri. Kurulum Paketi v2.1'e ve ÖTR kapsam kuralına göredir.
**Şimdiki hedef: ÖTR (Ö0–Ö9).**

**Proje bağlamı:** Bu, TEKNOFEST Çelikkubbe Hava Savunma Sistemleri Yarışması'na katılan bir üniversite öğrenci takımının eğitim amaçlı mühendislik projesidir. Yarışmadaki sistem, 5–15 m uzaklıktaki 3B baskı hedef maketlerinin altına bağlı balonları patlatan, her boyutu 100 cm'den küçük, iki eksende dönen bir platformdur. Şartname patlayıcıyı yasaklar; puan yalnızca balonun patlatılmasıyla verilir. Sistem hakem denetiminde, izleyicilerden ayrılmış bir yarışma alanında, acil durdurma butonu ve hareket/atış yasak alanı gibi zorunlu güvenlik önlemleriyle çalışır. Şu anki aşama yalnızca kâğıt üzerinde ön tasarım raporudur (ÖTR); üretim, alım ve test yapılmaz.

## Ne nerede?
| Depo (GitHub) – kurallar, PR ile değişir | Drive – güncel durum, herkes düzenler |
|---|---|
| Beş ajanın tanımı, ortak talimat | Durum Tablosu v3 (Google E-Tablo): İP durumları, DT kaydı |
| Kapı protokolü, bağımlılık haritası | Semrük Ana Dosya: kararlar, varsayımlar, riskler, S&C |
| ÖTR rehberi | Semrük Proje Planı: tarihler, sayfa bütçesi |
| R01–R18 (onaylı taban çizgisi kopyası) | Teslim Notları, DT'ler, ICD |
| Teslim Notu / DT şablonları, örnekler | Şartname, ÖTR/KTR şablonları, parkur çizimi |
| Öğrenme rehberleri (v2.1) | Öğrenme kanıtları, CAD, rapor taslakları |

Drive'daki **Ajan Talimatları** klasöründeki belgeler, öğrenme rehberleri, şablonlar, Kurulum Paketi ve ÖTR Yol Haritası bu
depodaki dosyalardan üretilir; **ana kaynak bu depodur.** Bir kural değişirse önce burada değiştirin, sonra Drive'daki
belgeyi ve ilgili Claude Projesi'ni güncelleyin.

## Klasör yapısı
```
CLAUDE.md                   Ortak talimat (Claude Code otomatik okur)
.claude/agents/             meka.md, avi.md, kodi.md, sis.md, konti.md
.github/                    PR şablonu
docs/
  otr_rehberi.md            ÖTR bölüm planı, dikkat edilecekler, biçim kontrol listesi, geri sayım
  kapi_protokolu.md         Durumlar, ÖN SEÇİM, bağımsızlık ataması, Drive'da dosya yerleri
  bagimlilik_haritasi.md    ÖTR hattı (T0, Ö0–Ö9)
  gereksinimler.md          R01–R18
  teslim_raporu_rehberi.md  Örnek Teslim Notları
  kaptan_sureci.md          Kaptan işletme kılavuzu v2 (ClickUp düzeni): haftalık iş, denetim listesi, dosya haritası
  kaptan_sureci_kilavuz.tex PDF kılavuzun LaTeX kaynağı
sablonlar/                  teslim_notu.md, degisiklik_talebi.md, ogrenme_raporu.md (öğrenme geri dönüt raporu; ajanlardan bağımsız), haftalik_duyuru.md (departman duyuru şablonu)
ogrenme/                    10_meka, 11_avi, 12_kodi, 13_konti, 14_sis; ogrenme_akisi.html (öğrenme denetim akış şeması)
kaynaklar/                  (yerel, Git'e girmez) Drive'dan indirilen şartname ve şablonlar
```

## Ajanlar nerede çalışır
| Ajan | Nerede | Nasıl kurulur |
|---|---|---|
| Meka, Sis, Konti | Yusuf'un bilgisayarı (Meka'yı Sezen birlikte kullanır) | Bu depoda `claude` çalıştır; ajanlar `.claude/agents/` klasöründen gelir. Sis ve Konti Drive bağlayıcısıyla Teslim Notlarını okur. |
| Avi | Sıla'nın bilgisayarı | Sıla'nın Claude hesabında bir Claude Projesi; talimat Drive'daki "Talimat – Avi (v2.1)" belgesinden |
| Kodi | Eren ve ekibinin bilgisayarları | Kendi Claude hesaplarında bir Claude Projesi; talimat "Talimat – Kodi (v2.1)" belgesinden |

Claude Projesi kurulumu: proje talimatına ilgili talimat belgesinin tamamını yapıştır; proje dosyalarına şartname, parkur çizimi,
KTR şablonu ve ÖTR şablonunu ekle; girdi olarak yalnızca **ÖN SEÇİM / ONAYLI** Teslim Notlarını ver.

Yusuf'un bilgisayarında kullanım örnekleri:
- `sis ajanı: 03_Mekanik klasöründeki Ö1 Teslim Notu'nu oku, eksik alanları ve Avi'nin notuyla çelişkileri listele`
- `konti ajanı: Ö2 Teslim Notu'ndaki tork ve güç hesabını kendi yönteminle tekrarla`
- `meka ajanı: Sezen ile konu 5'i (parkur geometrisinden açı hesabı) çalışıyoruz; önce kavramı anlat`

İsteğe bağlı: şartname ve şablonların yerel kopyası için `kaynaklar/` klasörüne indir (Git'e girmez).

## Depoda değişiklik yapma
Depo kaptanın GitHub hesabındadır; değişiklikler doğrudan `main` dalına gönderilir.
```
git switch main; git pull
git add -A ; git commit -m "..." ; git push
```
