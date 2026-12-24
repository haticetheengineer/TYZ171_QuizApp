# 🐝 Temel Yapay Zekâ (TYZ171) — Final Çalışma Modülü 🌻

> 🍯 Kapadokya Üniversitesi · 2026–2027 Güz  
> 🌻 Temel Yapay Zekâ dersi için hazırlanmış, bal peteği temalı interaktif quiz ve flash kart uygulaması.

Bu modül, dönem boyunca işlenen yapay zekâ kavramlarını **500 çoktan seçmeli soru** ve **71 flash kart** ile pekiştirmek için hazırlanmıştır. Her sorudan sonra kısa bir açıklama gösterilir; öğrenci yalnızca doğru şıkkı değil, **neden doğru olduğunu** da öğrenir. 🐝

## 🍯 Canlı Erişim

**[🐝 Quiz'i başlat](https://haticetheengineer.github.io/TYZ171_QuizApp/)**  
**[🌻 Flash kartları aç](https://haticetheengineer.github.io/TYZ171_QuizApp/#kartlar)**

## 🌻 Kapsanan Konular

Modül, petek gözleri şeklinde dizilmiş 14 konu altında 500 soru içerir:

| Konu | Soru Sayısı |
|---|---|
| 🍯 Doğrusal Regresyon | 94 |
| 🐝 Doğrulama ve Halüsinasyon | 55 |
| 🌻 RAG | 38 |
| 🍯 KVKK ve Veri Etiği | 36 |
| 🐝 Yapay Sinir Ağı | 34 |
| 🌻 Hata Metrikleri (MAE, MSE, RMSE) | 34 |
| 🍯 İnsan Gözetimi ve Sorumluluk | 31 |
| 🐝 YZ Alanları | 31 |
| 🌻 İstem (Prompt) | 30 |
| 🍯 Veri Yanlılığı | 28 |
| 🐝 YZ Araçları | 26 |
| 🌻 Regresyon Türleri | 22 |
| 🍯 AB Yapay Zekâ Yasası | 21 |
| 🐝 YZ Ajanları | 20 |

## 🐝 Quiz Özellikleri

- 🍯 **Petek konu seçimi:** Konular bal peteği gözleri olarak dizilir; seçilen göz bal rengiyle dolar.
- 🌻 **Anlık geri bildirim:** Doğru şık yeşil, seçilen yanlış şık kırmızı olur; doğru şık ve 1–2 satırlık açıklama gösterilir.
- 🐝 **Adım adım çözümler:** Hesap sorularında (z, MAE/MSE/RMSE, regresyon) çözüm açıkça yazılır.
- 🍯 **Karışık sıra:** Sorular istenirse rastgele sırayla gelir.
- 🌻 **Soruya atlama:** Soru numarasını yazıp doğrudan o soruya gidebilirsin.
- 🐝 **Konu bazlı sonuç:** Sonuç ekranında hangi konuda ne kadar başarılı olduğun görünür.
- 🍯 **Yanlışları tekrar çöz:** Yalnızca yanlış yaptığın sorularla yeni bir tur başlat.
- 🌻 **Kaldığın yerden devam:** İlerlemen aynı tarayıcıda saklanır.
- 🐝 **Klavye desteği:** A–E (veya 1–5) şık seçer, → / Enter sonraki, ← önceki soru.
- 🍯 **Mobil uyumlu:** Telefon, tablet ve bilgisayarda çalışır.

## 🌻 Flash Kartlar

- 🐝 Karta dokun; arka yüzde tanım ve kısa bir örnek görünür.
- 🍯 **Biliyorum / Tekrar et** ile kartları işaretle, sayaçla takip et.
- 🌻 **Yalnızca "Tekrar et" dediklerim** ile emin olmadığın kartlara odaklan.
- 🐝 Petek şeklinde konu filtresi ve karışık sıra seçeneği.
- 🍯 Klavye: Boşluk çevirir, ← → geçiş, B biliyorum, T tekrar et.

## 🍯 Kullanım

1. 🐝 Yukarıdaki bağlantıya tıkla.
2. 🌻 Çalışmak istediğin konuların peteklerine dokun (varsayılan: tümü).
3. 🍯 **Çalışmaya Başla**'ya bas.
4. 🐝 Her soruda bir şık seç, açıklamayı oku, **Sonraki** ile ilerle.
5. 🌻 Sonuç ekranında zayıf konularını gör ve yanlışlarını tekrar çöz.

## 🐝 Öğrencilere Not

- 🌻 Sorulara gelişigüzel cevap vermek yerine **düşünüp seç**; öğrenmeyi güçlendirir.
- 🍯 Yanlış yaptığında açıklamayı dikkatle oku; arı gibi çalış, bal gibi öğren!
- 🐝 Hesap sorularında formüller vakada verilmiştir, hesap makinesi gerekmez.
- 🌻 Hedef yüksek skor değil, **yanlış yaptığın konuları anlamak** olmalı.
- 🍯 Modülü birden fazla kez çözmek kavramların yerleşmesine yardımcı olur.

## 🌻 Teknik Bilgi

- 🐝 `index.html` — arayüz, quiz ve flash kartlar (vanilla JavaScript, kütüphane bağımlılığı yok)
- 🍯 `questions.json` — 500 soru, vakalar, cevaplar ve açıklamalar
- 🌻 Arı, petek ve ayçiçeği çizimleri sayfanın içinde vektör (SVG) olarak yer alır.
- 🐝 İlerleme yalnızca kullanıcının kendi tarayıcısında (localStorage) tutulur; hiçbir veri sunucuya gönderilmez.
- 🍯 Sorular `questions.json` dosyasından yüklendiği için sayfa bir web sunucusu üzerinden (ör. GitHub Pages) açılmalıdır.

## 🐝 Not

Vakalardaki kişi, kurum ve veriler **kurgusaldır**.

## 🍯 Lisans

Bu materyal, Kapadokya Üniversitesi Temel Yapay Zekâ (TYZ171) dersi kapsamında eğitim amaçlı hazırlanmıştır. Ders içi kullanım için serbesttir.

## 🌻 Hazırlayan

**Öğr. Gör. Hatice Tekiş**  
Kapadokya Üniversitesi

---

*🐝 Sorularınız veya geri bildirimleriniz için ders sorumlusuyla iletişime geçebilirsiniz. 🍯*
