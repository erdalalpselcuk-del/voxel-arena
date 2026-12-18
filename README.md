---
title: PIXELFRONT
emoji: 🎯
colorFrom: yellow
colorTo: blue
sdk: docker
app_port: 3000
pinned: false
---

# PIXELFRONT

Blok dünyasında çok oyunculu FPS (Three.js + Node.js WebSocket). Poxel.io'nun modlarından ve Half-Life'ın silah/sağlık/zırh düzeninden esinlenildi.

## Çalıştırma

```bash
npm install
npm start          # http://localhost:3000
```

Az oyuncu varsa sunucu botlarla doldurur: `MIN_PLAYERS=6 npm start` (0 yazarsan bot olmaz). Port için `PORT`, ilk mod için `MODE=kc|ffa|rocket|tdm|ctf|zom`.
Arkadaşların aynı ağda `http://<senin-IP'n>:3000` ile bağlanır. İnternete açmak için WebSocket destekleyen bir sunucu (VPS) gerekir.

## Modlar (her turda sırayla değişir)

- **Kill Confirmed**: öldürdüğünün künyesini topla, 15 künyeye ilk ulaşan kazanır. Kendi künyeni alırsan iptal edersin.
- **Herkes Tek**: 20 öldürmeye ilk ulaşan kazanır.
- **Roket Arenası**: herkesin elinde RPG var, 15 öldürme.
- **Takım Savaşı**: Mavi ve Kırmızı takım, dost ateşi yok, 30 takım öldürmesine ilk ulaşan kazanır.
- **Bayrak Kapmaca**: Her takımın üssünde bir bayrak var. Düşman bayrağını kapıp kendi bayrağın yerindeyken üssüne götür, 3 sayıya ilk ulaşan kazanır. Taşıyıcı ölünce bayrak düşer, 15 sn içinde kendi takımından biri dokunursa üsse döner. Botlar da oynar.
- **Zombi Dalgası** (işbirlikçi): Herkes insan takımında. 6 dalga boyunca zombi, koşucu ve dev zombilere karşı hayatta kal. Zombiler haritada yol bulur (akış alanı). Dalga sürerken ölen, sonraki dalgada canlanır; herkes ölürse zombiler kazanır. Oyuncu sayısı arttıkça zombi sayısı artar.

## Odalar ve eşleştirme (sunucu)

Her oda kendi oyununa sahiptir. Sunucular > Çevrimiçi sunucu ile bağlanınca:
- **HIZLI OYUN**: seçili moda uygun en dolu açık odaya girer, yoksa yeni oda açar (az oyuncu varsa botlarla dolar).
- **ODA KUR**: mod (ya da karışık), bot sayısı, özel/açık seç. Özel odaya 4 harfli kodla girilir.
- **Kodla katıl** ve **açık odalar listesi** (`/api/rooms`). Boş odalar kapanır.
Çevrimiçi oyunda menü oyunu durdurmaz; menü açıkken 6 sn kalkanın olur (20 sn bekleme).

## Silah güçlendirme

Cephanelik'te sahip olduğun her silahı PX ile 5 seviyeye kadar geliştir (nadirlik arttıkça pahalı). Seviye başına hasar +%6, şarjör +%8, doldurma süresi -%5, sapma -%6 (yakın dövüşte yalnızca hasar). Hasar sunucuda, diğerleri istemcide uygulanır.

## Haritalar

Yeşil Vadi (tepeler, ağaçlar, ortada harabe kule), Çatılar (basamaklı binalar, sokaklar), Labirent (dar koridorlar, ortada arena). Her tur yeni seed ile yeniden üretilir.

## Silahlar ve eşyalar

