# Getting-Started (Kurulum)

Tahmini süre: **2-3 dakika**.

## Gereksinimler

- Windows 10/11 (64-bit)
- EA SPORTS FC 27 (uyumlu sürümler `version.json`'da listelenir)
- [Patreon](https://www.patreon.com/st20700) aboneliği

## Adım 1 — İndir

Patreon postundaki zip'i indir **veya** bu repodaki release zip'ini indir.

## Adım 2 — Çıkar

Zip'i kalıcı bir klasöre aç. Örn:

```
C:\FC27 ST CE\
    Launcher.exe
    FCLiveEditor.DLL
    Setup.bat
    FakeEAACLauncher\
    lua\
    ...
```

## Adım 3 — Setup.bat

Klasördeki **`Setup.bat`** dosyasına çift tıkla. Lua scriptlerini data
klasörüne (`C:\FC 27 Live Editor\lua`) kopyalar; pencere kapanabilir.

> Daha önce orijinal Live Editor kullandıysan bu klasör zaten vardır;
> scriptler üzerine yazılır, sorun olmaz.

## Adım 4 — Launcher

1. **`Launcher.exe`**'i çalıştır.
2. Patreon ile giriş yap (aboneliğin aktifleşmediyse "not a member" hatası
   alırsın — 1-2 gün bekleyebilir).
3. Launcher'ın oyun içine düştüğünden emin ol (FC 27 ikonu görünmeli).
4. Oyunu **sadece launcher üzerinden** başlat.

## Oyun içinde

1. Kariyer modunu aç / mevcut kariyere gir (menü ve lobide butonlar islemez).
2. Menüye geldiğinde **F9** ile editör arayüzünü aç.
3. *Miscellaneous Features* panelinde üç bölümü görürsün:
   **Career Cheats · Appearance · Tools** (19 buton, tooltip'li).
4. Bir butona bas → işlem anında RAM'e yazılır.
5. **Her değişiklikten sonra oyunda KAYDET yap.**

## Kaldırma

1. `C:\FC 27 Live Editor\lua` içindeki `fc27_*` dosyalarını sil
   (veya orijinal LE kurulumu üstüne kur).
2. `LiveEditorClearRegistry.reg` dosyasını çalıştır (registry'den LE
   girişlerini temizler).
3. `C:\FC27 ST CE` klasörünü sil.

## Sorun giderme

| Belirti | Çözüm |
|---|---|
| Launcher "Could not reach server" | İnternet + abonelik durumu (bkz. [Home/SSS](https://github.com/stunatasdemir/FC27-Career/wiki)) |
| F9 hiçbir şey yapmıyor | Oyunu launcher'dan başlattığından emin ol; kariyer modunda ol |
| Butonlara basınca hata penceresi | Hata metnini Issues'a yapıştır: [Issues](https://github.com/stunatasdemir/FC27-Career/issues) |
| Oyun launcher'dan açılmıyor | EA App yerine Steam'i (veya tersini) dene; Windows Defender geçici kilitlemiş olabilir |
