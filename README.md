# ♠ Hold'em — Online Texas Hold'em

Sunucu-otoriter (anti-hile) online Texas Hold'em. Tüm oyun mantığı sunucuda
çalışır; her oyuncuya **yalnızca kendi kapalı kartları** gönderilir. Deste ve
diğer oyuncuların kartları showdown'a kadar tarayıcıya gitmez —
"İncele / F12" ile hile yapılamaz.

- **Backend:** Python · FastAPI · WebSocket (saf Python oyun motoru)
- **Frontend:** React (CDN, build adımı yok) — tek `index.html`
- Hesap sistemi: **e-posta + davet kodu + kullanıcı adı + şifre** ile kayıt
- Herkeste **$10.000** sahte çip, blinds $250/$500, auto-rebuy
- İki masa: **Online** (gerçek oyuncular) ve **Antrenman** (sunucu botlarına karşı)
- İnteraktif **tutorial** + **?** ile yazılı kurallar
- **Admin** paneli ve admine bağlı **el ipucu** (Liar's Bar tarzı)

## Çalıştırma (Windows)

```powershell
cd poker
.\run.ps1
```

> PowerShell scripti `.\run.ps1` ile çağrılmalı (düz `run.ps1` çalışmaz).

İlk çalıştırma sanal ortamı (`.venv`) kurup bağımlılıkları yükler. Sonra:

- Bu bilgisayardan: <http://localhost:8000>
- **Aynı ağdaki** telefon/dizüstü için script'in yazdığı `http://<IP>:8000` adresini aç.
  (Windows Defender Güvenlik Duvarı ilk seferde izin isteyebilir → "Erişime izin ver".)

## Hesap, davet kodu ve admin

- **Kayıt** için e-posta, **davet kodu**, kullanıcı adı ve şifre gerekir.
- **Davet kodu** `POKER_DAVET_KODU` ortam değişkeninden gelir. Vermezsen sunucu her
  açılışta rastgele bir kod üretir; ilk kayıt için `backend/invite_codes.json`
  dosyasından okuyabilir ya da sabitleyebilirsin:

  ```
  $env:POKER_DAVET_KODU = "kendi-kodun"
  ```

- **Admin:** `POKER_ADMIN_EMAILS` ortam değişkenindeki e-posta(lar)la kaydolan hesap
  admin olur (virgülle ayır). Tanımlı değilse hiçbir hesap admin olmaz.
- Admin masadayken sağ üstteki **🛠️ Admin** ile: bot ekleme, oyuncu atma (kick),
  çip verme/silme, **el ipucu** aç/kapa, davet kodu yönetimi yapabilir.
- **El ipucu** açıkken her oyuncu kendi o anki en iyi elini ("Çift", "Floş"…) görür.

## Tek başına denemek

Antrenman masası zaten sunucu botlarıyla gelir. İstersen ekstra oyuncu eklemek için:

```powershell
cd backend
..\.venv\Scripts\python.exe bot.py "Bot Dora" online   # online masaya bir bot
```

## Testler

```powershell
cd backend
..\.venv\Scripts\python.exe test_engine.py   # 2000 el + ayrılma + el-değerlendirme
..\.venv\Scripts\python.exe test_ws.py       # uçtan uca anti-hile + çok-sokak (sunucu açıkken)
..\.venv\Scripts\python.exe test_admin.py    # davet/admin/ipucu (sunucu açıkken)
```

## Yapı

```
backend/
  app.py            FastAPI: /ws WebSocket + statik frontend + iki masa + admin
  accounts.py       Kayıt/giriş (pbkdf2), davet kodları, admin e-postaları
  poker/
    cards.py        Deste (kriptografik karıştırma)
    evaluator.py    7→5 kart el değerlendirme + el-ipucu etiketi
    engine.py       Masa + bahis turları (TÜM mantık burada)
    bot_ai.py       Basit bot stratejisi
  bot.py            Manuel test için ws bot istemcisi
  test_engine.py / test_ws.py / test_admin.py
frontend/index.html  React tek sayfa (giriş · lobi · masa · tutorial · yardım · admin)
```

Veri dosyaları (otomatik oluşur): `backend/accounts.json`, `backend/invite_codes.json`.

## Sırada (deploy / sonraki adımlar)

- İnternete açma (Railway/Render/Fly) — `0.0.0.0:$PORT` zaten hazır
- Çok masa / lobi listesi, sohbet kutusu, kalıcı çip bakiyesi
- Mobil dokunmatik iyileştirmeleri
