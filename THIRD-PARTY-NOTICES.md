# Third-party notices — CodeRick Studio

CodeRick Studio uses the open-source parts listed below. Each part keeps its own licence; the full licence texts
are on the project pages given here. The same list is shown in the program under **About → Licences**.

Parts shipped with the program (inside the `app` folder):

| Part | Licence | Project page |
|---|---|---|
| .NET | MIT | https://github.com/dotnet/runtime |
| Avalonia UI | MIT | https://github.com/AvaloniaUI/Avalonia |
| SkiaSharp (Skia, libwebp) | MIT / BSD 3-Clause | https://github.com/mono/SkiaSharp |
| Inter font | SIL OFL 1.1 | https://github.com/rsms/inter |
| sherpa-onnx | Apache 2.0 | https://github.com/k2-fsa/sherpa-onnx |
| OpenCC (traditional to simplified Chinese table) | Apache 2.0 | https://github.com/BYVoid/OpenCC |
| ONNX Runtime | MIT | https://github.com/microsoft/onnxruntime |
| PortAudio / PortAudioSharp2 | MIT | https://github.com/csukuangfj/PortAudioSharp2 |
| NAudio | MIT | https://github.com/naudio/NAudio |
| AvaloniaEdit | MIT | https://github.com/AvaloniaUI/AvaloniaEdit |
| TextMateSharp (grammars) | MIT | https://github.com/danipen/TextMateSharp |
| Oniguruma | BSD 2-Clause | https://github.com/kkos/oniguruma |
| SharpZipLib | MIT | https://github.com/icsharpcode/SharpZipLib |
| Microsoft.ML.Tokenizers (SentencePiece) | MIT | https://github.com/dotnet/machinelearning |
| Google.Protobuf | BSD 3-Clause | https://github.com/protocolbuffers/protobuf |
| SharpGLTF | MIT | https://github.com/vpenades/SharpGLTF |
| Fast Quadric Mesh Simplification (algorithm) | MIT | https://github.com/sp4cerat/Fast-Quadric-Mesh-Simplification |
| ZXing.Net | Apache 2.0 | https://github.com/micjahn/ZXing.Net |
| Svg.Skia | MIT | https://github.com/wieslawsoltes/Svg.Skia |
| SVG (Svg.Custom) | MS-PL | https://github.com/svg-net/SVG |
| ExCSS | MIT | https://github.com/TylerBrinks/ExCSS |

Used when present (not inside this build; the installer will bring an LGPL build):

| Part | Licence | Project page |
|---|---|---|
| FFmpeg (LGPL build) | LGPL 2.1+ | https://ffmpeg.org/legal.html |

Models the program downloads on first use (stored in the user data folder, not in the program folder):

| Part | Licence | Project page |
|---|---|---|
| Vosk small Russian (zipformer) | Apache 2.0 | https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models |
| GigaAM v3 | MIT | https://github.com/salute-developers/GigaAM |
| Whisper speech models (OpenAI) | MIT | https://github.com/openai/whisper |
| Parakeet TDT 0.6B v3 (NVIDIA), speech, European languages | CC BY 4.0 | https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3 |
| pyannote segmentation 3.0 | MIT | https://github.com/pyannote/pyannote-audio |
| 3D-Speaker CAM++ | Apache 2.0 | https://github.com/modelscope/3D-Speaker |
| Opus-MT translation models (Helsinki-NLP) | CC BY 4.0 / Apache 2.0 | https://github.com/Helsinki-NLP/Opus-MT |
| Opus-MT ONNX export (Xenova) | CC BY 4.0 / Apache 2.0 | https://huggingface.co/Xenova/opus-mt-en-ru |
| M2M100 418M translation model (Meta AI), ONNX export by Xenova | MIT | https://huggingface.co/Xenova/m2m100_418M |

Opus-MT models are by the Language Technology Research Group at the University of Helsinki (CC BY 4.0: attribution
required, shown here and in the program). Parakeet TDT 0.6B v3 is by NVIDIA (CC BY 4.0: attribution required, shown
here); its ONNX export is by the sherpa-onnx project (Apache 2.0).
