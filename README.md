# proje-sablonu — her tür proje için standart: çekirdek + profil, kör kapılı CI

> Yeni projede bu README projenin kendisi için yeniden yazılır; **başlık düzeni kalır**: önce NE TESLİM EDİLMEDİ, sonra RAKİP/ÖNCÜL, kurulum tek komut, BİTTİ LİSTESİ.

## NE TESLİM EDİLMEDİ (bu sürümde HAYIR ya da sonraki dilim)
- `kur.py` sihirbazı — profil seçimi, hesap ölçümü, dal korumasını otomatik açma: **sonraki dilim**; bugün KURULUM.md'deki elle adımlar.
- Alt süreç kodlamasının davranış vakası yalnız `kapi_komut` yolunda (26 Eyl 2026 çöküşü). `dosyalar` (`git ls-files`) ve `kapi_nabiz` (`git log`) çağrılarını altın küme yalnız STATİK tarar: metin-kipi `run`/`Popen`/`call`/`check_call`/`check_output` çağrısı `encoding='utf-8'` ve `errors`≠`'strict'` vermeli. Statik kural modül düzeyi çağrıları ve `from subprocess import run` takma adlarını görmez; ASCII dışı dosya adıyla davranış vakası yok, elle ölçüldü (Türkçe harflerin 12'sinden 10'u cp1254'te hatasız ama bozuk çözülüp `dosyalar()`'tan sessizce düşüyordu; Ğ ve Ş çöküyordu).
- `[yigin] os` alanını iş akışı okumuyor: matris her projede iki sistemi de (ubuntu-24.04 + windows-latest) koşar.
- Flutter ve Android kurulum adımları CI'da var ama gerçek bir mobil projede **ölçülmedi** (ÖLÇÜLEMEDİ).
- Kod sağlığı karmaşıklık ölçümü yalnız Python için; diğer dillerde dosya uzunluğu ölçülür, karmaşıklık ÖLÇÜLEMEDİ yazılır.
- Ürün nabzı skill'inin `[urun] desen` okuması: skill'e taşınmadı; `kapilar.py` nabzı kendisi hesaplar.
- Genel esasların gerekçe dosyası (hangi kural hangi ölçümden doğdu): şablonda değil, sahibinin arşivinde.
- KEŞİF aşamasının otomatik kapısı yok: ESAS KARARI kutuları elle kapanır; `kapilar.py` yalnız `asama` değerini doğrular ve nabzı atlar.
- `bakim.py` açık DEVİR bloğunu ve bölüm gövdelerini KISALTMAZ: yalnız eski DEVİR bloklarını, adı verilen bölümleri ve en eski kararları arşive taşır; kalan fazlalık elle indirilir (KURULUM.md, dördüncü adım).
- Koordinatörlü düzen eki (`profiller/_KOORDINATOR.md`) Anthropic'in belgesinden yazıldı (okundu 19 Ara 2026, beta); ilk gerçek kurulum 20 Ara 2026'da yerel kolla yapıldı (ek oturdu, CI yeşil); **bulut kolunun** depoyu ve `CLAUDE.md`'yi okuduğu henüz ölçülmedi (ÖLÇÜLEMEDİ). Kolların depodaki `CLAUDE.md`'yi yüklediği belgede yazıyor; kişisel ayarlardaki talimatın kollara gidip gitmediği ÖLÇÜLEMEDİ.
- hafiza-kur kurulu projede `bakim.py` arşivlemesi **ölçülmedi**; o projede önce hafiza-kur'un kendi arşiv yolu denenir.
- Dal koruması GitHub Free planında private depolarda zorlanmaz: PR + CI kuralı orada yazılı kuraldır, kilit değildir (public depoda kilittir).

## RAKİP / ÖNCÜL
GitHub'ın kendi şablon depoları, `cookiecutter`, `copier` ve çeşitli "Claude Code starter" depoları proje iskeleti verir. Buradaki katkı iskelet değil, **işleyiş**: her tür projeye (yazılım, araştırma, koçluk, iş, tasarım) aynı dört dosya ve aşama-kapı düzeni; kapıların kendini kanıtlaması (altın küme); teslim tanımının "dışarı çıktı" şartı; yapay zekâ asistanıyla iş bölümü (Code üretir, Cowork denetler). Yalnız iskelet istiyorsan `cookiecutter` daha zengindir.

## KURULUM VE ÇALIŞTIRMA (tek komut — CI'daki komutla aynı)
```
cd <projeler-klasörü>; gh repo create <hesap>/<proje> --template onur-kesim/proje-sablonu --private --clone
cd <projeler-klasörü>/<proje>; python -B araclar/kapilar.py
```
Ayrıntı ve mevcut projeyi bu sürüme çekme: `KURULUM.md`. İşleyişin tamamı: `CLAUDE.md` (çekirdek blok, 11 bölüm).

