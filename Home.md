
# FC27 ST Career Editor

**EA SPORTS FC 27** Kariyer Modu editörü — Patreon aboneliğiyle erişim.
Oyun içi arayüzden (F9) tek tıkla: kadro potansiyeli, sözleşme, form/morale,
görünüm ve 19 kariyer hilesi.

> Sürüm: **v1.0.0** · Oyun: EA SPORTS FC 27 · Windows 10/11

## Kurulum

Kurulum için [Getting-Started](https://github.com/stunatasdemir/FC27-Career/wiki/Getting-Started)
sayfasına bakın — 4 adımda biter.

## Özellikler

### Career Cheats
| Buton | İşlev |
|---|---|
| 99 OVR + 99 POT | Kadrodaki herkesin 33 yeteneği + genel 99, potansiyel 99, modifier 0 |
| Set Potential | Kadro potansiyel + gelişim hedefine ayarlar |
| Max Fitness/Form/Morale | Kadronun form/morale/fitness'ı anında max |
| Heal Injuries | Yara + kart temizliği |
| Extend Contracts +4y | Kadro kontrat bitişini +4 yıl uzatır |
| Stop Retirements | Tüm oyuncuların emeklilik bayrağını kaldırır |
| Delete Generated | AI üretimi oyuncular (id ≥ 460000) silinir — geri alınamaz |
| Modifier = 0 | Gizli OVR modifier'ını sıfırlar |
| Youth Optimize | Scouting'de bulunan gençlere potansiyel aralığı |
| Youth Academy | Youth development puanı max + genç takviyesi |

### Appearance
| Buton | İşlev |
|---|---|
| Unlock All Boots | Tüm botları açar (kilit + embargo temizliği) |
| Untuck Shirts | Tüm formalar dışarı çıkık |
| Medium Socks | Tüm çoraplar orta uzunluk |
| Minifaces (Squad) | Kadro için miniface üretimi (~5 dk) |
| Fix Headmodels | Face-scan headmodel uygular, yoksa generic |

### Tools
| Buton | İşlev |
|---|---|
| Everyone 16 Y.O. | Tüm oyuncuların yaşını 16 yapar (kendi kariyeriniz için) |
| PAP All Playstyles | Player-Career oyuncusuna tüm playstyle'ler (otomatik yeniden uygulama) |
| Transfer Ban All | 2099'a kadar tüm takımlara transfer yasağı |
| Auto Boost ON/OFF | Otomatik modun (otoboot) aç/kapa düğmesi — varsayılan AÇIK |

### Otomatik mod (otoboot)
Her gün + maç öncesi otomatik iyileşme ve form/morale/fitness tazeleme;
haftalık kadro potansiyel artışı. Paneldeki **Auto Boost ON/OFF**
butonuyla oturum boyunca açılıp kapatılabilir; kalıcı kapatmak için
`lua\autorun\fc27_autoboot.lua` dosyasını silin.

## Sık Sorulan

**EA AntiCheat / ban?**
Launcher, oyunu başlatırken EA sunucu bağlantısını keser; launcher'dan
başlatılan oyun çevrimdışı sayılır. Normal yoldan (Steam/EA App) açtığınızda
program devre dışıdır.

**Kayıtlarımı bozar mı?**
Scriptler yalnızca anımsayıcıdaki (RAM) kariyer veritabanını yazar; diskteki
kayıt ancak siz KAYDET dediğinizde güncellenir. Yine de önemli kayıtlarda
yedek alın.

**Hangi FC 27 sürümleri uyumlu?**
Repodaki `version.json` takip edilir (1.0.141.x ve 1.0.140.x serisi).

**Giriş yapamıyorum / "Could not reach server"?**
1. Aboneliğin aktifleştiğinden emin ol (1-2 gün sürebilir).
2. İnternet bağlantını kontrol et.
3. Yine olmuyorsa Issues'dan yaz:
   [GitHub Issues](https://github.com/stunatasdemir/FC27-Career/issues)

## Belgeler

- [Getting-Started](https://github.com/stunatasdemir/FC27-Career/wiki/Getting-Started)
- [LUA-API](https://github.com/stunatasdemir/FC27-Career/wiki/LUA-API) — kendi
  scriptinizi yazmak için

## Destek

- [GitHub Issues](https://github.com/stunatasdemir/FC27-Career/issues)
- [GitHub profili](https://github.com/stunatasdemir)
- [Patreon](https://www.patreon.com/st20700)