28 silah: levye, bıçak, balta, katana; Glock, Magnum, Desert Eagle, Lazer Tabanca; AK-47, M4A1, SCAR-H, Altın AK, Plazma Tüfeği, MP5, P90, Vektör, Thompson, pompalı, çift namlu, AA-12, AWP, Barrett, Dragunov, arbalet, yay, RPG, bomba atar, minigun. Her silahın çekme, şarjör değiştirme, ateş ve nişan (ADS) animasyonu var (`public/weapons.js`). Yerden sağlık, zırh (hasarın %60'ını emer), el bombası ve silah toplanır. RPG'yi ayağına ateşlersen roketle zıplarsın.

Kozmetikler: 18 karakter skini, 23 şapka, 14 sırt eşyası, 17 silah kaplaması, 12 renk. 19 eşya yalnızca sezon pasından kazanılır.

Nadirlik (Pixel Gun tarzı): Sıradan, Nadir (mavi şerit), Epik (mor şerit + parlayan uç), Efsanevi (altın şerit, parlayan uç, halo). Mağazada ve oyunda silah modelinde görünür.

## Ödüller, kasalar, sezon pası, eşleştirme

- Tur sonunda sonuç ekranı: katılım, galibiyet, sıra ve kafa vuruşu ödülleri (PX, elmas, XP), sezon pası XP'si ve kasa düşme şansı.
- Kasalar (Bronz/Gümüş/Altın): mağazada PX veya elmasla alınır, rulet animasyonuyla açılır. Aynı eşya çıkarsa PX/elmas geri verir.
- Sezon pası: 50 kademe, ücretsiz ve premium (100 elmas) hat, 45 günlük sezonlar, günlük/haftalık pas görevleri, elmasla kademe atlama. 10. kademeden itibaren paketler, 50. kademede 4 efsanevi ödül.
- OYNA'ya basınca eşleştirme: oyuncu bulma, rastgele harita/mod seçimi, takımlar ve geri sayım. Hepsi tarayıcı sürümünde simülasyondur.

## Çevrimiçi / localhost

Tarayıcı sürümünde Sunucular > Çevrimiçi sunucu: kendi bilgisayarında `npm start` çalıştır, adres `ws://localhost:3000`. Başkasının sunucusu için `ws://IP:3000`. Sayfa https ise internetteki sunucular `wss://` ister (localhost hariç).

## Ana menü

Ortada dönen karakterin, solda menü, sağda panel var: Mağaza (renk, karakter, şapka, sırt, silah kaplaması, silah, gizemli kasa), Dolap, Cephanelik (silah seçimi ve istatistik), Görevler ve günlük bonus, Sıralama, Kulüp, Sunucular, Sohbet, Ayarlar. PX ve elmas oyunda kazanılır. Sıralama, kulüp, sunucu listesi ve sohbet ÖRNEK veridir. Oyunda Esc: Devam Et, ayarlar, Ana Menüye Dön.

## Yapı

- `server.js`: HTTP + WebSocket, 16 oyuncuya kadar
- `public/game.js`: oyun mantığı (hasar, mermiler, patlama, botlar, tavuklar, eşyalar, turlar). Sunucu ve tarayıcıdaki yerel mod aynı dosyayı kullanır
- `public/map.js`: harita üretimi, silah tablosu
- `public/client.js` + `public/index.html`: istemci (çizim, HUD, ses)
- `public/weapons.js`: silah modelleri ve animasyonlar; `public/profile.js`: profil/mağaza verisi; `public/lobby.js`: ana menü arayüzü
- `public/localserver.js`: sunucusuz tek kişilik mod (`window.LOCAL_BUILD = true` ile)

## Bilinen sınırlar

Silah seviyeleri istemciden bildirilir (sunucu 0-5 aralığına kırpar, doğrulayamaz). Hareket istemcide hesaplanır, sunucu hız sınırı uygular ama duvar içinden geçmeyi denetlemez. Hesap ve parti sistemi yok; mağaza, kulüp ve sohbet örnek/yerel. PX ve seviye yalnızca tarayıcıda saklanır. Mobil dokunmatik kontroller yok.

## Menü kalkanı (çevrimiçi)
Çevrimiçi sunucuda oyun asla durmaz; Esc ile menüyü açınca diğer oyuncular oynamaya devam eder.
Menü açıkken 6 sn "menü kalkanı" korur (20 sn bekleme süresi), sonra hedef olabilirsin.
Yerel/bot modunda menü oyunu gerçekten duraklatır.

## Silah modelleri
Tüm silah modellerine otomatik "kaynak" geçişi uygulanır: havada kalan parçalar (ör. AK arpacığı) gövdeye bağlanır.

## Maç seçimi

Ana menüde alttaki MOD ve HARİTA kartlarına basınca CS tarzı "Maç Seç" ekranı açılır: solda mod kartları (simge, açıklama, etiketler), sağda gerçek harita üretiminden çizilen yukarıdan görünüm küçük resimleri. Çevrimiçi sunucuda harita sunucudan gelir, yalnızca mod seçilir.

## Koleksiyonlar (Valorant tarzı kaplamalar)
12 koleksiyon (`public/colls.js`): Neon Şafak, Orman Ruhu, Şeker Dükkanı, Kızıl Oni, Buz Kraliçesi, Lav Çekirdeği, Elektrik, Nöbetçi, Altın Çağ, Glitch, Galaktik, Ejder Dişi. Her koleksiyon **tüm silahlara uyumlu** çalışır: renk ve parlamanın yanında silahın kendi ölçülerine göre şekil de değiştirir (ray, boynuz, diken, kanat, kristal, halka, taç, parçalı bloklar). Mağaza > Koleksiyon'dan alınır, Dolap'tan takılır, kasalardan çıkar; Galaktik ve Ejder Dişi sezon pasından kazanılır. Yeni bıçaklar: Karambit, Kelebek Bıçağı, Pala, Plazma Kılıcı.

## Gerçek çevrimiçi altyapı (lobi sunucusu)
`/lobby` WebSocket'i (`lobby.js`, `store.js`) oyun odalarından ayrıdır. Gerçek sohbet (genel + kulüp), "Çevrimiçi" listesi, sıralama, kulüpler (kur/katıl/ayrıl/üyeler) ve bulut kayıt sağlar. Veriler `DATA_DIR/db.json` dosyasında kalıcıdır. Hesap, tarayıcıda üretilen gizli anahtarla tanınır (Ayarlar > Hesap; başka cihaza içe aktarılabilir). Bağlantı yoksa oyun yerel kayıtla çalışır ve bağlanınca eşitlenir. Üst çubuktaki etiket durumu gösterir.

**Sınır:** PX, XP ve istatistikler istemciden gelir, sunucu doğrulamaz (hile koruması yok).

Sürekli açık kalma için bkz. **DEPLOY.md** (Fly.io, VPS + systemd + Caddy, Render, Cloudflare Tunnel; Dockerfile ve `/healthz` dahil).

## Mobil, giriş ekranı ve yeni skin paketleri
- **Mobil**: dokunmatik cihazda otomatik açılır (`?touch=1` ile zorlanır). Sol yarı kayan joystick (tam çekince koşu), sağ yarı bakış, ATEŞ/ZIPLA/EĞİL/NİŞAN/ŞARJÖR/BOMBA/ATIL düğmeleri, tam ekran + yatay kilit. Dikeyde "telefonu yatay çevir" uyarısı.
- **Giriş (intro)**: taçlı logo, altın harflerle animasyonlu "Erdal Bakkal" yapımcı yazısı, ardından isim girişi. `?nointro` ile atlanır.
- **Yeni skinler**: Basket forması #9 "GENÇBAY" (3 renk), Yapımcı (altın taç), Alevli karakter; alevli/neon silah koleksiyonları (Cehennem Alevi, Mavi Alev, Ateş Topu, Kral, Smaç, Zehir, Okyanus, Hazine Avcısı, Neon Gökkuşağı). Sunucu skin indeksini sınırlar, herkes birbirinin skinini görür.
- **Gençbay #17 seti**: forma numarası 17 (Sarı/Lacivert/Kırmızı/Özel), Basket Bandı (şapka), Basket Topu (sırt). Oyuncu adı `gencbaayy` olan hesaba (2 kademe) toplam 10000 elmas, 125000 PX, 8 altın kasa, tüm set ve 5 Gençbay silah koleksiyonu verilir (`profile.js` → `VIP`).
- Oyuncu adı `Erdal` veya `Erdal Bakkal` olan hesaba aynı paket verilir.
- **Telefon dikey menü**: ikonlu sekmeler, tam genişlik OYNA, mod/harita satırı, Dolap/Mağazada karakter önizlemesi üstte.

## Hesap sistemi, dereceli maç, yeni modlar
- **Giriş**: Kullanıcı adı + parola (scrypt ile saklanır, deneme sınırı var). Oturum jetonu sunucuda üretilir; adı yazmak artık hiçbir ayrıcalık vermez. Misafir olarak da girilebilir (dereceli maç hariç).
- **Özel hesaplar (yapımcı paketi)**: Sunucuda `VIP_USERS` (varsayılan `erdal,gencbaayy`) adları ayrılmıştır. Bu adlarla kayıt için `VIP_CODE` ortam değişkeni gerekir; ayarlanmazsa bu adlar kaydedilemez. Paket sunucudan gelen onayla verilir.
- **Rekabetçi 5v5**: 10 kişilik takım maçı, yalnız giriş yapmış hesaplar, bot yok, MMR (Bronz/Gümüş/Altın/Platin/Elmas), benzer seviyedekilerle eşleşir. **Büyük Savaş**: 32 kişilik herkes-tek-modu.
- Yeni kostümler: Gölge Ninja, Astronot, Siber Punk, Samuray, Robot, Korsan Kaptan, Altın Şövalye; Gençbay tek forma (#17).
- **Podyum**: tur sonunda ilk 3 oyuncu animasyonlu podyumda (1. taçlı, konfeti). **Silah setleri 1-5**: Cephanelik'te set seç, seçtiğin silahlar aktif sete kaydolur. Kilitli silahlar (bıçak, karambit dahil) Cephanelik'ten doğrudan satın alınır. Ana ekran kartları: günlük bonus, sezon, rekabetçi, görevler.
- **Arkadaşlar ve parti**: hesaplı oyuncular kullanıcı adıyla arkadaş ekler (istek/kabul), çevrimiçi arkadaşı partiye (en çok 5) çağırır. Parti lideri modu seçip OYNA'ya basınca herkes aynı özel odaya girer. **Doğuş koruması**: 3.5 sn ölümsüzlük (HUD'da KORUMA çubuğu), doğuş noktası düşmanlardan en uzak 3 noktadan biri, aynı noktaya art arda doğulmaz. Mobil: titreşim, dokunmatik hassasiyet ayarı.
- **Gerçek hesap sistemi**: ilerleme, satın alımlar, sıralama, arkadaşlar, kulüp, sohbet ve dereceli maç hesaba bağlı (kullanıcı adı + parola, kısa kimlik `#ABC123`). Başka cihazda giriş yapınca hepsi gelir. Kayıtlı bir hesap adı oyunda kimse tarafından kullanılamaz (taklit eden "Misafir" adı alır). Kayıtsız oyuncular yalnızca yerelde oynar. Ayarlar'dan parola değişir (diğer oturumlar kapanır).
- **Mobil tarayıcı**: tam görünür alan (dvh, çentik güvenli alanı), kaydırma/yakınlaştırma/uzun basma engelleri, FPS'e göre otomatik çözünürlük (Ayarlar > Grafik), ses kilidi, ana ekrana eklenebilir (PWA: tam ekran + yatay). Silah çubuğundaki slotlara dokun; **BIÇAK** düğmesi (PC'de `V`) bıçağa geçer, tekrar basınca önceki silaha döner; `1` tuşu ya da 1. slot bıçakları döndürür.

