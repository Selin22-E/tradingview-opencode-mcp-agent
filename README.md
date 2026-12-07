# TradingView OpenCode Agent — Kurulum, MCP Entegrasyonu ve Test Raporu

Bu depo; `jadatorin/tradingview-opencode-agent` projesinin **Windows 11** ortamında **Git**, **PowerShell**, **Node.js**, **npm**, **Google Chrome**, **Chrome DevTools Protocol (CDP)** ve **OpenCode** ile kurulmasını, yapılandırılmasını ve test edilmesini kapsayan teknik uygulama dokümantasyonunu içerir.

> **Kapsam ve Güvenlik Notu:** Çalışmada bağlantı sağlığı (`tv_health_check`) ve açık grafik durumunun okunması (`chart_get_state`, `BINANCE: BTCUSDT`, `60` / 1 saat, `1920x1080`) salt-okunur düzeyde test edilmiştir; gerçek alım-satım işlemi yapılmamış ve tüm araçlar ayrı ayrı çalıştırıldığı iddia edilmemiştir. CDP portu (`127.0.0.1:9222`) ve kullanıcıya özel Chrome profil dizini (`$env:USERPROFILE\.tv-cdp-profile`) yerel ve güvenli sınırlar içinde tutulmalıdır.

---

## Çalışma Ortamı ve Temel Bileşenler

- **İşletim Sistemi:** Windows 11 Home
- **Çalışma Dizini:** `C:\tradingview-project\tradingview-opencode-agent`
- **Çalışma Ortamı / Paket Yöneticisi:** Node.js `v24.22.0` / npm `11.19.1`
- **Tarayıcı ve CDP:** Google Chrome üzerinden `127.0.0.1:9222`
- **MCP İstemcisi:** OpenCode `1.19.3` (`$env:USERPROFILE\.config\opencode\opencode.json`)

---

## Öne Çıkan Test ve Sorun Giderme Bulguları

- **Başarılı Adımlar:** Depo klonlama, `npm.cmd install` (94 paket eklendi, 95 paket denetlendi), 6 JS dosyasında manuel `node --check`, `launch_tv_cdp.ps1` ile CDP başlatma, `npm.cmd start` (`Connected to Chrome on port 9222`), `opencode.cmd mcp list` (`tradingview connected`), `tv_health_check` (`connected`) ve `chart_get_state` (`BINANCE: BTCUSDT`).
- **Karşılaşılan Sorunlar ve Yaklaşımlar:**
  - `opencode.ps1` çalıştırma politikası engeli için politika kalıcı değiştirilmeden `opencode.cmd` kullanıldı.
  - `npm test` (`node src/cli/index.js status`) eksik CLI dosyası nedeniyle başarısız oldu; sözdizimi manuel `node --check` ile kontrol edildi.
  - `npm run lint` (`node --check src/**/*.js`) Windows PowerShell glob eşleşmesi nedeniyle başarısız oldu; dosyalar PowerShell döngüsüyle tek tek kontrol edildi.
  - `npm audit` çıktısındaki 8 güvenlik açığı (1 düşük, 2 orta, 4 yüksek, 1 kritik) sürümleri otomatik bozmamak için doğrudan `npm audit fix` ile değiştirilmeden bakım notu olarak kaydedildi.

---

## Depo İçeriği

- `README.md` — Proje özeti, ortam bileşenleri, test/sorun giderme özeti ve depo haritası.
- `docs/kurulum-ve-mcp-entegrasyonu.md` — Adım adım kurulum, CDP başlatma, `opencode.json` yapılandırması ve MCP araç grupları.
- `docs/test-sorun-giderme-ve-guvenlik.md` — `tv_health_check` ve `chart_get_state` test çıktıları, hata analizleri ve güvenlik değerlendirmesi.
- `config/opencode.example.json` — Kullanılan MCP yapılandırma dosyasının örnek şablonu.
- `references/kaynaklar.md` — Kaynak proje deposu ve resmi teknik dokümantasyon bağlantıları.
