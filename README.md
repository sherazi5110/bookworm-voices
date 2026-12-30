# Voices for Bookworm

The voices that the [Bookworm](https://github.com/sherazi5110/bookworm) app downloads when you ask for them in Settings, Narrator. They run on the device, with [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx).

The files are in [`v1`](v1). GitHub takes no file over 100 MB, so `heart-model.onnx` is cut into pieces of 90 MB: put one after the other they are the whole file again. The voices are unchanged copies of what their makers published; `SHA256SUMS` lists the checksum of each.

| Files | Voices | Made by | Licence |
|---|---|---|---|
| `story-*` | Storytellers, 27 languages | [Supertonic 3](https://huggingface.co/Supertone/supertonic-3) by Supertone | [OpenRAIL-M](licences/Supertonic-OpenRAIL-M.txt) |
| `heart-*` | Heart and friends, English and Chinese | [Kokoro 82M](https://huggingface.co/hexgrad/Kokoro-82M) by hexgrad | [Apache 2.0](licences/Apache-2.0.txt) |
| `zara-*`, `ahsan-*` | Zara and Ahsan, Urdu | [Matcha-TTS Urdu](https://huggingface.co/AhsanTalal) by Ahsan Talal | [Apache 2.0](licences/Apache-2.0.txt) |
| `nawa-*` | Mehr and Kamal, Urdu (synthetic voices) | [Nawa-TTS](https://huggingface.co/mahwizzzz/Nawa-TTS) by Mahwiz Khalil | [MIT](licences/Nawa-MIT.txt) |
| `fasih-*` | Fasih, Urdu | [Piper Urdu voice](https://huggingface.co/IhorShevchuk/piper-voice-ur-fasih) by Ihor Shevchuk, from recordings by Muhammad Noman | MIT |
| `khadijah-*`, `musa-*`, `persian-*` | Khadijah and Musa, Persian | [Matcha-TTS Persian](https://huggingface.co/mah92) by mah92 | CC0 1.0 |
| `vocos22.onnx` | Used by the Urdu and Persian voices | [Vocos](https://github.com/gemelo-ai/vocos) | [Apache 2.0](licences/Apache-2.0.txt) |

## Reading comics

These find the balloons in a comic, read their lettering and tell speakers apart. The parts marked * were changed: turned into ONNX files or made smaller (8-bit numbers).

| Files | What it does | Made by | Licence |
|---|---|---|---|
| `comic-finder.onnx` * | Finds balloons and captions | [Comic text and bubble detector](https://huggingface.co/ogkalu/comic-text-and-bubble-detector) by ogkalu | [Apache 2.0](licences/Apache-2.0.txt) |
| `comic-eye.onnx`, `comic-pen.onnx`, `comic-letters.txt` * | Reads the lettering | [comic-ocr](https://huggingface.co/TareHimself/comic-ocr) by TareHimself | [Apache 2.0](licences/Apache-2.0.txt) |
| `comic-heads.onnx` | Finds heads | [Anime head detection](https://huggingface.co/deepghs/anime_head_detection) by deepghs | MIT |
| `comic-faces.onnx`, `comic-woman.bin` * | Tells faces apart | The picture half of [TinyCLIP](https://huggingface.co/wkcn/TinyCLIP-ViT-40M-32-Text-19M-LAION400M) by Microsoft; `comic-woman.bin` was worked out with its text half | [MIT](licences/TinyCLIP-MIT.txt) |

The OpenRAIL-M licence limits what the Storytellers may be used for. Those limits, in its Attachment A, also hold for anyone who uses these copies.
