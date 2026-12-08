# Güvenlik / Security Policy

## Sürüm Doğrulama / Release Verification

Oyunu yalnızca [GitHub Releases](https://github.com/fkalsasx/mimo-and-the-bloombop/releases/latest) sayfasındaki `Mimo-and-the-Bloombop-Windows.zip` dosyasından indirin ve çalıştırmadan önce yayınlanan `SHA256SUMS.txt` değeriyle doğrulayın:

```powershell
Get-FileHash .\Mimo-and-the-Bloombop-Windows.zip -Algorithm SHA256
```

Sürüm dijital olarak imzalanmadığı için Windows uyarı gösterebilir. Güvenlik yazılımınızı devre dışı bırakmayın; yalnızca indirme kaynağını ve SHA-256 özetini doğrulayın.

Download the game only from the official `Mimo-and-the-Bloombop-Windows.zip` release asset and verify its checksum against `SHA256SUMS.txt` before launching. Keep your security software enabled.

## Güvenlik Açığı Bildirimi / Reporting a Vulnerability

Mümkünse deponun **Security → Advisories → Report a vulnerability** seçeneğini kullanın. Bu seçenek kapalıysa, ayrıntıları herkese açık paylaşmadan özel iletişim kanalı isteyen kısa bir issue açın.

Use the repository's **Security → Advisories → Report a vulnerability** option when available, or open a minimal issue requesting a private contact route without posting exploit details or personal data publicly.

## Sınırlar / Boundaries

- Bu oyun tamamen çevrimdışı çalışan tek oyunculu bir Windows dağıtımıdır; reklam, telemetri veya uzak sunucu bağlantısı içermez. Ayrıntılar için [PRIVACY.md](PRIVACY.md) dosyasına bakın.
- This standalone Windows build is an offline single-player game with no telemetry, ads, or remote servers. See [PRIVACY.md](PRIVACY.md) for local save-data details.
