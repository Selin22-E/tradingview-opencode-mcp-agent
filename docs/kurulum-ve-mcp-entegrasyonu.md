# Kurulum, CDP Bağlantısı, OpenCode Yapılandırması ve MCP Araçları

## 1. İndirme, Bağımlılıklar ve Sözdizimi Kontrolü
1. Depo `C:\tradingview-project\tradingview-opencode-agent` dizinine `git clone https://github.com/jadatorin/tradingview-opencode-agent.git` ile alındı.
2. `node --version` (`v24.22.0`) ve `npm.cmd --version` (`11.19.1`) doğrulandıktan sonra `npm.cmd install` çalıştırıldı.
3. `src/` altındaki altı JavaScript dosyası (`config.js`, `index.js`, `server.js`, `cdp-client.js`, `cdp-commands.js`, `trading-helpers.js`) PowerShell üzerinden `node --check` ile sözdizimi yönünden kontrol edildi.

## 2. Chrome CDP ve MCP Sunucusunun Başlatılması
- Chrome, `.\launchers\launch_tv_cdp.ps1` betiği ile `-ProfilePath "$env:USERPROFILE\.tv-cdp-profile"` parametresi verilerek `127.0.0.1:9222` CDP portu üzerinden başlatıldı.
- Ayrı bir PowerShell penceresinde `npm.cmd start` (`node src/index.js`) çalıştırılarak `Connected to Chrome on port 9222` ve `CDP connection established` çıktıları gözlemlendi.

## 3. OpenCode Yapılandırması ve Bağlantı Doğrulaması
- `npm.cmd install -g opencode-ai` ile kurulan OpenCode (`opencode.cmd --version` -> `1.19.3`) için `$env:USERPROFILE\.config\opencode\opencode.json` dosyası oluşturuldu.
- `opencode.cmd mcp list` komutuyla `tradingview connected` (`1 server(s)`) durumu doğrulandı.

## 4. İncelenen MCP Araç Grupları
- **Grafik ve Piyasa Verisi:** `chart_get_state`, `quote_get`, `data_get_ohlcv`, `batch_run`, `data_get_study_values`
- **Pine Script ve Çizim Araçları:** `data_get_pine_labels`, `data_get_pine_lines`, `data_get_pine_tables`, `draw_shape`, `draw_list`, `draw_remove`, `draw_clear`
- **Alarm ve Replay Araçları:** `alert_create`, `alert_list`, `alert_delete`, `replay_start`, `replay_step`, `replay_status`, `replay_stop`
- **Bağlantı ve Ekran Görüntüsü:** `tv_launch`, `tv_health_check`, `capture_screenshot`
