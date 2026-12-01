# hướng dẫn setup chạy local trên pc

có thể chạy local trên pc (ko cần gpu) trong cùng mạng wifi nội bộ: chạy tts trên pc, phát audio trên đt, ko sợ đt nóng máy + hao pin

tải `audio.cpp` về từ: https://github.com/0xShug0/audio.cpp/releases/latest
- card nvidia: chọn `cuda` (tải kèm thêm `cudart` nếu chưa cài CUDA vào hệ thống)
- card amd hoặc cpu đời mới: chọn `vulkan`
- cpu đời cũ: chọn `cpu`

chuẩn bị model và khởi tạo file `config.json`:

<details name="matching-name">

<summary>VieNeu TTS: nhanh + nhẹ + nhiều giọng (có tính năng clone voice nhưng cần python)</summary>

tải file gguf: https://huggingface.co/pnnbao-ump/VieNeu-TTS-v3-Turbo/blob/main/gguf/vieneu-v3-turbo-q8_0.gguf

tải thêm folder 25 giọng mặc định [`vieneu_voices`](vieneu_voices.zip) (nguồn: lấy từ cùng repo huggingface ở trên)

*update: bản fine-tune đỡ lỗi hơn:* https://huggingface.co/doof-ferb/vienue-v3-turbo-enhanced-gguf/blob/main/vieneu-v3-turbo-enhanced-q8_0.gguf

tải thêm `sea-g2p`:
- link: https://github.com/pnnbao97/sea-g2p/releases/latest
- file `sea_g2p.bin`
- file library: `dll` cho windows, `dylib` cho mac, `so` cho linux

ví dụ pc ko có gpu

```json
{
	"host": "0.0.0.0",
	"port": 5000,
	"backend": "cpu",
	"threads": 4,
	"max_loaded_models": 1,
	"cors_origins": "*",
	"models": [
		{
			"id": "vieneu",
			"family": "vieneu_v3_turbo",
			"path": "vieneu-v3-turbo-q8_0.gguf",
			"task": "tts",
			"voice_presets": {
				"Adam - Nam miền Nam - giọng tự nhiên": {
					"options": {
						"reference_codes_file": "vieneu_voices/adam/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/adam/speaker.emb.txt"
					}
				},
				"Adam bựa - Nam miền Bắc - giọng tự nhiên": {
					"options": {
						"reference_codes_file": "vieneu_voices/adam_bua/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/adam_bua/speaker.emb.txt"
					}
				},
				"Anh Khôi - Nam miền Bắc - giọng kể chuyện": {
					"options": {
						"reference_codes_file": "vieneu_voices/anh_khoi/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/anh_khoi/speaker.emb.txt"
					}
				},
				"Đoan Trang - Nữ miền Bắc - giọng tự nhiên": {
					"options": {
						"reference_codes_file": "vieneu_voices/doan_trang/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/doan_trang/speaker.emb.txt"
					}
				},
				"Đức Trí - Nam miền Nam - giọng đọc truyện": {
					"options": {
						"reference_codes_file": "vieneu_voices/duc_tri/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/duc_tri/speaker.emb.txt"
					}
				},
				"Kim Thanh - Nữ miền Nam - giọng đọc truyện": {
					"options": {
						"reference_codes_file": "vieneu_voices/kim_thanh/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/kim_thanh/speaker.emb.txt"
					}
				},
				"Mai Anh - Nữ miền Bắc - giọng tin tức": {
					"options": {
						"reference_codes_file": "vieneu_voices/mai_anh/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/mai_anh/speaker.emb.txt"
					}
				},
				"Mạnh Dũng - Nam miền Bắc - giọng tự nhiên": {
					"options": {
						"reference_codes_file": "vieneu_voices/manh_dung/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/manh_dung/speaker.emb.txt"
					}
				},
				"Minh Đức - Nam miền Bắc - giọng tin tức": {
					"options": {
						"reference_codes_file": "vieneu_voices/minh_duc/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/minh_duc/speaker.emb.txt"
					}
				},
				"Minh Quân Pro - Nam miền Bắc - giọng tự nhiên": {
					"options": {
						"reference_codes_file": "vieneu_voices/minh_quan_pro/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/minh_quan_pro/speaker.emb.txt"
					}
				},
				"Minh Triết - Nam miền Nam - giọng tin tức": {
					"options": {
						"reference_codes_file": "vieneu_voices/minh_triet/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/minh_triet/speaker.emb.txt"
					}
				},
				"Mỹ Duyên - Nữ miền Nam - giọng đọc truyện": {
					"options": {
						"reference_codes_file": "vieneu_voices/my_duyen/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/my_duyen/speaker.emb.txt"
					}
				},
				"Ngọc Huyền - Nữ miền Bắc - giọng tự nhiên": {
					"options": {
						"reference_codes_file": "vieneu_voices/ngoc_huyen/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/ngoc_huyen/speaker.emb.txt"
					}
				},
				"Ngọc Linh - Nữ miền Bắc - giọng kể chuyện": {
					"options": {
						"reference_codes_file": "vieneu_voices/ngoc_linh/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/ngoc_linh/speaker.emb.txt"
					}
				},
				"Ngọc Trân - Nữ miền Trung - giọng tự nhiên": {
					"options": {
						"reference_codes_file": "vieneu_voices/ngoc_tran/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/ngoc_tran/speaker.emb.txt"
					}
				},
				"Phạm Tuyên - Nam miền Bắc - giọng tự nhiên": {
					"options": {
						"reference_codes_file": "vieneu_voices/pham_tuyen/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/pham_tuyen/speaker.emb.txt"
					}
				},
				"Quang Sơn - Nam miền Trung - giọng tự nhiên": {
					"options": {
						"reference_codes_file": "vieneu_voices/quang_son/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/quang_son/speaker.emb.txt"
					}
				},
				"Quỳnh Anh - Nữ miền Bắc - giọng đọc truyện": {
					"options": {
						"reference_codes_file": "vieneu_voices/quynh_anh/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/quynh_anh/speaker.emb.txt"
					}
				},
				"Thái Sơn - Nam miền Nam - giọng kể chuyện": {
					"options": {
						"reference_codes_file": "vieneu_voices/thai_son/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/thai_son/speaker.emb.txt"
					}
				},
				"Thanh Bình - Nam miền Bắc - giọng kể chuyện": {
					"options": {
						"reference_codes_file": "vieneu_voices/thanh_binh/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/thanh_binh/speaker.emb.txt"
					}
				},
				"Thiền Tâm Đức - Nam miền Bắc - giọng kể chuyện": {
					"options": {
						"reference_codes_file": "vieneu_voices/thien_tam_duc/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/thien_tam_duc/speaker.emb.txt"
					}
				},
				"Thục Đoan - Nữ miền Nam - giọng kể chuyện": {
					"options": {
						"reference_codes_file": "vieneu_voices/thuc_doan/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/thuc_doan/speaker.emb.txt"
					}
				},
				"Thùy Dung - Nữ miền Nam - giọng tin tức": {
					"options": {
						"reference_codes_file": "vieneu_voices/thuy_dung/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/thuy_dung/speaker.emb.txt"
					}
				},
				"Trúc Ly - Nữ miền Bắc - giọng tự nhiên": {
					"options": {
						"reference_codes_file": "vieneu_voices/truc_ly/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/truc_ly/speaker.emb.txt"
					}
				},
				"Xuân Vĩnh - Nam miền Bắc - giọng tự nhiên": {
					"options": {
						"reference_codes_file": "vieneu_voices/xuan_vinh/ref_codes.txt",
						"speaker_embedding_file": "vieneu_voices/xuan_vinh/speaker.emb.txt"
					}
				}
			}
		}
	],
	"default_session_options": {
		"vieneu_v3_turbo.g2p_library": "sea_g2p_rs-windows-x86_64.dll",
		"vieneu_v3_turbo.g2p_dict_file": "sea_g2p.bin"
	}
}
```

