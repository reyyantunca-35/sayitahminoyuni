# 🎯 Gelişmiş Sayı Tahmin Oyunu

Bu proje, HTML, CSS ve JavaScript (Vanilla JS) kullanılarak geliştirilmiş modern ve etkileşimli bir sayı tahmin oyunudur.

## 🚀 Özellikler

*   **⏱️ İki Farklı Oyun Modu:**
    *   **Süreli Oyna:** 50 saniyelik geri sayım süresiyle yarışın!
    *   **Süresiz Oyna:** Herhangi bir zaman sınırlaması olmadan tahmin yapın.
*   **🎨 Zengin Tema Seçenekleri:** 9 farklı göz alıcı tema (Klasik Koyu, Klasik Açık, Çiçekler, Uzay, Orman, Formula 1, Supernatural, Deniz/Kum, Gün Batımı). Temalar arasında `ESC` tuşuyla geçiş yapabilirsiniz.
*   **🏆 Skor Tablosu:** En hızlı ve en az denemede bitiren ilk 10 skoru tarayıcı belleğinde (LocalStorage) tutar. `TAB` tuşuna basılı tutarak skorları görebilirsiniz.
*   **🎹 Klavye Kısayolları:**
    *   `Enter`: Tahmini gönderir.
    *   `ESC`: Tema seçme menüsünü açar/kapatır.
    *   `TAB`: Skor tablosunu gösterir (basılı tutulduğu sürece).

---

## 🌐 GitHub Pages Üzerinde Yayınlama Adımları

Bu oyunu kendi GitHub hesabınızda ücretsiz bir web sitesi olarak yayınlamak için aşağıdaki adımları sırasıyla uygulayabilirsiniz:

### 1. GitHub Üzerinde Yeni Bir Depo (Repository) Oluşturun
1. [GitHub](https://github.com/) hesabınıza giriş yapın.
2. Sağ üst köşedeki `+` simgesine tıklayıp **New repository** (Yeni depo) seçeneğini seçin.
3. Depo adına dilediğiniz bir isim verin (Örn: `sayi-tahmin-oyunu`).
4. Deponun **Public** (Açık) olduğundan emin olun.
5. Sayfanın en altındaki **Create repository** butonuna tıklayın.

### 2. Projenizi GitHub'a Yükleyin (Push)
Projenizin bulunduğu klasörde terminal veya PowerShell açarak sırasıyla aşağıdaki komutları çalıştırın (proje dizininde yerel Git deposu sizin için hazırlanmıştır):

```bash
# Eğer henüz yapılmadıysa, uzak depoyu (GitHub adresinizi) ekleyin:
git remote add origin https://github.com/KULLANICI_ADINIZ/DEPO_ADINIZ.git

# Ana dalı (branch) 'main' olarak adlandırın:
git branch -M main

# Kodlarınızı GitHub'a gönderin:
git push -u origin main
```
> ⚠️ *Not: `KULLANICI_ADINIZ` ve `DEPO_ADINIZ` kısımlarını kendi GitHub kullanıcı adınız ve oluşturduğunuz deponun ismiyle değiştirmeyi unutmayın.*

### 3. GitHub Pages Ayarını Aktifleştirin
1. GitHub deposundaki sayfanızda üst menüden **Settings** (Ayarlar) sekmesine gidin.
2. Sol menüde **Code and automation** başlığı altındaki **Pages** seçeneğine tıklayın.
3. **Build and deployment** başlığı altında yer alan **Source** kısmının **Deploy from a branch** olduğundan emin olun.
4. **Branch** kısmında `None` yerine **`main`** seçeneğini seçin ve yanındaki klasörün `/ (root)` olarak kaldığından emin olup **Save** (Kaydet) butonuna tıklayın.
5. 1-2 dakika bekleyin. Sayfayı yenilediğinizde üst kısımda sitenizin canlı linki görünecektir: `https://kullanici_adiniz.github.io/depo_adiniz/`

Artık web siteniz dünya çapında erişime hazır! 🚀
"# sayitahminoyuni" 