## Ping/FPS, Hazırım, tam ekran
- Oyun içinde sağ üstte FPS + ping (Ayarlar → Ping/FPS göstergesi ile kapatılır).
- Dereceli ve özel/parti odalarında maç başlamadan 'HAZIRIM' ekranı: herkes hazır olunca ya da 90 sn sonra başlar.
- Tam ekran: Ayarlar ve duraklatma menüsünde buton; iPhone'da 'Ana Ekrana Ekle'.

## PIXELFRONT + hesap koruması
- Oyun adı PIXELFRONT (logo: public/logo.svg, ikonlar yenilendi).
- Kayıtta güçlü parola şartı (8+, harf+rakam, kolay parola yok), kurtarma kodu (XXXX-XXXX-XXXX, bir kez gösterilir), 'Parolamı unuttum' ile sıfırlama.
- Ayarlar → Güvenlik: oturum listesi (cihaz at), tüm cihazlardan çıkış, kurtarma kodu üretme (eski hesaplar için).
- iPhone: tarayıcıda tam ekran yok; giriş ekranında 'Ana Ekrana Ekle' ipucu.

## Denge + yeni skinler
- Roket/bomba atar hasarı düşürüldü (iki isabet), botlar ağır silahlarda daha yavaş ve yanlış nişan alır; mermi/roket çizimi akıcı (tahmin + gerçek süre adımı).
- 9 yeni skin (alevli/buzlu/plazma efektli): Cehennem Lordu, Anka Kuşu, Buz Kralı, Plazma Savaşçı, Ejderha Efendisi, Alev Samuray, Elmas Kral (mağaza), Karanlık Şövalye, İnferno Ninja (ücretsiz kademe 20). Pasta Karambit (ücretsiz kademe 30) + Cehennem Alevi koleksiyonu (premium 32).
- Mağazada eşyalar nadirliğe göre gruplu. Pass ekranı çakışan CSS düzeltildi.

