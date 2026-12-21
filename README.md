# FINEST Intelligence Academy V2.2
Dr. Zehra Yalnız — Lisansüstü etkileşimli iktisat, finans, istatistik ve ekonometri laboratuvarı.

## Kullanım
- index.html dosyasını güncel Chrome/Edge ile açınız. Sunucu, parola veya kurulum gerekmemektedir.
- Veri merkezi: beş sentetik örnek veri seti ve yerel Excel (.xlsx) / CSV yükleme (en fazla 5 MB, 10.000 veri satırı, 40 sütun). Ana ekranın ve tüm analiz sekmelerinin en üstündeki mavi yerel Dosya seç (Choose File) düğmesi veya sürükle-bırak ile kendi dosyanızı açınız. Excel sayfasını ve sütun başlıklarının satır numarasını seçiniz; Seçilen sayfayı yükle düğmesine basınız. İlk sayfa ilk dolu satır başlık kabul edilerek otomatik denenir; gerekirse ayarlayınız. Yüklenen veriyle ileri analize geç düğmesiyle kendi veri setinizi kullanınız. Analiz sekmelerinde Kendi verim (Excel / CSV) de seçilebilir.
- İleri analiz merkezi: 24 yeni analiz seçeneği. Yöntem ve veri setini seçiniz, Y/X ve model özelindeki parametreleri belirleyiniz, Analizi çalıştır düğmesine basınız. Sonuçları CSV olarak indiriniz.
- V1.0'ın istatistik, OLS/HC3, FE/CR1, ADF, ARDL, Granger, örneklem dışı tahmin, portföy ve NBD laboratuvarları korunmaktadır.
- 60 soru, 17 uygulama görevi; kişisel sonuçlar tarayıcı içinde değerlendirilmektedir.
- Sentetik örnek veriler ampirik araştırma verisi değildir. Kendi veriniz tarayıcıda işlenmektedir; sunucuya gönderilmemektedir.

## Excel yükleme notları
- ZIP dosyasını çıkarıp index.html dosyasını Chrome/Edge ile doğrudan açınız. ChatGPT dosya önizlemesi yerine tarayıcıdaki yerel sayfayı kullanınız.
- Dosya seçicisi açılmazsa Excel’den sütun başlıklarıyla birlikte tabloyu kopyalayınız; Excel’den kopyala / yapıştır düğmesiyle açılan alana yapıştırıp yükleyiniz. Sekmeyle ayrılmış Excel hücreleri ve ondalık virgül desteklenmektedir.
- Eski .xls dosyalarını .xlsx olarak kaydediniz. Şifreli ve özel arşiv biçimleri desteklenmemektedir.
- Sütun başlıkları dolu ve benzersiz olmalıdır. Bir sütunda sayısal değerler ile açıklama metinleri karıştırılmamalıdır. Boş hücreler eksik kabul edilir. Excel tarihleri ISO biçiminde okunmaktadır. Formüller çalıştırılmamakta, dosyada kayıtlı sonuçları okunmaktadır; sonuç kaydedilmemişse eksik sayılmaktadır.
- Veriler yalnızca oturum belleğinde tutulmaktadır. Sayfa yeniden yüklenirse dosyanızı yeniden seçiniz.

## Bilimsel kapsam
İleri analiz merkezi: WLS, tek içsel/tek araç 2SLS, Logit, Probit, Poisson, kantil (ADMM; çıkarım yok), iki dönem DiD, Between, FD, RE/Hausman (dengeli veri ve klasik varsayım), FE Driscoll–Kraay, Pesaran CD, CCEMG, Newey–West, KPSS, Engle–Granger (iki seri), ECM, çok değişkenli ARDL, NARDL dinamik regresyonu (sınır/Wald testi yok), VAR (denklem OLS), ARIMA (CSS, p/q≤2; tam ML/çıkarım yok), JB/Ljung–Box/BG/RESET, Chow, GARCH(1,1) koşullu ML (çıkarım yok).
Özgün HSCC/HSCC3, RCS-ARDL, XTIE2, XTXAI, PIRNEX ve PAE henüz hesaplanmamaktadır. Dinamik panel GMM, PMG, CS-ARDL, Johansen/VECM, PP, panel birim kök/eşbütünleşme, ARDL/NARDL bounds testi ve büyük ML modelleri gelecekte doğrulanmış Python/R/Stata motorlarının entegrasyonunu gerektirmektedir.
Model sonuçlarının yayın veya araştırma amacıyla kullanılmadan önce referans yazılımla aynı örneklem, model, kovaryans ve serbestlik derecesi altında doğrulanması gerekmektedir.

## Doğrulama
V2.2’de ana ekranın yerel dosya seçicisinden Excel yükleme ve Excel’den yapıştırma tarayıcıda doğrulanmıştır. V2.1 Excel yükleme testi: iki sayfalı bir .xlsx dosyasıyla dosya seçme, 30 gözlem/7 sütun içe aktarma, tarih ve ondalık virgüllü sayısal metin dönüşümü, WLS analizi ve üçüncü satırı başlık olan ikinci sayfadan 27 gözlem/2 sütun içe aktarma tarayıcıda doğrulanmıştır. V2.0 sürümünde 24 yeni seçeneğin tamamı örnek veriyle tarayıcıda çalıştırılmıştır. Bağımsız NumPy/SciPy kontrolleri WLS, IV ve HC1, GLM olabilirliği, kantil kaybı, HAC, KPSS, EG, panel eğimleri, DiD, VAR, ARIMA CSS hata ölçütü ve GARCH olabilirlik hesabını doğrulamıştır. Optimizasyon ve çıkarımın tüm veri senaryoları için geçerli olduğu iddia edilmemektedir.
Kaynaklar uygulamanın Yöntem ve kaynaklar bölümündedir.

## GitHub Pages
Bu paketin içeriğini ayrı bir public repository köküne çıkarınız. Settings → Pages → Deploy from a branch → main → /(root) → Save.
