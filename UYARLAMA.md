# Türkçe uyarlama notları

Bu dal (`yayin`), geekan'ın [HowToLiveLonger](https://github.com/geekan/HowToLiveLonger) çalışmasının (Unlicense, kamu malı) Türkçe uyarlamasıdır. Uyarlayan: Doç. Dr. Miraç Barış Usta (Aralık 2026). Özgün yazarlar bu uyarlamayı incelemiş ya da onaylamış değildir.

Uyarlamanın dayandığı özgün sürüm: `5637cbc`. `main` dalı özgün depoyla aynı tutulur; yayına giden sürüm bu daldadır ve hypothermia15.github.io/uzun-yasam-rehberi/ adresinde yayımlanır.

## Değiştirilmeyenler

- Kanıt kayıtları (`data/evidence.json`), kanıt düzeyleri, kaynaklar, okuma düzeyleri ve diğer sekiz dil olduğu gibidir.
- Türkçe metinler İngilizce kayıtların (`locales/en.json`) birebir çevirisidir; tıbbi içerik, öneri gücü, karşılaştırma yönü, topluluk ve sınırlılıklar değiştirilmemiştir. Uyarlayanın değerlendirmesi eklenmemiştir.

## Yapılan değişiklikler

- **Türkçe dil eklendi:** `locales/tr.json` (arayüz, 38 terim ve 64 kaydın 11 alanı ile kaynak alıntıları), `locales/readers/tr.json` (64 okur kartı), `data/glossary.json` içinde 20 terimlik Türkçe sözlük. `scripts/build.py` dokuzuncu dil olarak Türkçeyi tanıyor.
- **Türkçe sayı yazımı:** ondalık için virgül (0,85), binlik için nokta (3.852.651), yüzde işareti başta (%95). HR, RR, OR, CI, ACM gibi kısaltmalar sözlükteki açıklamalarla eşleşebilmesi için korunmuştur. `scripts/validate.py` Türkçe metindeki sayıları karşılaştırmadan önce İngilizce yazıma çeviriyor (`turkish_numbers`) ve Türkçe ay adlarını (Şubat, Mayıs) tanıyor; diğer dillerin denetimi değişmedi.
- **Sayfa Türkçe açılır:** tarayıcıda kayıtlı bir dil seçimi yoksa varsayılan dil Türkçedir (`src/index.template.html`, `preferredLanguage`). Diğer diller dil seçicide durur. `<html lang>`, başlık, açıklama ve kanonik adres Türkçe sürüme göre güncellendi.
- **Künye:** sayfanın altına uyarlayan, uyarlama notları ve “eğitim ve bilgilendirme amaçlıdır” uyarısı eklendi.
- `index.html` yukarıdaki kaynaklardan `python3 scripts/build.py` ile yeniden üretildi; `python3 scripts/validate.py --check-build` hatasız geçiyor.

## Uyarlayanın notları (Türkiye)

Dokuz kayda, Türkçe görünümde ayrı renkli bir kutu olarak “Uyarlayanın notu · Türkiye” eklendi (`locales/tr.json` içinde `adapterNote`; `src/index.template.html` içinde `adapterNoteHTML`). Notlar özgün metne karışmaz, diğer dillerde görünmez ve kaynak bağlantıları içerir:

- `metformin-diabetes`, `metformin-longevity`, `metformin-adverse-events`: Türkiye'deki ruhsatlı endikasyon (tip 2 diyabet), Türkiye KÜB'ündeki eGFR <30 kontrendikasyonu ve laktik asidoz uyarısı, MHRA'nın B12 izlem önerisi.
- `statins-indicated-patients`: SGK geri ödemesinin SUT 4.2.28'deki uzman raporu ve LDL eşiklerine bağlı olması.
- `aspirin-primary-prevention`: 100 mg asetilsalisilik asidin Türkiye'de reçeteli olması ve Türkiye ürün bilgisinde risk taşıyan hastalarda birincil korumanın endikasyonlar arasında yer alması.
- `dapagliflozin-ckd`: Avrupa'daki KBH endikasyonu; Türkiye KÜB ve SUT durumunun ayrıca kontrol edilmesi gerektiği (bu uyarlamada doğrulanmadı).
- `semaglutide-select`: obezite ve diyabet ürünlerinin dozlarının farklı olması; Türkiye'de obezite ilaçlarının Kasım 2026 itibarıyla cepten ödendiği.
- `hepatitis-c-treatment`: doğrudan etkili antivirallerin 2016'dan beri SUT kapsamında karşılanması; KLİMİK uzlaşı raporu.
- `nmn`: NMN'nin Türkiye'de ilaç değil takviye edici gıda olarak satılması.

Notlardaki ruhsat ve geri ödeme bilgileri Aralık 2026 itibarıyla web kaynaklarından derlenmiştir ve değişebilir; reçeteden önce TİTCK KÜB/KT veri tabanı ve güncel SUT esas alınmalıdır.

## Klinik açıdan gözden geçirilmesi gereken kayıtlar

Bu kayıtlar ilaç, takviye ya da tedavi kararlarına değiniyor. Çeviri İngilizce kayıtlara sadık kalıyor; Türkiye'ye özgü bilgiler yalnızca yukarıdaki not kutularında yer alıyor:

- `metformin-diabetes`, `metformin-longevity`, `metformin-adverse-events`
- `statins-indicated-patients`, `intensive-bp-control`, `aspirin-primary-prevention`
- `dapagliflozin-ckd`, `semaglutide-select`, `hepatitis-c-treatment`
- `nmn`, `spermidine-diet`, `multivitamins`, `vitamin-d-general-population`, `glucosamine-chondroitin`, `anti-aging-drugs-review`
- `potassium-salt` (böbrek hastalığı ve hiperkalemi uyarısı)

Okur kartları bu kayıtlarda da “kendi başınıza başlamayın/bırakmayın, hekiminizle konuşun” çizgisini koruyor.

## Doğrulama

- `python3 scripts/validate.py --check-build`: 9 dil, her dilde 64 kayıt, hata yok.
- Masaüstü ve telefon genişliğinde tarayıcı testi: arama, tablo, ayrıntı penceresi, terim açıklamaları ve PNG paylaşım kartı Türkçe çalışıyor; sitenin içerik güvenlik politikasıyla (CSP) konsol hatası yok.

## 7 Aralık 2026 Güncellemesi

- `manifest.webmanifest`, `sw.js` (`v2`) çevrimdışı PWA desteği, `CITATION.cff`, genişletilmiş Türkçe `README.md` ve Türkçe görünümde (`:lang(tr)`) ilk ekran *"Bu ne · Kimin için · Nasıl kullanılır ve sınırlar"* pusulası eklendi; sosyal paylaşım (`og:image`/`canonical`) adresleri aktif GitHub Pages adresiyle eşitlendi.