để clone voice: cần biết sử dụng python: cài `pip install vieneu` rồi chạy:

```python
import numpy as np
from vieneu._v3_turbo_engine import VieNeuTTSv3Turbo
tts = VieNeuTTSv3Turbo()

spk, codes = tts.prepare_reference("rZnygcVV3vI.wav") # file audio cần clone voice
np.savetxt("speaker.emb.txt", spk, encoding="utf-8", fmt="%.8f", newline=",")
np.savetxt("ref_codes.txt", codes, encoding="utf-8", fmt="%d")
```

sửa file `config.json` thêm đường dẫn tới 2 file `speaker.emb.txt` và `ref_codes.txt`

</details>

<details name="matching-name">

<summary>OmniVoice: nặng hơn + có clone voice dễ setup hơn</summary>

tải file gguf: https://huggingface.co/doof-ferb/KhanhTTS-OmniVoice-GGUF/blob/main/KhanhTTS-OmniVoice-q8_0.gguf

lỗi ko đọc dc chữ số: cần bật advanced options > bật pre-process

chuẩn bị file audio để clone voice

ví dụ pc có gpu nvidia clone voice Nguyễn Ngọc Ngạn

```json
{
	"host": "0.0.0.0",
	"port": 5000,
	"backend": "cuda",
	"threads": 1,
	"max_loaded_models": 1,
	"cors_origins": "*",
	"models": [
		{
			"id": "omnivoice",
			"family": "omnivoice",
			"path": "KhanhTTS-OmniVoice-q8_0.gguf",
			"task": "tts",
			"voice_presets": {
				"ngocngan3701": {
					"voice_ref": "rZnygcVV3vI.wav",
					"reference_text": "Kính thưa quý vị, từ bao nhiêu năm qua, tất cả các băng đọc truyện của Nguyễn Ngọc Ngạn do trung tâm Thuý Nga thực hiện, đã bị những người lạ đưa lên bừa bãi trên mạng."
				}
			}
		}
	],
	"default_session_options": {
		"omnivoice.perf_mode": "flash_attention"
	}
}
```

</details>

<details name="matching-name">

