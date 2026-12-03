# SEO Yapılacaklar (Sana Kalan Az Kısım)

Ben teknik SEO düzeltmelerini site dosyalarında yaptım. Aşağıdakiler hesabınla/girişle yapılması gerekenler; ben yapamam.

## 1) Google Search Console (5 dk)
- https://search.google.com/search-console adresine git.
- "Domain" veya "URL prefix" ile `https://mdbehiri-hue.github.io/mohammedbehiri/` ekle.
- Doğrulama için HTML dosyası yöntemi en kolay (repo’ya doğrulama dosyasını yükle).
- Sol menüden **Sitemap** açıp şunu gönder: `sitemap.xml`

## 2) Bing Webmaster Tools (2 dk)
- https://www.bing.com/webmasters adresine git.
- Search Console’dan içe aktar seçeneğini kullan.
- Sitemap otomatik gelmezse `https://mdbehiri-hue.github.io/mohammedbehiri/sitemap.xml` ekle.

## 3) Google İşletme Profili (10 dk, yerel görünürlük için çok önemli)
- https://business.google.com/ ile profil oluştur.
- Sanatçı/atölye/hizmet bilgilerini gir: isim, İstanbul, telefon/e-posta, web sitesi linki.
- Eser fotoğrafları ve atölye fotoğrafları ekle.
- Gerçek öğrenci/müşterilerden yorum iste.

## 4) Sosyal/Platform (opsiyonel ama faydalı)
- Instagram bio’da site linki sabit kalsın.
- YouTube video açıklamalarına site linki ekle.
- Pinterest’e eser görselleri yükleyip siteye link ver.
- Mümkünse sanat/kültür sitelerinde profil/röportaj backlink’i al.

## 5) Değişiklikleri Yayınla
Ben dosyaları yerelde güncelledim. Yayınlamak için repo klasöründe:

```powershell
cd "C:\Users\MUAZ\Documents\Varsayılan Proje\mohammedbehiri-site"
git add -A
git commit -m "SEO iyileştirmeleri: meta, schema, sitemap, hreflang"
git push
```

`git push` için GitHub hesabına giriş yetkin gerekir. Eğer push hata verirse bana hatayı at, çözerim.
