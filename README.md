# veri-madenciligi

**BIL545 Veri Madenciliğinde İleri Konular · 2026-2027 Güz**
**Öğrenci:** İbrahim Alpsoy (bireysel çalışma)
**Öğretim üyesi:** Dr. Öğr. Üyesi Selma Güzel

## Proje 1 (Vize)
**Konu:** 9.27 Kickstarter projelerinin başarısı
**Soru (tek cümle):** Bir Kickstarter projesinin hedef tutarını toplayıp toplayamayacağı, yalnız proje yayına girerken bilinen bilgilerden (kategori, ülke, hedef tutar, kampanya süresi, başlangıç tarihi, proje adı) ne kadar doğru tahmin edilebilir ve bunu en çok hangi özellikler belirler?
**Hedef:** `basarili` (`state` = successful -> 1, failed -> 0)
**Kapsam:** Bireysel çalışma: Bölüm 1, 2 ve 3

| | |
|---|---|
| **Defter** | [`proje1/Ibrahim_Alpsoy_BIL545_Veri_Madenciligi_Vize.ipynb`](proje1/Ibrahim_Alpsoy_BIL545_Veri_Madenciligi_Vize.ipynb) |
| **Google Colab** | [Defteri Colab'da aç](https://colab.research.google.com/github/ibrahimalpsoy/veri-madenciligi/blob/main/proje1/Ibrahim_Alpsoy_BIL545_Veri_Madenciligi_Vize.ipynb) |
| **Sunum videosu** | [Google Drive](VIDEO_LINKI) |

## Veri kümesi ve lisans
| Alan | Bilgi |
|---|---|
| Kaynak | [Kaggle · Kickstarter Projects (kemical)](https://www.kaggle.com/datasets/kemical/kickstarter-projects) |
| Dosya | `ks-projects-201801.csv` (378.661 proje, 15 sütun) |
| Dönem | Nisan 2009 - Ocak 2018 başlangıçlı projeler |
| Lisans | CC BY-NC-SA 4.0 |

## Verinin indirilmesi
Veri depoya konmadı. Defterin "Veriyi yükleme" hücresi önce çalışma klasöründe `ks-projects-201801.csv` dosyasını ya da Kaggle'dan inen zip dosyasını arıyor, bulamazsa `kagglehub` ile Kaggle'dan indiriyor. Kaggle indirmeye izin vermezse Kaggle sayfasındaki **Download** düğmesiyle inen zip dosyasını Colab'ın Dosyalar paneline yükleyip hücreyi yeniden çalıştırmak yeterli.

## Defterin çalıştırılması
1. Defteri Colab'da açın: [Colab'da aç](https://colab.research.google.com/github/ibrahimalpsoy/veri-madenciligi/blob/main/proje1/Ibrahim_Alpsoy_BIL545_Veri_Madenciligi_Vize.ipynb)
2. **Çalışma Zamanı -> Tümünü çalıştır**. Bende baştan sona yaklaşık 12 dakika sürdü. Sürümler ilk hücrede yazdırılıyor, tohum `SEED = 42`.
3. Sonuçları scikit-learn 1.6.1 ve pandas 2.2.3 ile ürettim; bütün sürümler `requirements.txt` dosyasında. Yerelde çalıştırmak için: `pip install -r requirements.txt`. Weka kontrolleri (1.7 ve 3.4) için Java gerekiyor; defter Weka'nın `weka.jar` dosyasını kendisi indiriyor.
4. Defter Proje 2 için `p1_temiz_veri.csv`, `p1_hat.joblib` ve `p1_protokol.json` dosyalarını üretiyor. Bunlar veri içerdiği için depoya konmadı.

### Depo yapısı
```
veri-madenciligi/
├── README.md            bu dosya
├── requirements.txt     sonuçları ürettiğim paket sürümleri
├── .gitignore           veri ve ara dosyaların depoya girmesini engelliyor
└── proje1/
    └── Ibrahim_Alpsoy_BIL545_Veri_Madenciligi_Vize.ipynb
```

| Klasör | İçerik | Teslim |
|---|---|---|
| `proje1/` | Proje 1 defteri (vize): Bölüm 1-3, varsayım defteri, katkı ve yapay zekâ beyanları, kaynaklar | Vize |
| `proje2/` | Proje 2 defteri (final) | Final |

## Sonuç özeti
331.675 sonuçlanmış Kickstarter projesinin %40,4'ü hedefine ulaşmış. Modelleri bunlardan rastgele seçtiğim 40.000 projeyle kurdum ve yalnız proje yayına girerken bilinen bilgileri kullandım.

| | Ne buldum? |
|---|---|
| **En iyi skor** | Gradyan artırma ROC AUC 0,752 ± 0,004 aldı (makro F1 0,671). Lojistik regresyon 0,725, baseline 0,500. Rastgele ormanla (0,743) farkı önceden seçtiğim 5x2cv t-testinde anlamlı çıkmadı (p = 0,066). |
| **Geleceğe genelleme** | 2009-2016 projeleriyle eğitilen model 2017 projelerinde AUC 0,766 aldı. Ama 2009-2013 ile eğitilen lojistik regresyon 2014'te 0,57'ye düştü: Kickstarter Haziran 2014'te personel onayını zorunlu olmaktan çıkarınca proje sayısı arttı ve başarı oranı %28'e indi. |
| **Başarıyı en çok belirleyenler** | Hedef tutar (100 bin USD üstünde başarı %10, 1.000 USD altında %55), kategori (Theater, Dance, Comics en başarılı; Apps, Web, Software en başarısız), kampanya süresi ve başlangıç yılı. |
| **En büyük tuzak** | Destekçi sayısı ve toplanan para kampanya bitince belli oluyor ve sonucu neredeyse birebir veriyor: modele katılınca AUC 0,9999 oluyor. Proje adını bütün veride hedef kodlamak da AUC'yi 1,000 yapıyor. |
| **Simpson paradoksu** | Art toplamda Design'dan başarılı (%44,9'a karşı %41,6), ama aynı hedef dilimindeki projeler karşılaştırılınca dört dilimin dördünde Design önde. Art projeleri daha küçük hedef koyuyor. |
| **Birliktelik kuralları** | "2009-2013 & hedef < 1.000 USD -> başarılı" (güven 0,66) ve "kısa ad & 2014-2015 & hedef > 20.000 USD -> başarısız" (güven 0,89) gibi kurallar modelin önemli bulduğu özniteliklerle aynı hikâyeyi anlatıyor. Weka aynı 171 kuralı buldu. |

**Sınırlar:** Hedef bir vekil: "hedef tutarı topladı mı" sorusunu ölçüyor, ürünün teslim edilip edilmediğini değil. İptal edilen projeleri hedef dışı bıraktım. Bulduklarım ilişki, neden-sonuç değil: hedefi düşürmek bir projeyi başarılı yapmaz, düşük hedefli projeler zaten farklı türde projeler olabilir.

Ayrıntılar, grafikler ve bütün sayılar defterde.

## Katkı beyanı
Projeyi bireysel olarak yaptım; bütün bölümlerde (1.1-3.4), varsayım defterinde, README'de ve sunumda tek çalışan benim. Yapay zekâ beyanı defterin sonunda.
