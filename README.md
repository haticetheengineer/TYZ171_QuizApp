# 🤖 Temel Yapay Zekâ (TYZ171) — Final Çalışma Soruları

> 🎓 Kapadokya Üniversitesi · 2026–2027 Güz  
> 🧠 Temel Yapay Zekâ dersi için hazırlanmış interaktif final çalışma modülü.

Bu modül, dönem boyunca işlenen yapay zekâ kavramlarını **500 çoktan seçmeli soru** ve **71 kavram kartı (flash kart)** ile pekiştirmek için hazırlanmıştır. Her sorudan sonra kısa bir açıklama gösterilir; öğrenci yalnızca doğru şıkkı değil, **neden doğru olduğunu** da öğrenir. 💡

## 🔗 Canlı Erişim

**[🚀 Quiz'i başlat](https://haticetheengineer.github.io/TYZ171_QuizApp/)**

## 📚 Kapsanan Konular

Modül, 14 ana başlık altında 500 soru içerir:

| Konu | Soru Sayısı |
|---|---|
| 📈 Doğrusal Regresyon | 94 |
| 🔍 Doğrulama ve Halüsinasyon | 55 |
| 📑 RAG | 38 |
| 🔒 KVKK ve Veri Etiği | 36 |
| 🧬 Yapay Sinir Ağı | 34 |
| 📏 Hata Metrikleri (MAE, MSE, RMSE) | 34 |
| 🧑‍⚕️ İnsan Gözetimi ve Sorumluluk | 31 |
| 🗂️ YZ Alanları | 31 |
| ✍️ İstem (Prompt) | 30 |
| ⚖️ Veri Yanlılığı | 28 |
| 🛠️ YZ Araçları | 26 |
| 📊 Regresyon Türleri | 22 |
| 🇪🇺 AB Yapay Zekâ Yasası | 21 |
| 🤝 YZ Ajanları | 20 |

## 🃏 Flash Kartlar

Sitenin üstündeki **Flash Kartlar** sekmesinde, 14 konunun temel kavramları kartlar hâlinde yer alır. Doğrudan açmak için: [#kartlar](https://haticetheengineer.github.io/TYZ171_QuizApp/#kartlar)

- 🔄 **Çevir:** Karta dokun; arka yüzde tanım ve kısa bir örnek görünür.
- ✅ **Biliyorum / ↻ Tekrar et:** Kartları işaretle, sayaçla takip et.
- 🎯 **Yalnızca tekrar edilecekler:** Emin olmadığın kartlara odaklan.
- 🏷️ **Konu filtresi** ve 🔀 **karışık sıra** seçenekleri.
- ⌨️ Klavye: Boşluk çevirir, ← → geçiş, B biliyorum, T tekrar et.

## ✨ Quiz Özellikleri

- ✅ **Anlık geri bildirim:** Doğru şık yeşil, seçilen yanlış şık kırmızı olarak işaretlenir.
- 💬 **Kısa açıklamalar:** Yanlış cevapta doğru şık ve 1–2 satırlık açıklama gösterilir.
- 🧮 **Adım adım çözümler:** Hesap sorularında (z, MAE/MSE/RMSE, regresyon) çözüm açıkça yazılır.
- 🏷️ **Konu filtresi:** İstediğin konuları seçip yalnızca onlara çalışabilirsin.
- 🔀 **Karışık sıra:** Sorular istenirse rastgele sırayla gelir.
- 🎯 **Soruya atlama:** Soru numarasını yazıp doğrudan o soruya gidebilirsin.
- 📊 **Konu bazlı sonuç:** Sonuç ekranında hangi konuda ne kadar başarılı olduğun görünür.
- 🔁 **Yanlışları tekrar çöz:** Yalnızca yanlış yaptığın sorularla yeni bir tur başlatabilirsin.
- 💾 **Kaldığın yerden devam:** İlerlemen aynı tarayıcıda saklanır.
- ⌨️ **Klavye desteği:** A–E (veya 1–5) şık seçer, → / Enter sonraki, ← önceki soru.
- 📱 **Mobil uyumlu:** Telefon, tablet veya bilgisayardan çalışılabilir.

## 🎯 Kullanım

1. 🔗 Yukarıdaki bağlantıya tıkla.
2. 🏷️ Çalışmak istediğin konuları seç (varsayılan: tümü).
3. ▶️ **Çalışmaya Başla** butonuna bas.
4. 🖱️ Her soruda bir şık seç, açıklamayı oku, **Sonraki** ile ilerle.
5. 📊 Sonuç ekranında zayıf konularını gör ve yanlışlarını tekrar çöz.

## 💡 Öğrencilere Not

- 🤔 Sorulara gelişigüzel cevap vermek yerine **düşünüp seç**; öğrenmeyi güçlendirir.
- 📖 Yanlış yaptığında açıklamayı dikkatlice oku; bu, konuyu baştan tekrar etmekten daha etkili olabilir.
- 🧮 Hesap sorularında formüller vakada verilmiştir, hesap makinesi gerekmez.
- 🏆 Hedef yüksek skor değil, **yanlış yaptığın konuları anlamak** olmalı.
- 🔁 Modülü birden fazla kez çözmek kavramların yerleşmesine yardımcı olur.

## 🛠 Teknik Bilgi

- 📄 `index.html` — arayüz ve flash kartlar (vanilla JavaScript, kütüphane bağımlılığı yok)
- 🗃️ `questions.json` — 500 soru, vakalar, cevaplar ve açıklamalar
- 🔐 İlerleme yalnızca kullanıcının kendi tarayıcısında (localStorage) tutulur; hiçbir veri sunucuya gönderilmez.
- 🌐 Sorular `questions.json` dosyasından yüklendiği için sayfa bir web sunucusu üzerinden (ör. GitHub Pages) açılmalıdır.

## ⚠️ Not

Vakalardaki kişi, kurum ve veriler **kurgusaldır**.

## 📝 Lisans

Bu materyal, Kapadokya Üniversitesi Temel Yapay Zekâ (TYZ171) dersi kapsamında eğitim amaçlı hazırlanmıştır. Ders içi kullanım için serbesttir. Ticari kullanım için izin gereklidir.

## 👩‍🏫 Hazırlayan

**Hatice Tekiş**  
Öğr. Gör., Kapadokya Üniversitesi

---

*📬 Sorularınız veya geri bildirimleriniz için ders sorumlusuyla iletişime geçebilirsiniz.*
