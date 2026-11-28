![](https://img.shields.io/badge/vbook-extensions-black?style=for-the-badge&logo=readme&logoColor=white&labelColor=3166B0)
![](https://img.shields.io/badge/hosted%20by-localhost-brightgreen?style=for-the-badge&logo=serverless)
![](https://img.shields.io/badge/quality-trust_me_bro-DB1?style=for-the-badge)
![](https://img.shields.io/badge/works_on-my_machine-3DDC84?style=for-the-badge)

# 1 số extensions cá nhân dùng cho app đọc sách vBook

cách cài đặt extensions:
- nguồn tự động:<br/>
https://raw.githubusercontent.com/phineas-pta/my-vbook-ext/refs/heads/main/plugins_list.json
- thủ công: vào mục Releases để tải file zip về cài vBook

## nghe đọc truyện (TTS) = OpenAI-compatible API endpoints

có thể dùng với OpenAI bình thường hoặc các endpoints selfhost

ng dùng cần phải nhập 3 settings:
- API endpoint URL (thường sẽ kết thúc với đuôi 'v1')
- API key
- TTS model

👉 [hướng dẫn setup chạy local trên pc](tts-openai/README.md) 👈

TODO:
- [x] tinh chỉnh code từ NghiTTS để chạy dc processor đối với model ko đọc dc chữ số
- [ ] tìm kiếm nguyên nhân lỗi file gguf của NghiTTS (nền PiperTTS)
- [ ] tìm thêm các model tiếng việt khác dc hỗ trợ với `audio.cpp`

## trợ lý (chatbot) = OpenAI-compatible API endpoints

hàng gốc: https://github.com/Darkrai9x/vbook-extensions/tree/master/chatgpt-ai 👈 chỉ dùng dc với OpenAI

extension này dùng dc với OpenAI bình thường hoặc các endpoints selfhost

ng dùng cần phải nhập 3 settings:
- API endpoint URL (thường sẽ kết thúc với đuôi 'v1')
- API key
- Assistant model

👉 [sơ lược về chạy local trên pc](chat-openai/README.md) 👈

TODO:
- [ ] tìm kiếm nguyên nhân lỗi khi dùng tools calling với `llama.cpp` (lúc lỗi lúc ko)

dịch = OpenAI-compatible API endpoints: 👉 https://github.com/Moleys/vbook-ext/tree/main/openai-compatible

# ghi chú + credits

hướng dẫn viết extensions + hàng mẫu:
- https://github.com/Darkrai9x/vbook-extensions/blob/master/extension-api.md
- https://github.com/dat-bi/ext-vbook/tree/main/vbook-tool/context
- dùng Rhino JS engine nên
  - chỉ viết pure JS ko dc cài thêm node packages
  - nhiều lúc dùng `const` lại gây lỗi, bắt buộc phải dùng `let` hoặc `var`
- khi lên version mới, cần update cả `plugin.json` và `plugins_list.json`

<details>

<summary>1 vài OpenAI-compatible API endpoints</summary>

đương nhiên là phải nạp tiền 🤑 chỉ có selfhost là vừa free vừa uncensored

- OpenRouter: `https://openrouter.ai/api/v1` (ít bị kiểm duyệt)
- Venice: `https://api.venice.ai/api/v1` (uncensored)
- HuggungFace: `https://router.huggingface.co/v1`
- OpenAI: `https://api.openai.com/v1`
- Claude: `https://api.anthropic.com/v1`
- Gemini: `https://generativelanguage.googleapis.com/v1beta/openai`
- Deepseek: `https://api.deepseek.com`
- Grok: `https://api.x.ai/v1`
- Qwen: `https://ap-southeast-1.maas.qwencloudapi.com/compatible-mode/v1`
- Muse: `https://api.meta.ai/v1`
- GLM: `https://api.z.ai/api/paas/v4`
- Kimi: `https://api.moonshot.ai/v1`
- MiniMax: `https://api.minimax.io/v1`
- Hy: `https://tokenhub-intl.tencentcloudmaas.com/v1`
- MiMo: `https://api.xiaomimimo.com/v1`
- Mistral: `https://api.mistral.ai/v1`
- nividia nim: `https://integrate.api.nvidia.com/v1`

</details>

nguồn icon copy từ:
- https://cdn.openai.com/brand/openai-logos.zip
- https://github.com/Read-Aloud/read-aloud/blob/master/img/icon.png
- https://github.com/ggml-org/llama.cpp/blob/master/media/llama1-icon.svg
