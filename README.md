# Voices for Bookworm

The voices that the [Bookworm](https://github.com/sherazi5110/bookworm) app downloads when you ask for them in Settings, Narrator. They run on the device, with [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx).

The files are in [`v1`](v1). GitHub takes no file over 100 MB, so `heart-model.onnx` is cut into pieces of 90 MB: put one after the other they are the whole file again. They are unchanged copies of what their makers published; `SHA256SUMS` lists the checksum of each.

| Files | Voices | Made by | Licence |
|---|---|---|---|
| `story-*` | Storytellers, 27 languages | [Supertonic 3](https://huggingface.co/Supertone/supertonic-3) by Supertone | [OpenRAIL-M](licences/Supertonic-OpenRAIL-M.txt) |
| `heart-*` | Heart and friends, English and Chinese | [Kokoro 82M](https://huggingface.co/hexgrad/Kokoro-82M) by hexgrad | [Apache 2.0](licences/Apache-2.0.txt) |
| `zara-*`, `ahsan-*` | Zara and Ahsan, Urdu | [Matcha-TTS Urdu](https://huggingface.co/AhsanTalal) by Ahsan Talal | [Apache 2.0](licences/Apache-2.0.txt) |
| `nawa-*` | Mehr and Kamal, Urdu (synthetic voices) | [Nawa-TTS](https://huggingface.co/mahwizzzz/Nawa-TTS) by Mahwiz Khalil | [MIT](licences/Nawa-MIT.txt) |
| `fasih-*` | Fasih, Urdu | [Piper Urdu voice](https://huggingface.co/IhorShevchuk/piper-voice-ur-fasih) by Ihor Shevchuk, from recordings by Muhammad Noman | MIT |
| `khadijah-*`, `musa-*`, `persian-*` | Khadijah and Musa, Persian | [Matcha-TTS Persian](https://huggingface.co/mah92) by mah92 | CC0 1.0 |
| `vocos22.onnx` | Used by the Urdu and Persian voices | [Vocos](https://github.com/gemelo-ai/vocos) | [Apache 2.0](licences/Apache-2.0.txt) |

The OpenRAIL-M licence limits what the Storytellers may be used for. Those limits, in its Attachment A, also hold for anyone who uses these copies.
