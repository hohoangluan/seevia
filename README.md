# SeeVia

**AI-assisted glasses for visually impaired people.** The wearer holds a button and speaks. The glasses photograph the scene and stream camera and voice to an AI server, which answers out loud in Vietnamese: what is in front of them, what a sign says, how much money they are holding, where an obstacle is. The same voice can call a relative, play music, read a text message or start an emergency call on the wearer's phone.

The wearer only listens. Glasses are the ears and eyes, the phone is the hands. Every reply is speech or a short audio cue, never "look at the screen".

> This is the entry point to the system. The code lives in three repositories, linked below.

## What it can do

| Ask | The glasses |
|---|---|
| "What is in front of me?" | Describe the scene from the photo, and answer follow-up questions |
| "Read this" | Line the camera up on the text, take a sharp still, read it aloud |
| "How much money is this?" | Count and name banknotes from a burst of photos |
| "Where is my bottle?" | Search live frames and guide the wearer toward the object |
| "Warn me about obstacles" | Watch the camera and cut in with a warning clip over anything playing |
| "Call Mum" · "Text Nam I'm late" | Call or text through the phone's SIM, after reading the request back with a cancel window |
| Triple-press the button | Start the emergency call to relatives and send a location link |
| "Play Mưa tháng sáu" · "Walk me to…" | Spotify playback and walking directions |
| (a message arrives) | Announce how many arrived, then ask whether to read them |

## How it fits together

```mermaid
flowchart LR
  G["<b>Glasses</b><br/>ESP32-S3 firmware<br/>camera · mic · speaker"] <-->|"WebSocket/TLS<br/>JPEG + ADPCM audio"| VH["<b>Voice server</b><br/>speech · vision · intent"]
  VH <--> LLM["LLM / VLM"]
  VH -->|"phone actions<br/>idempotent HTTP"| AB["<b>App platform</b><br/>command server"]
  AB -->|FCM| P["<b>Android app</b>"]
  P -->|"the real result"| AB
  AB -->|callback| VH
```

One spoken turn: the glasses stream photo and audio while the button is held; the server transcribes as the audio arrives, guesses the intent early, and routes to one of four lanes — conversation, reading, obstacle warning, or phone action. Phone actions are only reported as done after the phone confirms them.

## Repositories

| Repository | What it is | Stack |
|---|---|---|
| [**seevia-voice-server**](https://github.com/hohoangluan/seevia-voice-server) | The brain: streaming speech recognition, intent routing, scene and text understanding, obstacle warnings, speech synthesis | Python, FastAPI, WebSocket, ONNX Runtime (CUDA), sherpa-onnx |
| [**seevia-app-platform**](https://github.com/hohoangluan/seevia-app-platform) | Delivers actions to the phone and reports the real result back; the Android app that executes them | Python, FastAPI, PostgreSQL, Alembic, FCM · Kotlin, Jetpack Compose |
| [**your-eyes-esp32-firmware**](https://github.com/pngochuong/your-eyes-esp32-firmware) | The glasses firmware: push-to-talk, camera, ADPCM streaming, playback queue | C++, FreeRTOS, ESP32-S3 (Seeed XIAO ESP32S3 Sense) |

## Engineering highlights

- **Latency first.** Audio is encoded and uploaded while the user is still talking; speech is transcribed as it arrives; the likely lane is warmed up before the sentence ends. On real hardware the firmware measures 159–505 ms from button release to the server's reply.
- **Honest actions.** An HTTP `202` means *recorded*, not *done*. The wearer hears success only after the phone reports it.
- **Safety by default.** Emergency calls ask relatives in turn; every glasses endpoint needs a per-device token; no secret is ever read aloud or logged.
- **Obstacle warnings that do not depend on frame rate**, so a slower camera does not cause more false alarms.
- **Measured, not guessed.** Benchmarks for speech recognition, intent, hazard detection, OCR and money reading are in the repositories, with the scripts that produced them. The voice server has 2,700+ automated tests and the app platform 550+, including PostgreSQL integration tests.

## Status

A working research prototype, run on real glasses with a real phone. Not a production service.

## License

The original project documentation in this repository is licensed under the [Apache License 2.0](LICENSE) to the extent the respective copyright holders have granted those rights and unless separately specified. Copyright and attribution notices must be preserved as required by the license; see [NOTICE](NOTICE).

The linked software repositories have their own license and attribution notices. The independently maintained firmware repository, third-party content, external media, and trademarks are not relicensed by this notice.

---

## Tiếng Việt

**SeeVia** là kính thông minh hỗ trợ người khiếm thị. Người dùng giữ nút và nói; kính chụp ảnh, gửi hình và tiếng nói lên máy chủ AI, máy chủ trả lời bằng giọng nói tiếng Việt: trước mặt có gì, biển báo ghi gì, đang cầm tờ tiền bao nhiêu, vật cản ở đâu. Cũng bằng giọng nói, người dùng có thể gọi người thân, nhắn tin, mở nhạc, nghe tin nhắn đến hoặc gọi khẩn cấp qua điện thoại.

Người dùng chỉ nghe: kính là tai và mắt, điện thoại là đôi tay. Mọi phản hồi đều là tiếng nói hoặc âm báo ngắn, không bao giờ bảo "hãy xem màn hình".

Hệ thống gồm ba repo: [máy chủ giọng nói và thị giác](https://github.com/hohoangluan/seevia-voice-server), [nền tảng ứng dụng điện thoại (máy chủ lệnh và app Android)](https://github.com/hohoangluan/seevia-app-platform), và [firmware kính](https://github.com/pngochuong/your-eyes-esp32-firmware). Mô tả chi tiết từng phần nằm trong README của mỗi repo.

**Giấy phép:** [Apache 2.0](LICENSE) áp dụng cho tài liệu gốc trong repo này; xem [NOTICE](NOTICE) để biết thông tin ghi nhận tác giả. Các repo thành phần và tài nguyên bên thứ ba có điều khoản riêng.