## BİTTİ LİSTESİ (ölçülmüş, teslim edilmiş)
- Dört dosya düzeni: `CLAUDE.md` (çekirdek + profil + proje-özel) · `README.md` · `DURUM.md` · `DILIM.md`.
- `DURUM.md` hâl bölümleri (v2.2): DEVİR yalnız sayaç + aşama + açılış cümlesi; durum, sıradaki iş, açık karar tek evde (GUNCEL DURUM · SONRAKI ADIM · ACIK KARARLAR · SABIT CERCEVE · ARSIV DIZINI). hafiza-kur (seçmeli, KUR kutusu) bu düzene `devral --esle canli=DURUM.md` ile `bolum-kur`suz oturur; şablondan açılan taze projede `devral → not → derle → kapi` YEŞİL, şablonun kapıları 7 PASS / 0 FAIL (18 Eki 2026, hafiza.py 6EA0A2ED, bulut Linux; Windows ÖLÇÜLMEDİ).
- Hafıza boyutu kapısı (v0.4.0): `kapilar.py` → `hafıza boyutu`: `DURUM.md` ≤ 32.000 bayt, tek DEVİR bloğu ≤ 2.000 bayt, `DILIM.md` ≤ 8.000 bayt (eşikler `proje.toml [kapilar]`; satır sonu LF'e indirilip ölçülür). Taşanı `araclar/bakim.py` arşive indirir, satır silmez. Dayanak (ölçüldü 19 Ara 2026, yedi proje): DURUM.md 336 / 279 / 195 / 127 KB, DILIM.md 55 KB; yedi projenin altısında açık DEVİR 3–10 KB. Gerçek dört DURUM.md kopyasında `--yaz`: 336 → 25 KB, 195 → 39 KB, 126 → 26 KB, 279 → 24 KB (sonuncusu `--bolum` ile); dördünde de eksik satır 0, ikinci koşu "taşınacak bir şey yok".
- `araclar/bakim.py blok <şablon CLAUDE.md>`: projedeki GENEL ESASLAR bloğunu şablondakiyle değiştirir, blok dışına dokunmaz; blok tam bir kez bulunmazsa yazmayı reddeder.
- BEKLEMEDE aşaması (v0.4.0): `asama = "beklemede"` → nabız kapısı ATLANDI; dondurulmuş proje yanlış kırmızı yakmaz. Giriş ve dönüş insanın sözüyle, tarihiyle karar günlüğüne.
- DÜZEN satırı (v0.4.0): KLASİK (varsayılan) ya da KOORDİNATÖRLÜ; ikincisinde `profiller/_KOORDINATOR.md` eki (sekiz madde + dört KUR kutusu, ≤2.500 bayt).
- KEŞİF / YAPIM aşaması (v2.1): `proje.toml [proje] asama`. KEŞİF'te (fikir, araştırma, danışma, tasarım) süre tavanı yok, K1-K2-K8 işlemez, ürün nabzı kapısı ATLANDI (PASS değil); çıkışı `DILIM.md` ESAS KARARI kutuları + insanın "başla" sözü. Altın kümede 3 vaka: YAPIM 30 gün FAIL, KEŞİF 30 gün yakmaz, KEŞİF ATLANDI.
- KUR ≤ 1 gün; MOD KRİTİK'in iki denetim turu yalnız TESLİM'de (KUR/altyapıda tek tur, D1 yeter); PROJE-ÖZEL iskeletinde PROJE KURALLARI (≤5). Dayanak: ilk gerçek kurulumda KUR kancasına iki tur + 26 mutant koşuldu (26 Eyl ölçümü).
- `proje.toml`: yığın, komutlar, ürün deseni, profil, kapı eşikleri — CI ve araç tek kaynaktan okur.
- `araclar/kapilar.py` + `araclar/bakim.py`: 35 vakalık altın küme öz-testi (Türkçe Windows cp1254 alt süreç okuması ve kodlamasız `subprocess.run` taraması dahil; geçmezse ölçüm reddedilir) → kur/test/lint/build → kod sağlığı (400 satır, karmaşıklık 15, dondurulmuş taban) → gizli anahtar taraması → belge/kod oranı (`CLAUDE.md`'de yalnız `# PROJE-ÖZEL` sonrası sayılır; başlık yoksa tamamı) → ürün nabzı (git log) → kanıt < ürün → hafıza boyutu. Yalnız standart kütüphane, Python ≥ 3.11.
- `.github/workflows/ci.yml`: tek iş akışı, yığına göre koşullu kurulum; `kapilar` (matris: `kapilar` ubuntu-24.04 + `kapilar-windows` windows-latest) + `kor-kapi` işleri; Linux çalıştırıcısı `ubuntu-24.04` sabit (`ubuntu-latest` 19 Ekim 2026'da Ubuntu 26'ya taşınıyor — GitHub koşum notu; 26.04'e geçiş kararla).
- Beş profil + profil şablonu (`profiller/`): yazılım · araştırma · eğitim-koçluk · iş-strateji · tasarım; sekiz başlık, ≤2.000 bayt.
- PR şablonu: DOĞRULA + TESLİM kutuları, DENETİM raporu, NE ÖLÇÜLEMEDİ.
- `.github/workflows/release.yml`: `v*` etiketi → GitHub Release, notlar CHANGELOG'un aynı sürüm bölümünden (üçüncü taraf action yok).
- `.github/dependabot.yml`: GitHub Actions güncelleyici açık; npm/pip/pub/gradle satırları yorumda, KUR'da yığına göre açılır (manifesti olmayan ekosistem koşumu kırmızı yapıyor — 26 Eyl ölçümü).
- `.gitignore`, `.env.example`, `LICENSE` (MIT), `CHANGELOG.md`, `KURULUM.md`, `araclar/dal-korumasi.json`.
