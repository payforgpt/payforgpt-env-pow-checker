# ChatGPT Env & Live PoW Monitor — PayForGPT (v1.1.0)

Pure client-side, zero-upload Chrome & Microsoft Edge Manifest V3 extension for monitoring live ChatGPT `proofofwork.difficulty`, inspecting Cloudflare exit region / PoP / WARP / timezone consistency, and exporting shareable 960×540 diagnostic PNG cards — in **繁體中文（港澳）**, **简体中文**, and **English**.


## 2026-12-26 网络环境、PoW 降智与支付 3DS 排查速查

- **资格核对**：ChatGPT、Codex 与 Gemini Helium 的地区资格、账号类型和模型可见性要分开验证。中国大陆不在 Gemini Ultra 官方支持列表内，Helium Cyber 受 allowlist、API-only 及 Global/US 条件限制，不能把商家命名当成全量开放公告。
- **联合排查顺序**：先记录地区、设备、时区、Cloudflare PoP、PoW 难度和 3DS 结果，再区分网络环境异常、降智表现、支付拒付和额度问题。不要通过 Cookie、Session 或关闭安全校验来“修复”。
- **免费浏览器本地工具**：
  - [网络环境资格检查](https://payforgpt.com/tools/env-check)
  - [降智与 PoW 检查](https://payforgpt.com/tools/jiangzhi-check)
  - [支付拒付检查](https://payforgpt.com/tools/payment-decline-check)
  - [额度重置追踪](https://payforgpt.com/tools/quota-reset-tracker)

- Web full version (6-dimension Env Check): <https://payforgpt.com/tools/env-check>
- Web full version (PoW + 5 capability probes): <https://payforgpt.com/tools/jiangzhi-check>
- Hong Kong & Macau team/company procurement guide: <https://payforgpt.com/zh-hant/region/hong-kong-macau-company-chatgpt-procurement-guide>
- Enterprise China VAT invoice & procurement hub: <https://payforgpt.com/qiye-caigou>

## What's New in v1.1.0

1. **Passive Live PoW Monitor on `chatgpt.com` / `chat.openai.com`**:
   - `content/pow-hook.js` (`MAIN` world, `document_start`) passively inspects only `sentinel/chat-requirements` JSON responses and extracts strictly 4 non-sensitive fields (`difficulty`, `required`, `persona`, `turnstileRequired`).
   - `content/badge.js` (`ISOLATED` world, `document_idle`) renders a sleek, draggable, hideable Shadow DOM floating pill in the bottom-right corner (`PoW: 0x00ffff · JP`) and syncs the snapshot locally via `chrome.storage.local`.
2. **Trilingual Popup (`繁體` / `简体` / `EN`) + Live Banner + Toggle**:
   - Auto-detects browser language with 1-click switching across Traditional Chinese, Simplified Chinese, and English.
   - Displays a **Live ChatGPT PoW** status banner in Tab 1 with an inline switch to show/hide the floating corner badge, plus Cloudflare PoP, risky-colo, WARP, timezone mismatch, and `webdriver` checks.
3. **5-Tier PoW Analyzer + Local PNG Share Card Export**:
   - Auto-fills live captures (with a `Use Live` chip) and supports both standard hex (`0x00ffff`, `0x005200`) and short Sentinel prefixes (`000032`, `000008`, `000002`).
   - Renders and downloads a crisp 960×540 PNG diagnostic card 100% locally via `<canvas>`.
4. **Shared Pure Logic Module & Automated Unit Tests**:
   - `lib/pow-core.js` (UMD: browser + Node.js) with unit tests in `tests/pow-core.test.mjs`.

## Privacy & Security Guarantees

- **Least-privilege permissions**: Requests **only** `"storage"` — zero `cookies`, `tabs`, `history`, or `webRequest` permissions.
- **Never reads or transmits** ChatGPT passwords, cookies, `Authorization` headers, `Session JSON`, or chat messages.
- **100% local processing**: Direct credential-free (`credentials: "omit"`) Cloudflare `/cdn-cgi/trace` lookup; zero telemetry or server relay.
- Independent third-party utility by PayForGPT; not affiliated with or endorsed by OpenAI.

## Development, Testing & Packaging

```bash
# Run unit tests (Node 22+)
node --test tests/pow-core.test.mjs

# Build clean runtime-only extension zip for Chrome Web Store & Edge Add-ons
./scripts/build-zip.sh

# Re-render 1280x800 screenshots + 440x280 promo tile (24-bit RGB PNG)
python3 scripts/render-store-assets.py
```

## Local Install / Store Submission

1. Open `chrome://extensions/` (or `edge://extensions/`) and enable **Developer mode**.
2. Click **Load unpacked** and select this repository folder.
3. For **Chrome Web Store** and **Microsoft Edge Add-ons**, upload `dist/payforgpt-env-pow-checker-v1.1.0.zip`, upload the assets in `store-assets/`, and copy the submission metadata & permission justifications from [STORE_LISTING.md](./STORE_LISTING.md) & [PRIVACY.md](./PRIVACY.md).
