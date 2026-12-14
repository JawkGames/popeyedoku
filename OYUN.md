# Popeye Doku (Mappy Puzzle)

## Yapı (2026-12-13)
- MappyBlast reposundaki Mappy Puzzle'ın birebir kopyası. Launcher ve Mappy Jump yok; `index.html` doğrudan bulmacayı açar.
- Kayıt `fareBulmaca.v1`. Dil ayarı `mappyLang` (dil tuşu yok; kayıt yoksa tarayıcı/telefon dili, listede yoksa İngilizce).
- Duraklat kartında yalnızca "Devam et" var ("Ana sayfa" launcher'a gidiyordu, kaldırıldı).

## Dil sistemi (2026-11-18)
- 11 dil, bu sırayla (dil tuşu da bu sırayla döner): `tr` Türkçe, `en` English, `zh` 中文 (sadeleştirilmiş), `hi` हिन्दी, `es` Español, `fr` Français, `ar` العربية, `bn` বাংলা, `pt` Português, `ru` Русский, `ur` اردو.
- Varsayılan: kayıt yoksa tarayıcı dili (`navigator.languages`, ilk eşleşen) listede ise o, değilse İngilizce. Oyunda dil seçme tuşu yok.
- Sayfanın `<script>` başında üretilmiş blok var: `/* @@I18N-BEGIN */ … /* @@I18N-END */`. İçinde `LANGS`, o sayfanın kullandığı anahtarlarla `I18N` sözlüğü (anahtar → 11 dillik dizi, sıra yukarıdaki gibi) ve ortak kod: `readLang()`, `setLang()`, `saveLang()`, `t(key, a, b…)` (`{0}`, `{1}` yer tutucuları; eksik çeviri → İngilizce), `textDir(el)`, `fitText(el)` / `fitAll(root, sel)`, `LANG_NAMES`, `LANG_CODES`.
- Çeviri eklemek / düzeltmek: `I18N` içindeki ilgili satır elle düzeltilir. HTML'deki Türkçe yazılar yalnızca yedek; açılışta `applyTexts()` seçili dille değiştirir.
- Arapça ve Urduca: yalnızca yazı kaplarına `dir="rtl"` (kartlar, öğretici kutusu, kural şeridi); oyun yerleşimi değişmez.
- Yazı tipi: Baloo 2 (Latin + Devanagari). Dil seçilince eksik yazı ailesi Google Fonts'tan yüklenir (`LANG_FONTS`): zh → Noto Sans SC, ar/ur → Baloo Bhaijaan 2, bn → Baloo Da 2, ru → Nunito. `--font` yığınında ayrıca sistem yedekleri (Noto Sans, Noto Sans Devanagari/Bengali, Noto Naskh Arabic, PingFang SC, Microsoft YaHei, system-ui) var; kutu görünmez. ar/ur/hi/bn/zh'de harf aralığı 0.
- Uzun çeviriler: kart başlığı, satır tuşu yazıları ve tuş yazıları sığmazsa `fitText` yazıyı en çok %40 küçültür (kart açılınca, yeniden boyutlanınca, yazı tipi gelince). Puzzle plakasındaki kelime (`BÖLÜM` / çevirisi) rakamlarla birlikte sığacak kadar küçülür (`fitPlaque`, en az 5cqw).
- Geri/ileri ile önbellekten açılan sayfa başka dilde kaldıysa yenilenir (`pageshow`).


## Mappy Puzzle

Queens tarzı mantık bulmacası: her satır, sütun ve renkli bölgede 1 polis fare var, fareler birbirine (çapraz dahil) değmez.

## Oynanış
- Tek dokunuş: pati koyar ya da kaldırır (kapalı ↔ pati, "burada yok" işareti). Hemen olur, kontrol edilmez, bedava; 8 pop döngüsü sesi.
- Çift dokunuş (aynı kareye 300 ms içinde 2. dokunuş): açma denemesi. 1. dokunuşun değişikliği geri alınır, sonra fare varsa çıkış + idle animasyonu ve fare sesi; yoksa −1 can, titreme, kısa siyah-beyaz, titreşim ve kare pati olarak kalır. Açık fareye dokunmak bir şey yapmaz. `dblclick` yok sayılır (yakınlaştırma olmaz).
- Sol üstteki ilk tuş (`ik-yeniden`, "Bölümü baştan başla"): aynı bulmacayı baştan başlatır.
- 3 can (kalp paneli). Can bitince ödüllü reklam = canlar dolar (`Ads.rewarded('can')`).
- Ampul (5 hak): fare olamayacak en fazla 5 kareyi patiler. Büyüteç (3 hak): bir fareyi açar. Hak bitince reklam +2.

## Ekran yerleşimi (yukarıdan aşağı, 360×740'ta kaydırmasız)
- Ölçek: tüm boyutlar `--u` biriminin katı (`calc(N*var(--u))`). `fitLayout()` (yüklenince, resize, orientationchange, tam ekran, yazı tipi yüklenince, her tablo kuruluşunda): u = max(min(genişlik/390, yükseklik/844), min(1, genişlik/360)) px; CSS'te `min(100vw/390, 100dvh/844)` yedeği. 360–390 px telefonda u = 1, 1072×1918'de ≈ 2.27; yatayda yükseklik belirler. Sahne genişliği sınırsız; kartlar (`--cw` = min(88vw, 360u)) da u ile büyür.
- `--uc` (üst/alt blok birimi, ≤ u): sahnenin içinde `--u` = `--uc` (üst çubuk, kural şeridi, yardım tuşları, tam ekran tuşu, reklam bandı). `fitLayout()` blok yüksekliğini ölçer (uc ile doğrusal) ve uc = (yükseklik − tam genişlik tablo boyu) / blok, en az 0.72u, en çok u. Yine sığmazsa tablo küçülür (`.board-wrap` formülü). Kartlar sahne dışında, `--u` ile kalır. Gösterge sırası kalktığından (2026-11-18) uc çoğu telefonda u'ya döndü. Ör.: 360×740 uc = 1 (kare 57 px), 390×844 uc = 1 (kare 62 px), 1072×1918 uc ≈ 2.26 (u 2.27), 768×1024 ve 1366×768'de uc tabanda (0.72u), tablo yüksekliğe göre ortalı.
- Tablo tam genişlik: sahnenin yan boşluğu yok (yalnızca `env(safe-area-inset-*)`), tablo çerçevesinin dış kenarı ekranın sol/sağ kenarına değer.
- `--bw`: tablo çerçevesinin genişliği (en az üst çubuğun sığdığı 352uc). Üst çubuk ve kural şeridi bu genişlikten 16uc dar (her yanda 8uc iç boşluk), benzetici banner tam `--bw`; tam ekran tuşu çerçevenin sağ kenarından 8uc içeride.
- Üst çubuk tek sıra (grid `auto 1fr auto`): solda `ui-ayar`, `ui-pause`, `ik-yeniden` yan yana (42u, en az 40 px, arası 3u); ortada bölüm plakası (en çok 180u, orta sütuna sığar; yazı/rakam plakayla orantılı `cqw`) ve altında 3 kalp (`#lives.hearts`, çerçevesiz, 22u, `kalp-dolu` / `kalp-bos`, `role="img"` "Kalan can: x / 3", can bitince `.out` gri/soluk); sağ üstte para paneli (en az 72u).
- Gösterge sırası yok (2026-11-18 kaldırıldı): süre ekranda gösterilmez ama arka planda işler (yıldız, ZP, kazandın kartındaki "Süre"); bulunan/N sayacı yerine bölge sekmesi ilerlemeyi gösterir. Plakadaki yıldızlar da kalktı (`lastStars` kayıtta duruyor, kazandın kartı yıldız gösterir).
- Kural şeridi (`.rules-slot` içinde): beyaz yuvarlak şerit, 3 küçük kart (12 px kare/pati/fare ile 3×3 mini resim + yazı): "Her renkte 1 fare", "Her satır ve sütunda 1 fare", "Fareler birbirine değmez". Öğretici yazı kutusu (ve bölüm 1 kural balonu) açıkken şeridin yerini alır (şerit gizlenir, kutu en az şerit boyunda, uzunsa aşağı uzar); kutu kapanınca şerit geri gelir.
- Bölge sekmesi: çerçevenin üst kenarına yapışık, çerçeve renginde sekme (`#regTab`, `role="img"`, "Bulunan fareler: x / N"). Her bölge için sırayla mini kare (düz `kare-N` + `fare-cikis` 0. kare = boş delik), boyu tablo karesinin yarısı (`47.7em / n`). O bölgenin faresi bulununca aynı sprite oynatıcıyla (`startPet`) çıkış → idle. Her bölüm başında / baştan başlatınca yeniden kurulur.
- Tablo: olabildiğince büyük, kalan yüksekliğe sığar (`.play` boy kabı; genişlik = min(sahne içi, (yükseklik − 92u) / (1.018 + 0.477/N))). Boşluklar yarıya indi: `.tray` kenar dolgusu 1.3em, `.well` dolgusu 1em, karenin hücre içindeki payı her yanda %1.5 (resim %97); fare `.pet` %85.2 (resim karenin %87.8'i), ortalı. (1em = tablo genişliğinin %1'i.) Üst blok yukarıda, tablo + yardım çubuğu kalan alanda dikey ortalı.
- Yardım çubuğu: ampul + büyüteç (72u, arası ~2 tuş = 144u; dar çerçevede tam ekran tuşuna yer kalsın diye `--bw − 248u`'ya, en az 20u'ya iner), tablonun 14u altında, ortalı.
- En altta 60u reklam bandı (`#adBand`). Tam ekran tuşu (44u) sağ altta bandın hemen üstünde, çerçevenin sağ kenarına hizalı.
- Banner: `Ads.banner()` bölüm başında; yalnızca bölüm > 5, `noAds` değil, öğretici değil. `Ads.provider.showBanner()` / `hideBanner()`; benzetici bantta 50u yüksek, çerçeve genişliğinde ortalı açık gri "Reklam" şeridi çizer. Bölüm 6'dan önce bant boş durur.

## Bölüm sistemi
- Bölümler oyun içinde üretiliyor (tohumlu RNG), hep tek çözümlü ve tahminsiz çözülebilir.
- Tablo: 1–3 → 4×4, 4–7 → 5×5, 8–13 → 6×6, 14–22 → 7×7, sonrası 8×8 (8 renk kare olduğu için şimdilik tavan).
- Zeka puanı (ZP) süre/hata/yardım kullanımına göre güncellenir; 10. bölümden sonra testere dişi zorluk, 5'te bir zor bölüm + nefes bölümü.
- Bölüm 0: rehberli 4×4 eğitim, "Geç" tuşu. Gösterilen kareler çift dokunuşla açılır; ilk fareden sonra otomatik patiler gösterilir ve "Tek dokunuş pati koyar ya da kaldırır." yazısı çıkar.
- Kayıt: localStorage `fareBulmaca.v1`.

## Ayarlar & sesler
- Sol üstte `ui-ayar` tuşu (bkz. Ekran yerleşimi).
- "Ayarlar" kartı: dikey satır listesi (200 px sütun, simge 56 px solda, yazı 20 px sağda). Müzik / Ses / Titreşim, her biri `aria-pressed` satır tuşu (açık/kapalı simge + yazı + "Açık"/"Kapalı"), son satır `ik-kapat` "Kapat". Kayıtta `music`, `sfx`, `vibe` (varsayılan hepsi açık). Kart açıkken süre durur.
- `playSound` `sfx` kapalıysa çalmaz; `vibrate()` `vibe` kapalıysa titremez.
- Müzik: `Music` nesnesi, tek `Audio('muzik.mp3')`, döngü, ses .35. İlk dokunuşta başlar (tarayıcı kuralı), sayfa gizlenince durur, görünür olunca devam eder, reklam sırasında susar. Açma/kapama anında.
- Her tuşa basışta `pop-1.mp3` (.5); karelerde 8 pop döngüsü; fare açılınca `ses-fare.mp3`.
- Duraklat kartı (aynı satır düzeni): `ik-oynat` Devam et. Kazandın kartında `ik-kupa`. Can bitti kartında `ik-reklam` + `ik-yeniden`.

## Reklam katmanı (`Ads`)
- `Ads.provider`: Android uygulamasında `AdMobProvider` (gerçek AdMob, bkz. "Android / AdMob"), tarayıcıda `SimAdProvider` (2 sn "Reklam" kartı + çubuk). Sözleşme: `showRewarded(cb, failCb)`, `showInterstitial(cb)`, `showBanner()`, `hideBanner()`, (AdMob'da) `ready()`.
- `Ads.rewarded(placement, onReward)`: yerler `can`, `ampul`, `buyutec`. Teklif tuşu ekrana gelince `rewardedOffered`, ödül verilince `rewardedWatched` artar. Reklam gelmezse "Reklam şu an yok" kartı.
- `Ads.interstitialAfterLevel(level, then)`: "Sonraki bölüm"e basınca. Öğreticide, `noAds` oyuncuda ve bölüm 4'ten önce yok. O bölümde can bittiyse sonraki 1 (iki kez bittiyse 2) geçiş reklamsız (`adCalm`). Son reklamdan beri en az 3 dk ve en az N bölüm: C 3, B 4, A 5. Sayaç `interstitialShown`.
- Profil (`profile`): D = `noAds`; 5 tekliften önce B; izleme oranı ≥%60 A, %20–60 B, <%20 C.
- A oyuncusu: bir yardım hakkı 0'a inince bir kez "reklam izle, haklar dolsun" kartı kendiliğinden açılır (`adProactiveDone`).

## Dosyalar
- `kare-N` / `pati-N`: pastel bölge kareleri, 9 renk (0 kırmızı, 1 sarı, 2 mavi, 3 mor, 4 pembe, 5 turkuaz, 6 turuncu, 7 yeşil, 8 kahve). `fare-cikis` / `fare-idle`: fare sprite şeritleri (12 kare, 170 ms).
- `ui-*`, `rakam-*`, `kalp-dolu` / `kalp-bos` (pastel): arayüz görselleri.
- `ik-*` yuvarlak pastel tuşlar: `ik-ampul` (ipucu), `ik-buyutec` (fare göster), `ik-reklam` (reklam izle), `ik-muzik(-kapali)`, `ik-ses(-kapali)`, `ik-titresim(-kapali)`, `ik-yeniden`, `ik-oynat`, `ik-kapat`, `ik-kupa`.
- Yardım tuşlarındaki sayı rozeti: 28×28 `ui-rozet` dairesi (sağ üst), içinde 18 px rakam; hak bitince 28×28 `ui-arti`.
- Henüz kullanılmayan (bölüm haritası / günlük hediye için): `ik-kilit`, `ik-tik`, `ik-hediye`.
- Sesler: `muzik.mp3` (arka plan döngüsü), `pop-1..8.mp3` (pati sesleri, sırayla döner), `ses-fare.mp3` (fare açılma).
- Tema: pastel (2026-11-18). Çerçeve: farenin halkası renginde açık lila-gri kenar, iç zemin (`.well`) farenin deliğinde arkasındaki açık tondan (~#3f3640) biraz aydınlık: yumuşak radyal #4a4152 (orta) → #3b3341 (kenar), üstte hafif iç gölge.


## Kazanma / kaybetme ekranı (2026-11-18)
- Kartın üstünde animasyonlu fare durur (ayakları kartın üst kenarına ~26u basar), arkasında yumuşak ışık halesi (radyal parıltı + `backdrop-filter: blur`, maskeli kenar, çerçeve yok). Boy 168u (`--celh`); kart `has-celeb` sınıfıyla o kadar aşağı iner, içerik 12u aşağıda başlar (puzzle'da alt boşluk da +8u). 360×740'ta en kalabalık kart (puzzle can bitti) dahil kaydırmasız sığar.
- Sprite'lar 6×2, 12 kare, döngü (`Celeb` nesnesi, her sayfada kendi kopyası; CSS background-position + setTimeout). `prefers-reduced-motion`: 0. kare sabit.
  - Kazanma (puzzle kazandın kartı + öğretici bitişi): 3 kutlamadan biri rastgele, art arda aynısı yok: `kutlama-alkis` (160×240, 140 ms, `ses-alkis.mp3`), `kutlama-duduk` (175×240, 140 ms, `ses-duduk.mp3`), `kutlama-trampet` (162×240, 170 ms, `ses-trampet.mp3`). Ses kart açılınca bir kez.
  - Kaybetme (can bitti): `uzgun-aglama` (191×240, 170 ms). `ses-aglama.mp3` bir kez, bitince `ses-kayip-loop.mp3` kart kapanana dek döner. "Reklam şu an yok"tan kart'a dönüşte ağlama sesi tekrar çalmaz, doğrudan döngü.
- Sesler Ses ayarına uyar. Ses / döngü çalarken müzik susar (`Music.duck`), kazanma sesi bitince ya da kart kapanınca geri gelir. Her `openOverlay` / `closeOverlay` ve her reklam başlangıcı (ödüllü + geçiş) `Celeb.stop()` çağırır: zamanlayıcılar ve sesler hemen durur. Sayfa gizlenince ses durur; kaybetme kartı hâlâ açıksa görününce döngü sürer.
- Önyükleme: oyun açıldıktan 1.2 sn sonra (`Celeb.preload()`). Dosyalar kökte.

## Android / AdMob (2026-11-18)
- Uygulama: Capacitor 8 + `@capacitor-community/admob` (^8.3.0), paket `com.air.popeyedoku` (2026-12-14, eskiden Mappy'nin `com.air.Mappyjump`'ı). Android derleme dosyaları: package.json, capacitor.config.json, .github/workflows/android-aab.yml, android-ayar/ayarla.py. AAB, `.github/aab-istek.txt` değişince Actions'ta üretilir.
- Simgeler (2026-12-14, "POPEYE DOKU" logolu): `assets/icon-only.png` + `icon.png` (1024, mavi zemin), uyarlanabilir simge `assets/icon-foreground.png` (logo güvenli alanda, %64) + `assets/icon-background.png`; Play simgesi `play-assets/icon-512x512.png` ve kökteki `icon.png`. Açılış ekranı `assets/splash*.png`.
- Mağaza metinleri ve Play Console formları: `PLAY-CONSOLE.md` (11 dil).
- ⚠ AdMob kimlikleri hâlâ MappyBlast'ınki: Popeye Doku için AdMob'da yeni uygulama + 3 reklam birimi açılıp `index.html` > `ADMOB_IDS` ve `android-ayar/ayarla.py` > `admob_app_id` değiştirilmeli.
- Kimlikler (gerçek): uygulama `ca-app-pub-7983529419004158~5565061172` · banner `ca-app-pub-7983529419004158/1882667153` · geçiş `ca-app-pub-7983529419004158/9017221021` · ödüllü `ca-app-pub-7983529419004158/1625816161` (sayfalarda `ADMOB_IDS`).
- Algılama: sayfanın `<head>`'indeki küçük betik `window.Capacitor.isNativePlatform()` doğruysa `<html class="native">` ekler; JS'te `IS_NATIVE`. Eklenti `window.Capacitor.Plugins.AdMob` (yoksa `Capacitor.registerPlugin('AdMob')`).
- `html.native`: tam ekran tuşu gizli (`#fs`), tıklama kodu tam ekran istemez; uygulama yerelde immersive. Benzetici gri şeritler gizli. Tarayıcıda her şey eskisi gibi (tam ekran tuşu + `SimAdProvider`).
- `makeAdMobProvider(cfg)` açılışta: önce `removeBanner()`, `initialize({})` → `requestConsentInfo()`; `status === 'REQUIRED'` ve `isConsentFormAvailable` ise `showConsentForm()` → 1 geçiş (`prepareInterstitial({adId})`) + 1 ödüllü (`prepareRewardVideoAd({adId})`) ön yükleme. Gösterildikten / kapandıktan / hata verdikten sonra yeniden yüklenir; yükleme hatasında 15 → 30 → 60 → 120 sn arayla yeniden dener.
- Ödüllü: `showRewardVideoAd()`. Ödül yalnızca `onRewardedVideoAdReward` olayı (ya da çözülen ödül) gelirse; `cb` reklam kapanınca (`onRewardedVideoAdDismissed`). Yüklü değilse, gösterilemezse ya da ödülsüz kapanırsa `failCb` → oyunun "Reklam şu an yok" kartı + yeniden yükleme.
- Geçiş: `showInterstitial()`; kapanınca (`interstitialAdDismissed`) ya da hata / `interstitialAdFailedToShow` olunca oyun devam eder (`cb`). Yüklü reklam yoksa (`provider.ready()` yanlış) hiç bekletmez ve sayaçlara (`adLastAt`, `interstitialShown`, `goSince` / `adLevelsSince`) dokunmaz.
- Yedek: kapanma olayı gelmezse sayfa yeniden görünür olunca 1.5 sn sonra oyun devam eder.
- Banner: `showBanner({adId, adSize:'ADAPTIVE_BANNER', position, margin:0})` ilk kez, sonra `hideBanner()` / `resumeBanner()`; yüklenemezse (`bannerAdFailedToLoad`) bir sonraki istekte ya da bekleme sonrası yeniden. `BOTTOM_CENTER` alt bant (`#adBand`, bölüm > 5). `bannerAdSizeChanged` yüksekliği (dp = CSS px) `--adh` olarak yazılır: bant = `--adh` (+ alt güvenli alan; `fitLayout` bu sabit px'i ölçekli bloktan ayrı hesaplar). Banner yokken bant 0.
- Müzik tam ekran reklam boyunca susar (`Music.hold`), sonra devam eder. Tüm çağrılar try/catch + `.catch`; reklam hatası oyunu bozmaz.
- Sıklık kuralları: geçiş kuralları, profil, ödüllü reklam (ampul 5e, büyüteç 3e dolar / can dolar).
- Ampul/büyüteç bitince: hak rozetinde + çıkar, dokununca reklam kartı; izleyince ampul 5'e, büyüteç 3'e dolar (HELP_START).
- Kaybedince tekrar oynama: 'Baştan başla' her seferinde geçiş reklamı gösterir (yüklüyse; reklamsız oyuncuya yok).
- Bölümü geç: büyütecin sağındaki yeşil ok (ik-oynat). Dokununca 'Reklam izle, geç' kartı; ödüllü reklam izlenince bölüm geçilir (yıldız/para yok), ZP 8 düşer (SKIP_ZP_DROP) → sonraki bölüm daha kolay. Sayaç: counters.levelsSkipped.
  Geç butonunun sağ üstünde, sayı rozetlerinin yerinde küçük reklam ikonu (ad-mark).
