# CHANGELOG
Biçim: Keep a Changelog. Her git etiketi bir bölüm; [Unreleased] altı bir sonraki etiketi bekler.

## [0.4.1] — 2026-12-20
### Değiştirildi
- `profiller/_KOORDINATOR.md` v1.0 → v1.1. Sebep (ölçüldü 20 Ara 2026, ilk gerçek koordinatörlü kurulum): bulut oturumu depoya erişemedi ("add_repo: no access") çünkü Claude GitHub App depoya açılmamıştı; iş yerel kolda yapıldı. İlk KUR kutusu artık adımı söyler (proje sahibi uygulamaya bu depoyu açar, bulut kolunun `CLAUDE.md`'yi okuduğu ölçülür) ve yalnız yerelde çalışacak proje için `ATLANDI` yolunu verir. Madde 3: en çok 3 **bulut** kolu, yerelde tek kol (yerel kollar aynı klasörü paylaşır). Madde 1: yerel kol o makinenin kişisel ayarlarını da yükler (ölçüldü: yerel kol kişisel talimatın oturum sağlığı satırını bastı).
- Çekirdek blok değişmedi (GENEL ESASLAR v2.3). Eki kurmuş proje yalnız ek metnini yeniler.

## [0.4.0] — 2026-12-20
GENEL ESASLAR v2.2 → v2.3. Bundan sonra iki numara birlikte yazılır: çekirdek bloğun sürümü (v2.x, yalnız blok metni değişince artar) ve deponun etiketi (v0.x.y).
### Eklendi
- `hafıza boyutu` kapısı (`araclar/bakim.py`, `kapilar.py` çağırır): `DURUM.md` ≤ 32.000 bayt · tek DEVİR bloğu ≤ 2.000 bayt · `DILIM.md` ≤ 8.000 bayt; eşikler `proje.toml [kapilar]`, yazılmazsa bu varsayılanlar; CRLF ve LF aynı ölçülür. Sebep (ölçüldü 19 Ara 2026, yedi şablonlu proje): DURUM.md 336 / 279 / 195 / 127 KB'a çıkmış, eski DEVİR blokları silinmeden birikmiş (46 / 21 / 17 blok), DILIM.md bir projede 55 KB. Kurallar yazılıydı (v2.2: "DEVİR yalnız sayaç, aşama, açılış cümlesi"; K6: "DILIM ≤ 1 sayfa") ama hiçbir kapı ölçmüyordu; dosya her oturum açılışında okunuyor.
- `araclar/bakim.py`: kuru koşu varsayılan; `--yaz` ile eski DEVİR bloklarını `belgeler/arsiv/DURUM-ARSIV.md`'ye, tavan aşılıyorsa en eski kararları `belgeler/arsiv/KARAR-<yıl>.md`'ye taşır (son 10 karar kalır, tavanın %80'ine iner); `--bolum "<önek>"` projeye özgü bölümleri de taşır; `blok <şablon CLAUDE.md>` çekirdek bloğu günceller. Hiçbir satır silinmez. Ölçüm: dört gerçek DURUM.md kopyasında eksik satır 0, ikinci koşu değişiklik yok.
- Altın küme 21 → 35 vaka (13 yeni `H` vakası + `beklemede_atlandi`). On iki mutant koşuldu: on biri öz-testi kırmızıya çevirdi, biri (bloksuz dosyayı reddetmeme) betiği çökertti (çıkış ≠ 0). İlk turda kör çıkan bir mutant (tavan altındaki dosyada da günlüğü kesme) için `arsiv_temiz_kalir` vakası sıkılaştırıldı, sonra kırmızı yaktı.
- `asama = "beklemede"`: nabız kapısı ATLANDI. Sebep (ölçüldü 19 Ara 2026): iki YAPIM projesinin son commit'i 50 günden eski; dondurulmuş proje her açılışta yanlış kırmızı yakıyordu.
- DÜZEN satırı (`CLAUDE.md` PROJE-ÖZEL) ve `profiller/_KOORDINATOR.md` düzen eki: Claude Projects'in koordinatörlü sürümünde açılan proje için sekiz madde + dört KUR kutusu. Klasik projede hiçbir şey değişmez.
- KURULUM.md: "DÜZEN: klasik mi, koordinatörlü mü" ve "Mevcut projeyi bu sürüme çek (dört adım)".
### Değiştirildi
- Çekirdek blok (8.477 → 8.497 bayt, tavan 8.500): §1'e "tek DEVİR (eskisi tutulmaz)" ve "taşanı `araclar/bakim.py` arşive indirir"; §3'e BEKLEMEDE.
- Yer açmak için çekirdekten ÇIKARILAN dört cümle (hepsi başka yerde yazılı): §1 "Komutlar `proje.toml`'da ve README'de aynıdır." (PROJE-ÖZEL KOMUTLAR başlığında ve `proje.toml` ilk satırında) · §3 "KUR listesi İŞLEYİŞ'te durur, doldukça kapanır." (KUR LİSTESİ başlığında) · §5 başındaki "Üreten ≠ denetleyen." (§7 D3'te) · §5 sonundaki "kopyala-yapıştır yok" (aynı cümlenin ilk yarısı söylüyor).
- KUR listesi: DÜZEN kutusu, `profiller/` klasörünün projeden silinmesi, `hafıza boyutu` PASS kutusu.
- `DURUM.md` ve `DILIM.md` iskeletlerine boyut kuralını söyleyen tek satırlık not; karar günlüğü ilk satırı etiketi ve blok sürümünü birlikte yazar.
- `kapilar.py` 399 satırda kaldı (tavan 400): üç yerde satır birleştirildi, davranış değişmedi.
### NE ÖLÇÜLEMEDİ
- Windows'ta `bakim.py --yaz` (CRLF'li gerçek dosya): yalnız birim vakası var (`temiz_crlf`); CI'ın `kapilar-windows` bacağı öz-testi koşar, gerçek dosya yazımını koşmaz.
- Koordinatörlü ek gerçek projede; hafiza-kur'lu projede arşivleme.

## [0.3.2] — 2026-11-01
### Düzeltildi
- `araclar/kapilar.py` belge/kod oranı: `CLAUDE.md`'de yalnız `# PROJE-ÖZEL` başlığından sonrası sayılır; ortak blok + profil şablon metnidir, projede değiştirilemez. Başlık yoksa dosyanın tamamı sayılır (eski projeler bozulmaz). Altın küme 18 → 21 vaka: şablon 200 + proje-özel 10 satır / kod 100 → PASS; proje-özel 200 / kod 100 → FAIL; başlıksız 200 / kod 100 → FAIL. Mutant (başlık kesmeyi kapat) `temiz_sablon_payi`'ni kırmızıya çevirdi.
- Sebep (ölçüldü 1 Kas 2026): Octoprobe dilim-1'de belge/kod 304/236 = 1,29 FAIL; şablon payı ~101 satır (KURULUM 37 + CLAUDE ortak blok 37 + profil 27).

## [0.3.1] — 2026-10-18
### Düzeltildi
- `.gitattributes` eklendi: hafiza-kur makine dosyaları (`.hafizarc`, `KONULAR.md`, `SAKLAMA_PLANI.md`, `arsiv/hafiza/**`) `-text`. Sebep (ölçüldü 18 Eki 2026, Windows 11, `core.autocrlf=true`): şablondan açılıp hafiza-kur kurulan proje ilk makinede YEŞİL, ama ikinci bir Windows klonunda satır sonu çevrimi mühürlü dosyaların SHA'sını değiştiriyor → `kapi` FAIL (10 H0: "CIPA BOZULDU", "defter MUHURSUZ degismis"). Aynı depo bu dört satırla klonlanınca `kapi` YEŞİL (iki klon aynı oturumda: dosyasız FAIL, dosyalı YEŞİL). hafiza-kur'u seçmeyen projede kuralların eşleştiği dosya yoktur, etkisizdir.
### Değiştirildi
- Karar tek ev (Onur kilidi 18 Eki 2026, şık a): her karar DURUM KARAR GÜNLÜĞÜ'ne tek satır; gerekçesi uzun olan ayrıca `hafiza.py karar` ile ADR olur, satır ADR yolunu taşır (KUR kutusu + günlük başlığı). Sebep: yeni bir claude.ai sohbeti hafiza-kur'lu şablon projesi için "Karar günlüğü bundan sonra elle yazılmaz. Kararlar hafiza.py karar ile" dedi — DURUM günlüğü ile `kararlar/` iki ev olacaktı.

## [0.3.0] — 2026-10-18
### Değiştirildi
- GENEL ESASLAR v2.1 → v2.2: `DURUM.md` DEVİR yalnız oturum sayacı, aşama/boş kutular ve açılış cümlesini taşır; son yapılan, yarım kalan, sıradaki iş, açık karar/bloker, araç eksiği, uyarı ve dosyalar DEVİR'in altındaki hâl bölümlerine (GUNCEL DURUM · SONRAKI ADIM · ACIK KARARLAR · SABIT CERCEVE · ARSIV DIZINI) yazılır — tek ev. Sebep (ölçüldü 18 Eki 2026): hafiza-kur'un `bolum-kur`u bu beş bölümü DEVİR'in ÜSTÜNE ekliyor, aynı bilgi DEVİR alanlarıyla iki evde yaşıyordu; bölümler şablonda hazır gelince `devral --esle canli=DURUM.md` `bolum-kur`suz kurulur, `not → derle` DEVİR'e ve karar günlüğüne dokunmaz. Çekirdek blok 8.371 → 8.476 bayt (tavan 8.500).
### Eklendi
- KUR listesine seçmeli hafiza-kur kutusu; seçilirse makine dosyaları (`.hafizarc`, `KONULAR.md`, `SAKLAMA_PLANI.md`, `arsiv/`, `gunluk/`, `kararlar/`) dört dosyaya sayılmaz.
### Düzeltildi
- README "NE TESLİM EDİLMEDİ"deki Windows bacağı maddesi bayattı: `kapilar-windows` ilk koşusu 29 Eyl 2026'da (PR #7) yeşil ölçülmüştü; PR #8 ve main koşumunda da yeşil (18 Eki 2026). Matris iş adının canlıda `kapilar` kaldığı da ölçüldü (check-run adı `kapilar`, PR #8 zorunlu kontrolü geçti). Madde düşürüldü; içindeki geçerli sınır (`[yigin] os` okunmuyor) ayrı madde olarak kaldı.

## [0.2.1] — 2026-09-29
### Eklendi
- CI'da Windows bacağı: `kapilar` işi matris oldu — `kapilar` (ubuntu-24.04; iş adı dal korumasındaki zorunlu kontrolle aynı bırakıldı, canlıda ÖLÇÜLMEDİ) + `kapilar-windows` (windows-latest; zorunlu listede değil, `fail-fast: false`, sürüm etiketine sabitlenmedi). Sebep: yerel-kodlama hata sınıfı UTF-8 yerelli Linux'ta görünmez (ölçüldü: eski kod Linux'ta varsayılan yerelde yeşil, `LC_ALL=C PYTHONUTF8=0` ile çöküyor); cp1252 ve cp1254 ikisi de `═`'in (E2 95 90) 0x90 baytını çözemez (Python 3.12.10'da ölçüldü), windows-latest'te de yakalanırdı (TAHMİN: runner cp1252). Bacağın GitHub'daki ilk koşusu bu satır yazılırken ÖLÇÜLMEDİ.
- Altın küme +4 vaka = 18. Davranış: `bozuk_cp1254_okuma` (düzeltme öncesi okuyucu, cp1254 taklidi altında kırılmalı) · `temiz_cp1254_okuma` (`kapi_komut`, UTF-8 `═` + cp1254 kodlu Türkçe + UTF-8 Türkçe basan alt süreci bozmadan okumalı); taklit, kodlama vermeyen metin-kipi `subprocess.run` çağrısına cp1254 enjekte eder, Linux'ta da ısırır. Statik: `bozuk_kodlamasiz` · `temiz_kodlamali` (metin-kipi `run`/`Popen`/`call`/`check_call`/`check_output` çağrısı işlev içinde `encoding='utf-8'` ve `errors`≠`'strict'` vermezse kırmızı; bozuk örnekler dize, temiz örnek + kapilar.py'nin kendi kaynağı; bilerek bozuk örnek `_eski_okuyucu`) — `dosyalar` ve `kapi_nabiz` çağrılarını da kapsar; modül düzeyi çağrıyı ve `from subprocess import run` takma adını görmez. Mutasyon ölçümü (26 Eyl 2026, elle üretilmiş 42 mutant — bağımsız denetçinin 32 mutantı uyarlanıp genişletildi, liste depoda yok; Windows cp1254 + WSL Ubuntu UTF-8 + WSL `LC_ALL=C PYTHONUTF8=0`, beklenenden sapma 0): kodlama/`errors`/değer çıkarımı, yeni kodlamasız `run`/`Popen`/`check_output` çağrısı, ölü taklit ve kör statik kural mutantları kırmızı yakar; BOM'lu kapilar.py çökmez. Isırılmayanlar: `(p.stdout or '')` koruması (savunma katmanı), modül düzeyi çağrı, `from subprocess import run` takması (Linux UTF-8'de), ölü taklit + Windows/ASCII yerel (tuzak zaten yerel).
### Değiştirildi
- CI ve release çalıştırıcısı `ubuntu-latest` → `ubuntu-24.04` sabitlendi. GitHub'ın koşum notu birebir: "The ubuntu-latest label will migrate to Ubuntu 26 beginning October 19, 2026" (actions/runner-images#14748). Şablonu klonlayan her projenin CI'ı aynı gün habersiz değişmesin diye; 26.04'e geçiş kararla, iki dosyada tek satır.
### Düzeltildi
- kapilar.py Türkçe Windows'ta (cp1254) alt süreç çıktısını yerel kodlamayla çözüyordu: UTF-8 basan alt süreç (`--pozitif-kontrol`, `═`) 0x90'da `UnicodeDecodeError` verip okuma parçacığını öldürüyor, `p.stdout` None kalıyor, `p.stdout + p.stderr` `TypeError` ile çöküyordu (26 Eyl 23:15 başka makinede ölçüldü; bu makinede yeniden üretildi, çıkış 1). Üç `subprocess.run` çağrısına (`git ls-files`, kapı komutu, `git log`) `encoding='utf-8', errors='replace'`; kapı komutunda `(p.stdout or '') + (p.stderr or '')`. Yan bulgu (ölçüldü): 12 Türkçe harften 10'u (ç ğ ı İ ö Ö ş ü Ü Ç) cp1254'te hatasız ama bozuk çözülüyor; bu harflerle adlanan dosyalar `dosyalar()`'tan SESSİZCE düşüyordu (2 dosya → `[]`, git varsayılan ayarında da) — gizli-anahtar ve kod sağlığı taraması bu dosyalara hiç bakmıyordu. Ğ ve Ş (bayt 0x9E) ile `═` içeren adlar `git ls-files` okumasını çökertiyordu (`NoneType`).
## [0.2.0] — 2026-09-26
### Eklendi
- KEŞİF / YAPIM aşaması (GENEL ESASLAR v2.1, §3): `proje.toml [proje] asama`; `kapilar.py` KEŞİF'te ürün nabzını ATLANDI verir ve geçersiz değeri kırmızı yakar (altın küme +3 vaka = 14); `DILIM.md` ESAS KARARI kutuları; DURUM/KURULUM notları. Fikir aşamasındaki proje 7 gün baskısı ve kırmızı nabız almaz; YAPIM'a geçiş insanın "başla" sözüyle.
- KUR ≤ 1 gün (bitmeyen kutu `ATLANDI: dilim 1'e`); MOD KRİTİK kapsamı: iki denetim turu yalnız TESLİM'de, KUR/altyapıda tek tur, D1 yeter; PROJE-ÖZEL iskeletine PROJE KURALLARI (≤5) bölümü; ARAÇ HARİTASI'na KEŞİF satırı. Dayanak: ilk gerçek kurulumda KUR kancasına iki tur + 26 mutant koşuldu (26 Eyl ölçümü).
### Değiştirildi
- Çekirdek blok tavanı 8.000 → 8.500 bayt (ölçülen 8.371; KEŞİF paragrafı için, net +375 bayt).
- README/KURULUM'daki `C:\dev` örneği → `<projeler-klasörü>` (şablon paylaşımlı, sabit sürücü yazmaz).
### Düzeltildi
- kapilar.py Windows konsolunda (cp1254) `UnicodeEncodeError` ile çöküyordu; stdout/stderr UTF-8'e ayarlanır (Quadrans KUR'unda ölçüldü, 26 Eyl).
- dependabot.yml yalnız github-actions ekosistemini açar; pip/pub/gradle satırları yorumda, KUR'da yığına göre açılır (manifesti olmayan ekosistemin Dependabot koşumu "failure" verdi — 26 Eyl ölçümü; "sessizce boş geçer" iddiası geri çekildi).

## [0.1.0] — 2026-09-26
### Eklendi
- İskelet dilimi: çekirdek genel esaslar (CLAUDE.md işaretli blok, 11 bölüm), dört dosya düzeni
  (CLAUDE.md · README.md · DURUM.md · DILIM.md), proje.toml, beş profil + profil şablonu,
  araclar/kapilar.py (altın küme öz-testli kapılar), tek iş akışı CI (kapilar + kor-kapi),
  PR şablonu, release.yml (etiket → Release, notlar CHANGELOG'dan), dependabot.yml, .gitignore, .env.example,
  KURULUM.md, dal koruması JSON'u.
### Teslim edilmedi (bkz. README)
- kur.py sihirbazı, windows çalıştırıcı, Flutter/Android adımlarının gerçek yığında ölçümü, gerekçe dosyası.