<summary>Boson Higgs Audio TTS v3: nặng hơn nhiều + có clone voice + chất lượng cao hơn</summary>

tải file gguf: https://huggingface.co/audio-cpp/audio.cpp-gguf/blob/main/Higgs-Audio-v3-TTS-4B-GGUF/higgs-audio-v3-tts-4b-q8_0.gguf

lỗi nhiều lúc đoạn text quá dài sẽ bị tắt tiếng

chuẩn bị file audio để clone voice

ví dụ pc có gpu nvidia clone voice Nguyễn Ngọc Ngạn

```json
{
	"host": "0.0.0.0",
	"port": 5000,
	"backend": "cuda",
	"threads": 1,
	"max_loaded_models": 1,
	"cors_origins": "*",
	"models": [
		{
			"id": "higgs",
			"family": "higgs_audio_tts",
			"path": "higgs-audio-v3-tts-4b-q8_0.gguf",
			"task": "tts",
			"default_request_options": {
				"allow_incomplete_generation": true
			},
			"voice_presets": {
				"ngocngan3701": {
					"voice_ref": "rZnygcVV3vI.wav",
					"reference_text": "Kính thưa quý vị, từ bao nhiêu năm qua, tất cả các băng đọc truyện của Nguyễn Ngọc Ngạn do trung tâm Thuý Nga thực hiện, đã bị những người lạ đưa lên bừa bãi trên mạng."
				}
			}
		}
	],
	"default_session_options": {
		"higgs_audio_tts.attention": "flash",
		"higgs_audio_tts.reference_prefill_mode": "exact"
	}
}
```

</details>

<details name="matching-name">

<summary>Piper: nhẹ nhất nhưng ko có clone voice</summary>

**file gguf đang bị lỗi chưa dùng dc**

giải pháp tạm thời cho dân coder python:
- tải file onnx gốc từ NghiTTS: https://github.com/nghimestudio/nghitts (mục Models > link google drive)
- cài: `pip install fastapi uvicorn piper-tts vietnormalizer`
  - card nvidia: `pip uninstall -y onnxruntime; pip install "onnxruntime-gpu[cuda,cudnn]"`
  - card amd (linux only): tải `onnxruntime-migraphx` từ https://repo.radeon.com/rocm/manylinux/
  - intel openvino: `pip uninstall -y onnxruntime; pip install openvino==2025.4.1 onnxruntime-openvino`
- code FastAPI để giả lập OpenAI: [`pipertts_openai.py`](pipertts_openai.py)
- chạy: `python pipertts_openai.py --host 0.0.0.0 --allow-cors --onnx ngocngan3701.onnx`

**nhắc lại lần nữa: file gguf dưới đây đang bị lỗi chưa dùng dc**

tải file gguf (mỗi model là 1 giọng riêng): https://huggingface.co/doof-ferb/nghitts-copy/tree/main/gguf

tải thêm `espeak-ng` về từ https://github.com/espeak-ng/espeak-ng

ví dụ pc ko có gpu chạy giọng Thanh Phương Viettel

```json
{
	"host": "0.0.0.0",
	"port": 5000,
	"backend": "cpu",
	"threads": 4,
	"max_loaded_models": 1,
	"cors_origins": "*",
	"models": [
		{
			"id": "piper",
			"family": "piper_tts",
			"path": "thanhphuong2-f32.gguf",
			"task": "tts"
		}
	],
	"default_session_options": {
		"piper_tts.espeak_library_path": "C:/Program Files/eSpeak NG/libespeak-ng.dll",
		"piper_tts.espeak_data_path": "C:/Program Files/eSpeak NG/espeak-ng-data"
	}
}
```

</details>

khởi chạy: `audiocpp_server.exe --config config.json`

lấy ip của pc trong mạng wifi nội bộ: `arp -a`<br />
(trên linux/mac có thể cần phải cài thêm kiểu ví dụ `apt-get install net-tools`)

trong vBook, phần cài đặt của extension:
- điền vào mục url theo dạng: `http://192.168.█.█:5000/v1`
- điền gì vào api key cũng dc
- điền tên model theo `id` trong file `config.json` ở trên

`audio.cpp` chưa hỗ trợ api key nên vụ bảo mật ae phải tự xử lí

tham khảo 1 số model khác xem #1

còn rất nhiều model đa ngôn ngữ khác, xem thêm:
- `audio.cpp`: https://github.com/0xShug0/audio.cpp/tree/main/docs/tts.md
- `CrispASR`: https://github.com/CrispStrobe/CrispASR/blob/main/docs/tts.md
- `llama.cpp`: https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal/tts.md
- `sglang`: https://github.com/sgl-project/sglang-omni/blob/main/docs/basic_usage/tts.md
- `vllm`: https://github.com/vllm-project/vllm-omni/blob/main/examples/online_serving/text_to_speech/README.md

nếu audio quá chậm thì giảm độ dài tối đa xuống dưới 100<br/>
<img width="475" src="https://github.com/user-attachments/assets/f1378f47-f7a9-4559-8d82-4afda9a245d1" />

giải pháp tốt hơn là đợi vBook hỗ trợ streaming cho tts
