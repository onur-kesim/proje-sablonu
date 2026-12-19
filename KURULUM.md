# KURULUM — yeni proje tek satır, takım arkadaşı beş adım, mevcut proje dört adım

## Yeni proje aç (şablondan)
PowerShell / bash aynı:
```
cd <projeler-klasörü>; gh api user --jq .login; gh repo create <hesap>/<proje> --template onur-kesim/proje-sablonu --private --clone
```
`login` beklediğin hesap değilse önce `gh auth switch`. Kişisel veri taşıyacak projede `--private` yerine uzak depo hiç açılmaz: klasörü kopyala, `git init`, yedek `git bundle` (G2).

Sonra KUR listesi (`CLAUDE.md` → İŞLEYİŞ) sırayla kapanır:
1. `proje.toml`: yığın, komutlar (README'deki komutla aynı), ürün deseni, profil.
2. Profil: `profiller/<ad>.md` içeriği `CLAUDE.md`'de `<!-- PROFİL: ... -->` satırının altına kopyalanır; sonra `profiller/` klasörü projeden silinir (kaynağı şablondadır).
3. `CLAUDE.md` proje-özel bölümleri: NE, AŞAMA (proje.toml `asama` ile aynı), DÜZEN, MOD, KOMUTLAR, ORTAM MAYINLARI, İŞLEYİŞ (hesap, sayaç), ARAÇ HARİTASI (keşif).
4. `README.md`: NE TESLİM EDİLMEDİ ilk başlık; RAKİP/ÖNCÜL; kurulum komutu.
5. İlk push → CI yeşil mi bak. KUR ≤ 1 gün. Sonra AŞAMA: KEŞİF ise `DILIM.md` ESAS KARARI kutuları (süre yok); YAPIM ise ilk dilim: yürüyen iskelet, ≤7 gün (K1). KEŞİF'ten YAPIM'a geçiş insanın "başla" sözüyle.

## DÜZEN: klasik mi, koordinatörlü mü
- **KLASİK (varsayılan):** klasör Claude Desktop'ta Projeye bağlıdır; Cowork planlar ve denetler, Code yazar. Yerel araç (emülatör, cihaz, yerel klasör), kişisel veri ya da tarayıcıyla yürüyen iş varsa düzen budur.
- **KOORDİNATÖRLÜ:** Claude Projects'in paralel kollu sürümü; kollar bulutta, GitHub deposunda çalışır. Yalnız şu dördü birden doğruysa: uzak depo var · iş bulutta yapılabiliyor · kişisel veri yok · proje sahibi kolların kendi dalına push etmesine "evet" dedi. KUR'da `profiller/_KOORDINATOR.md` profilin altına kopyalanır ve ekin dört kutusu kapanır.
- Klasik projeyi sonradan koordinatörlüye çevirmek: önce açık dilim kapanır; eki şablondan al, kutuları kapat, karar günlüğüne tarihli satır yaz. Geri dönüş: eki sil, satır yaz. Depo iki düzende de aynıdır.

## Mevcut projeyi bu sürüme çek (dört adım; hiçbir satır silinmez)
1. İki aracı kopyala (ikisi birlikte; `kapilar.py` `bakim.py`'yi içe aktarır):
```
cd <projeler-klasörü>\<proje>; Copy-Item <şablon-klasörü>\araclar\kapilar.py, <şablon-klasörü>\araclar\bakim.py .\araclar\ -Force
```
2. Çekirdek bloğu güncelle (önce kuru koşu, sonra `--yaz`; `# PROJE-ÖZEL` ve profil yerinde kalır):
```
cd <projeler-klasörü>\<proje>; python -B araclar/bakim.py blok <şablon-klasörü>\CLAUDE.md
```
3. Hafıza dosyalarını ölç ve arşivle (önce kuru koşu, sonra `--yaz`):
```
cd <projeler-klasörü>\<proje>; python -B araclar/bakim.py
```
Eski DEVİR blokları `belgeler/arsiv/DURUM-ARSIV.md`'ye, en eski kararlar `belgeler/arsiv/KARAR-<yıl>.md`'ye iner; son 10 karar yerinde kalır. Projeye özgü büyük bölümler için: `python -B araclar/bakim.py --bolum "<başlık öneki>"`.
4. Araç açık DEVİR'i ve bölüm gövdesini kesmez. `KALAN` listesinde kalanı elle kısalt: DEVİR'de yalnız sayaç · aşama · açılış cümlesi kalır, gerisi GUNCEL DURUM'a taşınır. Sonra `python -B araclar/kapilar.py` → `hafıza boyutu` PASS, tek commit.

İsteğe bağlı: `proje.toml [kapilar]`'a `durum_bayt_tavan`, `devir_bayt_tavan`, `dilim_bayt_tavan` yaz (yazılmazsa 32000 / 2000 / 8000 geçerlidir). Dondurulan proje: `asama = "beklemede"` + karar günlüğüne tarihli satır.

## Dal koruması (bir kez, depo sahibi — main: PR + CI zorunlu, force-push kapalı)
```
cd <projeler-klasörü>/<proje>; gh api --method PUT repos/<hesap>/<proje>/branches/main/protection --input araclar/dal-korumasi.json
```
Not: GitHub Free planında dal koruması yalnız **public** depolarda zorlanır; private depoda komut hata verirse kural yazılı kalır, PR yolu yine zorunludur (Cowork DENETİM raporu PR'da).

## Takım arkadaşı — beş adım
1. Depoya collaborator olur.
2. Klonlar.
3. Claude Desktop'ta klasörü Projeye bağlar (Cowork).
4. Code sekmesinde açar — `CLAUDE.md` (çekirdek + profil + proje-özel) kendiliğinden yüklenir.
5. Kendi kişisel talimatı varsa `~/.claude/CLAUDE.md`'ye koyar; kişisel katman herkesin kendi, proje katmanı ortak.

## Kapıları yerelde koş
```
cd <projeler-klasörü>/<proje>; python -B araclar/kapilar.py
```
Önce altın küme öz-testi koşar; geçmezse ölçüm reddedilir (kör kapı). `--pozitif-kontrol` yalnız öz-test.

## Oturum akışı (özet — ayrıntı CLAUDE.md §5)
Açılış: `CLAUDE.md` → `DURUM.md` (DEVİR) → `DILIM.md` (boş kutular). Kapanış: "devir" → yeni DEVİR eskisinin YERİNE yazılır (`DURUM.md`), sohbete üç satır + açılış cümlesi (`<proje> · O<n> · başla`).
