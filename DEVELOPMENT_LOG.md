## 2026-12-05 13:02 — İlk Proje Onboarding ve Discovery Protokolü

- **Type:** `Onboarding`
- **Status:** `Completed`
- **Branch:** `main`
- **Commit:** `pending`
- **Developer:** `AI Agent`
- **Scope:** `PROJECT_RULES.md, DEVELOPMENT_LOG.md (repository discovery)`

### Summary
Going Medieval Mega Trainer (`v1.5.0`) deposu için ilk kez onboarding ve discovery protokolü çalıştırıldı; Git geçmişi, kaynak kod (`GoingMedievalTrainer.cs`), PowerShell kurulum/kaldırma betikleri, derlenmiş DLL ve dağıtım ZIP paketi incelenerek `PROJECT_RULES.md` kanıtlanabilir bilgilerle dolduruldu ve `DEVELOPMENT_LOG.md` oluşturuldu.

### Changes
- `PROJECT_RULES.md` içindeki tüm bölümler (proje kimliği, teknoloji yığını, mimari, komutlar, UI/kod kuralları, kısıtlamalar, web dışı `N/A` hedefleri ve projeye özel Definition of Done) depo kanıtlarıyla güncellendi.
- `DEVELOPMENT_LOG.md` dosyası `UNIVERSAL_RULES.md` §16 şemasına uygun ilk Türkçe onboarding kaydıyla oluşturuldu.
- Mevcut kaynak kod, derleme betikleri, ikili dosyalar ve `README.md` üzerinde hiçbir değişiklik yapılmadı.

### Validation
- `git status / branch / remote / log incelemesi` — `PASS`
- `GoingMedievalTrainer.dll ve release ZIP (BepInEx 5.4.23.2 / 0Harmony 2.9.0.0 / Doorstop 4.3.0.0) metadata doğrulaması` — `PASS`
- `Roslyn csc.exe (5.12.0-1.26502.2) ile geçici DLL'e salt-okunur derleme kontrolü` — `PASS`
- `.\Build-And-Install.ps1 / .\Uninstall.ps1 tam betik çalıştırması` — `NOT RUN`

### Notes
Doğrulama durumu `PARTIALLY_VERIFIED` olarak işaretlendi: kod tabanı ve Roslyn derlemesi doğrulandı; yerel oyun klasörüne/takip edilen ikili dosyalara yazan `Build-And-Install.ps1` ve `Uninstall.ps1` güvenlik ve salt-okunur kapsam gereği çalıştırılmadı (`UNVERIFIED`). Ayrıca `Build-And-Install.ps1` ve `Uninstall.ps1` içinde yerel Visual Studio/Epic Games yolları sabit kodlanmış durumda, `.gitignore` hâlâ eski `GoingMedieval_MegaTrainer_TR_v1.3.0.zip` adını içeriyor, kural dosyaları (`GEMINI.md`, `UNIVERSAL_RULES.md`, `PROJECT_RULES.md`, `DEVELOPMENT_LOG.md`) henüz Git'te takip edilmiyor ve resmi güncelleme/onay/PR politikaları tanımsız (`UNKNOWN`).