## Battle Royale + Çöl Kasabası
- Yeni mod Battle Royale (32 kişi): silahsız başlarsın (bıçak+tabanca), yerdeki 44 silahı topla, küçülen fırtına alanında kal. Canlanma yok, son hayatta kalan kazanır; yerleşim sırası gösterilir. Fırtına 5 evrede daralır, dışarıdaki can kaybeder (2→16 can/sn). Botlar alana girer ve silah toplar.
- Yeni harita: Çöl Kasabası (kum tepeleri, kerpiç evler, minareler, palmiyeler). Tüm modlarda döner.
- İstemci: HAYATTA sayacı, fırtına duvarı + sonraki alan halkası, minimap çemberi, fırtına uyarısı.

## Battle Royale 2.0
- Modlar: Solo, **BR Duo** (2 kişilik takım), **BR Squad** (4 kişilik takım). Takım arkadaşları yeşil isim/radar noktasıdır.
- **Paraşüt**: maç havadan başlar, WASD ile yönlen, yere inince savaş.
- **Eşyalar**: Bandaj +25, Medkit +75, Yelek +40, Ağır Zırh +100 (yerde nadirliğe göre renkli). Silahlar nadirlik ağırlıklı dağılır (güçlü silah az çıkar).
- **Hava desteği**: periyodik altın ışıklı sandık düşer, içinde nadir silah/zırh.
- **Yere düşme + kaldırma**: takımlı modda ölünce önce yere düşersin (40 sn); takım arkadaşı **F** (mobilde KALDIR) basılı tutarak kaldırır.
- **İşaret (ping)**: **Z** (mobilde İŞARET) baktığın noktayı takıma gösterir.
- **İzleme**: elendikten sonra takım arkadaşını (yoksa herhangi birini) üçüncü şahıs izlersin; tık/Tab/dokun ile sonraki.

