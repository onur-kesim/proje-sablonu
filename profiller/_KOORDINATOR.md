<!-- DÜZEN EKİ: koordinatorlu v1.0 — profil DEĞİLDİR. Yalnız Claude Projects'in koordinatörlü (paralel kollu) sürümünde açılan projede, KUR'da profilin altına kopyalanır. Yalnız daraltır, ≤2.500 bayt. Dayanak: code.claude.com/docs/en/claude-projects (okundu 19 Ara 2026; beta, davranış değişebilir). -->
# DÜZEN EKİ — KOORDİNATÖRLÜ PROJE
1. **Kurallar depodadır.** Bulut kolu kişisel talimatı (`~/.claude/CLAUDE.md`), `.claude/settings.json` kanca ve izinlerini, `.mcp.json`'u yüklemez; depodaki `CLAUDE.md`'yi yükler. Kol açılışta `DURUM.md` ve `DILIM.md`'yi okur.
2. **Hafızanın tek evi depodur.** Platformun proje hafızasına durum ve karar yazılmaz; orada tek işaret durur: "durum ve kararlar depodaki DURUM.md'de, kurallar CLAUDE.md'de".
3. **Kol ≠ dilim.** Açık dilim yine birdir (K3); kollar o dilimin parçalarıdır, aynı anda en çok 3 kol. Kol `DURUM.md` ve `DILIM.md`'ye dokunmaz (paralel dallarda çakışır), raporunu PR açıklamasına yazar. İki dosyayı, kollar birleştikten sonra açılan tek belge kolu günceller.
4. **DEVİR.** Oturum sayacı ve açılış cümlesi işlemez; DEVİR satırı `K<n> · <tarih> · belge kolu` olur, `n` her TESLİM'de artar.
5. **Denetim ayrı koldadır** (D3): salt-okunur; üretim kolunun gerekçesini değil, dalı ve kabulü okur.
6. **Dal ve push.** Kol kendi dalına commit'ler ve o dala push eder (bulut ortamı yeniden kurulursa commit'siz iş kaybolur). `main`'e yalnız PR; birleştirme, etiket, force-push ve dal silme insanındır.
7. **Yerel gerektiren iş** (emülatör, cihaz, yerel klasör, VPN) bulut kolunda denenmez; yerel kolda ya da klasik oturumda yapılır. Yerel kol platform hafızasını yüklemez, dosyaları okur.
8. **Kullanım.** PR'ı izleyen kol iş bitince izlemeyi bırakır (boştaki kol CI ya da yorumla uyanıp kullanım harcar).
## KUR EKLERİ
- [ ] GitHub deposu projeye eklendi (kol `CLAUDE.md`'yi oradan yükler)
- [ ] platform hafızasına madde 2'deki işaret yazıldı
- [ ] proje talimatına tek satır: "Her kol önce depodaki CLAUDE.md, DURUM.md ve DILIM.md'yi okur; kurallar oradadır"
- [ ] kolların kendi dalına push etmesine proje sahibi "evet" dedi (tarihiyle karar günlüğüne)
