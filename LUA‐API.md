# LUA-API (kendi scriptini yaz)

Bu sayfa FC27 ST Career Editor'ın Lua API'sinin sık kullanılan parçalarını
özetler. Scriptler `C:\FC 27 Live Editor\lua\` klasörüne konur; en güvenli
yer **`features\`** alt klasörüdür (Setup.bat ile otomatik kurulur, UI'da
"Career Cheats" butonuna bağlanabilir).

## Script iskeleti

```lua
-- features/benim_scriptim.lua

-- kariyer modu disinda cagirilirsa erken cik:
if not IsInCM() then
    MessageBox("ST CE", "Once kariyer modunda olmalisin.")
    return
end

-- ... islem ...

MessageBox("ST CE", "Bitirildi.")
```

## Temel sorgular

| Fonksiyon | Açıklama |
|---|---|
| `IsInCM()` | Kariyer modunda mı (bool) |
| `GetCurrentDate()` | Oyun içi tarih (DATE nesnesi) |
| `GetUserTeamID()` | Kullanıcı takım ID'si |
| `GetTeamName(id)` / `GetPlayerName(id)` | İsim çözümü |
| `GetCompetitionNameByID(id)` | Turnuva adı |

## Oyuncu yazma (yüsek seviye)

```lua
SetPlayerForm(playerid, 100)        -- form 0-100
SetPlayerMorale(playerid, 120)      -- moral
SetPlayerFitness(playerid, 100)     -- fitness
```

Gelişim planı (potansiyel + gelişim hızı):

```lua
if PlayerHasDevelopementPlan(playerid) then
    PlayerSetValueInDevelopementPlan(playerid, "potential", 99)
    -- diğer değerler: "growth" vb. (script içinde örnekler var)
endif
```

Kadronun tüm oyuncu ID'leri (senior team):

```lua
require 'imports/career_mode/helpers'
local ids = GetUserSeniorTeamPlayerIDs()   -- {id1, id2, ...}
for _, pid in ipairs(ids) do
    SetPlayerForm(pid, 100)
end
```

## T3DB ham erişim (tüm tablo/alanlar)

Kariyer veritabanı T3DB formatında; her tablo `GetTable` ile açılır,
kayıtlar iteratif gezilir, alanlar adres + isimle okunur/yazılır:

```lua
local db = LE.db
local players = db:GetTable("players")

local rec = players:GetFirstRecord()
while rec > 0 do
    local pid = players:GetRecordFieldValue(rec, "playerid")
    local ovr = players:GetRecordFieldValue(rec, "overallrating")

    -- yazma:
    players:SetRecordFieldValue(rec, "potential", 99)
    players:SetRecordFieldValue(rec, "isretiring", 0)

    rec = players:GetNextValidRecord()   -- (GetNextRecord = geçersizleri de sayar)
end
```

Tablo/alan listesi:

```lua
local tablos = GetDBTablesNames()             -- {"players", "teams", ...}
local alanlar = GetDBTableFields("players")  -- alan adları
```

> FC 27 şeması için 268 tablo / 9263 alan listesi: data klasöründeki
> `t3db_schema.json` (orijinal LE ile gelir). Sık kullanılanlar:
> `players` (yetenekler, `potential`, `modifier`, `isretiring`,
> `contractvaliduntil` (yıl), `birthdate` (gün), `headassetid`),
> `cmplayers` (kariyer oyuncu aynası), `teamplayerlinks`
> (oyuncu-takım ilişkileri), `playerboots`, `teams`.
>
> **FC 27 notu:** `career_playercontract` tablosu YOK — sözleşme yılı
> `players.contractvaliduntil` alanı. `sharpness` alanı yok.

### Satır silme / ekleme

```lua
-- adres bazlı silme (v1 API):
local rows = GetDBTableRows("teamplayerlinks")
for i, r in ipairs(rows) do
    if r["playerid"].value == hedef_pid then
        DeleteDBTableRowByAddr("teamplayerlinks", r["playerid"].addr)
    end
end
```

> Bir tablodaki satırları silerken önce tüm adresleri topla, sonra
> büyükten küçüğe sil (adres kararlılığı için).

## Tarih (DATE)

```lua
require 'imports/core/date'
local d = DATE:new():FromGregorianDays(players:GetRecordFieldValue(rec, "birthdate"))
d.year = d.year - 3                      -- 3 yas kucult
players:SetRecordFieldValue(rec, "birthdate", d:ToGregorianDays())
```

## Kariyer olayları (otomatik script)

`AddEventHandler("post__CareerModeEvent", fn)` ile kariyer olayları
dinlenir; `fn(events_manager, event_id, event)` imzalıdır. Olay
sabitleri `imports/career_mode/enums` modülündedir
(`ENUM_FCEGameModesCM_EVENT_MSG_*`).

```lua
require 'imports/career_mode/enums'

local function on_cm(events_manager, event_id, event)
    if event_id == ENUM_FCEGameModesCM_EVENT_MSG_DAY_PASSED then
        -- her gun
    elseif event_id == ENUM_FCEGameModesCM_EVENT_MSG_USER_MATCH_COMPLETED then
        -- kullanici maclari
    end
end

AddEventHandler("post__CareerModeEvent", on_cm)
```

Otomatik çalışan scriptler **`autorun\`** klasörüne konur (oyun açılışında
yüklenir). Örnek: `fc27_autoboot.lua`. Tekrar çalıştırılan scriptlerde
çift dinleyiciyi önlemek için global bayrak kullan:

```lua
if _G["BENIM_HOOK"] ~= true then
    AddEventHandler("post__CareerModeEvent", on_cm)
    _G["BENIM_HOOK"] = true
end
```

## Transfer yasağı

```lua
require 'imports/core/managers/transfer_ban_manager'
local ban = TRANSFER_BAN_MANAGER:new()
ban:AddTeam(takim_id, 20990101)   -- 2099-01-01'e kadar
ban:Save()
```

## Player-Career oyuncusu

```lua
require 'imports/career_mode/FCECareerModeUserManager'
local mgr = FCECareerModeUserManager:new()
local papid = mgr:GetPAPID()      -- PAP oyuncusu playerid (0 = PAP yok)
```

## Miniface üretimi

```lua
PlayerCaptureSetOutputDirectory([[C:\FC 27 Live Editor\minifaces]])
PlayerCaptureSetCamera(1)
PlayerCaptureSetSize(256, 256)
PlayerCaptureSetType(1)
PlayerCaptureAddPlayer(playerid, teamid, is_gk)
PlayerCaptureStart()               -- asenkron; ~5 dk/squad
```

## Hata ayıklama

- `Log("mesaj", "INFO")` — `C:\FC 27 Live Editor\Logs\` altında log.
- `MessageBox(baslik, mesaj)` — ekrana pencere.
- Script hatası: `pcall(function() ... end)` ile yakala; hatasız sessiz
  biten scriptten iyidir.