## Düzeltme + yeni mağaza ürünleri
- Mod seçici ekranı çöküyordu (Rekabetçi/Büyük/BR modlarının açıklaması eksikti) → düzeltildi; Duo/Squad seçilebilir.
- 5 yeni karakter skini (Gece Avcısı, Lav Golemi, Kraliyet Muhafızı, Siber Korsan, Ejder Şövalyesi) ve 5 yeni silah boyası (Sakura, Radyoaktif, Gece Yarısı, Bakır, Prizma).

## Battle Royale 3.0: sandıklar, arabalar, yeni haritalar
- **Sandıklar**: haritada 16 sandık; yanında **F** (mobilde AÇ/KALDIR) basılı tut → kapak açılır, 3 eşya (silah + 2 iyileşme/zırh) fırlar.
- **Arabalar**: her BR maçında 5 araba. **E** (mobilde BİN/İN) ile bin/in; W/S gaz-fren, A/D direksiyon, Boşluk el freni. Çarpınca hasar verir (takım arkadaşına vermez), sürücü ateş edemez; radar'da mavi nokta.
- **Haritalar**: Kar Köyü (çam ormanı, karlı köy) ve Gece Şehri (karanlık çatılar).
- **Eşyalar**: şapkalar Viking, Tavşan Kulakları, Parti Şapkası, Uzay Kaskı; sırt: Paraşüt Paketi, Buz Kanatları, Tilki Kuyruğu.

## Animasyonlar
- **Eğilme**: karakter öne eğilir, dizler bükülür; kamera yumuşakça alçalır.
- **Zıplama/iniş**: havada bacaklar/kollar pozu, yere inince çömelme (squash); kendi kameranda zıplama tekmesi ve iniş çökmesi (yüksekten düşünce daha güçlü).
- **Hasar yeme**: vurulan karakter geri savrulur + kan parçacığı; kendi ekranında kamera sarsılır/yana yatar (kırmızı kenar + yön göstergesi zaten vardı).
- **Paraşüt**: BR'de herkes turuncu-beyaz paraşütle iner, açılış animasyonu, salınım; kendi kameranda da paraşüt üstte görünür.
- **Yere düşme (downed)**: karakter yatar.
- Yatay koşuda hafif yana yatma (strafe roll).

## Yeni maç seçici (Fortnite / CoD tarzı)
- Üstte büyük **BATTLE ROYALE** afişi + SOLO / DUO / SQUAD seçimi, altında diğer modlar kart ızgarasında, en altta yatay kaydırmalı harita şeridi.
- Ana ekranda altın renkli eğik **OYNA** butonu; BR seçiliyken yanında hızlı SOLO/DUO/SQUAD seçici. Ana ekranda mor "ÖNE ÇIKAN · BATTLE ROYALE" kartı.
- Mobil (dikey/yatay) için ayrı yerleşim; küçük ekranlarda menü taşması düzeltildi.

## Test odası (host)
Sunucular → **TEST ODASI AÇ** (veya maç seçicide "TEST ODASI" butonu): seçili modda özel oda, hazırım beklemeden başlar; bot sayısı 0–24, istersen **ölümsüz**. BR'de 0 botla tek başına tüm sistemleri (sandık, araba, fırtına) deneyebilirsin.

Not: Test odası artık yerel (çevrimdışı/tarayıcı içi) sürümde de çalışır; sunucu gerekmez.

## Büyük BR haritası
Battle Royale artık 96×96 (4 bölgenin birleşimi): 64 sandık, 16 araba, ~384 loot, 20 bot, büyütülmüş fırtına (yarıçaplar ×2, küçülme 1.5× yavaş). Diğer modlar 48×48 kalır. `VM.generate(seed, theme, 2)`.

BR artık 41 oyuncu (sen + 40 bot), en fazla 60.

Serbest düşüş (paraşütsüz hızlı iniş) pozu: yüzüstü, bacaklar titrer.

## Dev BR haritası
BR artık 192x192 (4x4 bölge, 128 sandık, 36 araba, ~770 loot). Fırtına süreleri/yarıçapları ölçeklenir.

## Uçaktan atlama
BR başında herkes uçakta (harita üstünden geçer, ~40 sn). SPACE/F ile atla → serbest düşüş (yüzüstü) → 24 m altında paraşüt otomatik açılır (SPACE ile erken açılır). Uçak sonuna gelince otomatik atlanır; botlar rastgele yerde atlar. Uçakta ateş/hasar yok.

## BR dengesi
- BR haritası: açık arazi + 5 köy/kasaba bölgesi (loot/sandık %80-88 köylerde), sadece Yeşil Vadi/Çöl/Kar temaları.
- Loot azaltıldı (150 silah, 90 eşya, 44 sandık, 18 araba).
- Uçak yeniden tasarlandı; uçak/serbest düşüş/paraşüt sırasında 3. şahıs kamera, atlayış ileri ivmesi.
- Silah modeli %32 küçüldü; sandık açma: sarsıntı, kıvılcım, ışık hüzmesi, yaylanan kapak.

BR arazisi sadeleştirildi: düz/yumuşak zemin, çok az ağaç ve kaya.

## Ada haritası (Fortnite tarzı)
BR haritası artık ada: etrafı okyanus (boğulma hasarı), ortada göl (Ayna Gölü), kasabaları bağlayan yollar, adlı bölgeler (Terk Edilmiş Köy, Liman Mahallesi...) ve girince/uçaktan geçerken bölge adı yazısı.

## Dev ada (288x288, 100 kişi)
BR haritası artık tek parça, yumuşak dalgalı 288x288 ada; 8-12 kasaba, göl, yollar. 100 oyuncuya kadar (sen + 99 bot); büyük odalarda ağ trafiği için uzaktaki oyuncular sade formatta gönderilir, harita parçalara bölünüp yalnızca yakın kısım çizilir.

BR adasında 3 göl (Ayna Gölü, Sakin Göl, Yeşil Göl).
