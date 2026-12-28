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
| g2p_en (English homograph list, voice-over stress) | Apache 2.0 | https://github.com/Kyubyong/g2p |
| ONNX Runtime | MIT | https://github.com/microsoft/onnxruntime |
| kaldi-native-fbank | Apache 2.0 | https://github.com/csukuangfj/kaldi-native-fbank |
| KISS FFT | BSD 3-Clause | https://github.com/mborgerding/kissfft |
| kaldi-decoder | Apache 2.0 | https://github.com/k2-fsa/kaldi-decoder |
| kaldifst | Apache 2.0 | https://github.com/k2-fsa/kaldifst |
| OpenFst | Apache 2.0 | https://github.com/csukuangfj/openfst |
| Eigen | MPL 2.0 | https://gitlab.com/libeigen/eigen |
| simple-sentencepiece | Apache 2.0 | https://github.com/pkufool/simple-sentencepiece |
| JSON for Modern C++ (nlohmann) | MIT | https://github.com/nlohmann/json |
| hclust-cpp (fastcluster) | BSD 2-Clause | https://github.com/csukuangfj/hclust-cpp |
| PortAudio / PortAudioSharp2 | MIT | https://github.com/csukuangfj/PortAudioSharp2 |
| NAudio | MIT | https://github.com/naudio/NAudio |
| AvaloniaEdit | MIT | https://github.com/AvaloniaUI/AvaloniaEdit |
| TextMateSharp (grammars) | MIT | https://github.com/danipen/TextMateSharp |
| Oniguruma | BSD 2-Clause | https://github.com/kkos/oniguruma |
| SharpZipLib | MIT | https://github.com/icsharpcode/SharpZipLib |
| RUAccent Russian stress dictionary (the full dictionary of 3.2 million stressed forms, ё words and homograph lists; re-stored compactly, words unchanged) | MIT | https://huggingface.co/ruaccent/accentuator |
| Microsoft.ML.Tokenizers (SentencePiece) | MIT | https://github.com/dotnet/machinelearning |
| Google.Protobuf | BSD 3-Clause | https://github.com/protocolbuffers/protobuf |
| SharpGLTF | MIT | https://github.com/vpenades/SharpGLTF |
| Fast Quadric Mesh Simplification (algorithm) | MIT | https://github.com/sp4cerat/Fast-Quadric-Mesh-Simplification |
| ZXing.Net | Apache 2.0 | https://github.com/micjahn/ZXing.Net |
| Svg.Skia | MIT | https://github.com/wieslawsoltes/Svg.Skia |
| SVG (Svg.Custom) | MS-PL | https://github.com/svg-net/SVG |
| ExCSS | MIT | https://github.com/TylerBrinks/ExCSS |
| FluentFTP | MIT | https://github.com/robinrodricks/FluentFTP |
| SSH.NET | MIT | https://github.com/sshnet/SSH.NET |
| MailKit / MimeKit | MIT | https://github.com/jstedfast/MailKit |
| BouncyCastle.Cryptography | MIT | https://github.com/bcgit/bc-csharp |
| PdfPig | Apache 2.0 | https://github.com/UglyToad/PdfPig |
| ModelContextProtocol.Core (MCP C# SDK) | Apache-2.0 | https://github.com/modelcontextprotocol/csharp-sdk |
| Microsoft.Extensions.AI.Abstractions | MIT | https://github.com/dotnet/extensions |

Inside the «Download video» plugin (`plugins\download\helpers`): yt-dlp, built by us from its published sources
(release 2026.12.12, unchanged except that self-update is switched off). It is a separate program; the parts below are
packed inside it. Its sources, our patch and the build script are kept with the program's sources.

| Part | Licence | Project page |
|---|---|---|
| yt-dlp (our build from its sources) | Unlicense | https://github.com/yt-dlp/yt-dlp |
| Python (inside yt-dlp) | PSF License 2.0 | https://www.python.org/ |
| PyInstaller bootloader (inside yt-dlp) | GPL 2.0 with the bootloader exception | https://github.com/pyinstaller/pyinstaller |
| mutagen (inside yt-dlp) | GPL 2.0+ | https://github.com/quodlibet/mutagen |
| requests, urllib3, certifi, idna, charset-normalizer (inside yt-dlp) | Apache 2.0 / MIT / MPL 2.0 / BSD 3-Clause / MIT | https://github.com/psf/requests |
| Brotli, pycryptodomex, websockets, yt-dlp-ejs (inside yt-dlp) | MIT / BSD 2-Clause / BSD 3-Clause / Unlicense | https://github.com/yt-dlp/ejs |

Inside the «Archives» plugin (`plugins\archive\helpers`): 7-Zip 26.06 (the console program `7zz`), built by us,
unchanged, from its published sources (https://github.com/ip7z/7zip, copyright (c) 1999-2026 Igor Pavlov). It is a
separate program; its sources and the build script are kept with the program's sources, and its full licence text
is in those sources (`DOC/License.txt`, `DOC/unRarLicense.txt`, `DOC/copying.txt`).

| Part | Licence | Project page |
|---|---|---|
| 7-Zip (most of the code) | GNU LGPL 2.1 or later | https://www.7-zip.org/ |
| RAR decompression code (in 7-Zip) | GNU LGPL 2.1 or later with the unRAR restriction: the code may not be used to re-create the RAR compression algorithm. This program only unpacks RAR archives and never makes them | https://www.7-zip.org/license.txt |
| Zstandard decoder, LZFSE decoder (in 7-Zip) | BSD 3-Clause | https://github.com/facebook/zstd, https://github.com/lzfse/lzfse |
| XXH64 (in 7-Zip) | BSD 2-Clause | https://github.com/Cyan4973/xxHash |

Only in the program's sources, not in the program: four small RAR test files of libarchive
(`source/modules/Archive/tests/fixtures`), BSD 2-Clause, copyright (c) libarchive authors, https://github.com/libarchive/libarchive.

Used when present (not inside this build; the installer will bring an LGPL build):

| Part | Licence | Project page |
|---|---|---|
| FFmpeg (LGPL build) | LGPL 2.1+ | https://ffmpeg.org/legal.html |
| LAME, Opus, libvpx (inside the macOS FFmpeg build) | LGPL 2.0+ / BSD 3-Clause / BSD 3-Clause | https://lame.sourceforge.io, https://opus-codec.org, https://chromium.googlesource.com/webm/libvpx |
| DirectML (Microsoft) | Microsoft DirectML licence | https://www.nuget.org/packages/Microsoft.AI.DirectML |
| Visual C++ runtime 14.44 (Microsoft, Windows: vcruntime140*.dll, msvcp140*.dll, concrt140.dll in app\) | Microsoft Visual Studio licence, Distributable Code | https://learn.microsoft.com/cpp/windows/redistributing-visual-cpp-files |

The sherpa-onnx library (`sherpa-onnx-c-api.dll`) is our own build of sherpa-onnx 1.12.40 with DirectML from the
sources kept in the project (`third-party/sherpa-onnx`: sources, pinned archives of the parts above, our patches,
review); the parts from kaldi-native-fbank to hclust-cpp are compiled into it. `onnxruntime.dll` is Microsoft's ONNX
Runtime 1.24.4 DirectML build (Microsoft.ML.OnnxRuntime.DirectML), unchanged.

On Linux x64 the sound library `libportaudio.so` is our own build of PortAudio 19.7.0 (ALSA only, without JACK) from
the sources kept in the project (`third-party/portaudio`). PortAudio licence (MIT-style):

    PortAudio Portable Real-Time Audio Library. Copyright (c) 1999-2006 Ross Bencina and Phil Burk.
    Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated
    documentation files (the "Software"), to deal in the Software without restriction, including without limitation
    the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to
    permit persons to whom the Software is furnished to do so, subject to the following conditions:
    The above copyright notice and this permission notice shall be included in all copies or substantial portions of
    the Software.
    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
    WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
    COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
    OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

DirectML 1.15.4 (Microsoft.AI.DirectML) is used by the chroma key and speech recognition on the graphics card. The installer puts it into
`redist\directml` only when the DirectML of Windows is older (Windows 10, early Windows 11); the program otherwise
takes it from nuget.org itself. It is Microsoft's file, unchanged; its licence (`LICENSE.txt`) and
`ThirdPartyNotices.txt` lie next to it.

A model that ships with the program (`app\models\safety\nsfw-384.onnx`). Changed by us: the larger weight tensors (outside blocks 0 and 2) are stored in float16 and turned back into float32 before use; the computation is the same:

| Part | Licence | Project page |
|---|---|---|
| Marqo nsfw-image-detection-384 (Marqo), ONNX export by ICIJ | Apache 2.0 | https://huggingface.co/Marqo/nsfw-image-detection-384 |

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
| YuNet face detection model (OpenCV Zoo) | MIT | https://huggingface.co/opencv/face_detection_yunet |
| MODNet portrait matting (ONNX export by Xenova) | Apache 2.0 | https://github.com/ZHKKKe/MODNet |
| SAM 2.1 hiera tiny (Meta AI), ONNX export by onnx-community | Apache 2.0 | https://github.com/facebookresearch/sam2 |
| TransNetV2 shot boundary detection (Souček, Lokoč), ONNX export by elya5 | MIT | https://github.com/soCzech/TransNetV2 |
| RIFE 4.25 lite frame interpolation (hzwer, Practical-RIFE), ONNX export by t9749 | MIT | https://github.com/hzwer/Practical-RIFE |
| Beat This! beat tracking, final0 (CP JKU), ONNX export by musetric | MIT | https://github.com/CPJKU/beat_this |
| PP-OCRv5 mobile text detection (PaddlePaddle), ONNX | Apache 2.0 | https://huggingface.co/PaddlePaddle/PP-OCRv5_mobile_det_onnx |
| PP-OCRv5 recognition, East Slavic and Latin (PaddlePaddle), ONNX export by monkt | Apache 2.0 | https://github.com/PaddlePaddle/PaddleOCR |
| BiRefNet lite (ZhengPeng7), ONNX export by onnx-community | MIT | https://github.com/ZhengPeng7/BiRefNet |
| ormbg (schirrmacher), ONNX export by onnx-community | Apache 2.0 | https://huggingface.co/schirrmacher/ormbg |
| LaMa big-lama (advimman), ONNX export by Carve | Apache 2.0 | https://github.com/advimman/lama |
| MI-GAN 512 Places2 (Picsart AI Research) | MIT | https://github.com/Picsart-AI-Research/MI-GAN |
| Real-ESRGAN animevideov3 (Xintao Wang) | BSD 3-Clause | https://github.com/xinntao/Real-ESRGAN |
| Real-ESRGAN general-x4v3 and general-wdn-x4v3 (Xintao Wang), video restore | BSD 3-Clause | https://github.com/xinntao/Real-ESRGAN |
| 1x BleedOut Compact (Zarxrax), video restore | WTFPL | https://openmodeldb.info/models/1x-BleedOut-Compact |
| Real-ESRGAN x2plus, RRDBNet (Xintao Wang), video restore | BSD 3-Clause | https://github.com/xinntao/Real-ESRGAN |
| GFPGAN v1.4 weights (TencentARC), video restore faces; the network is rebuilt from the weights, no GFPGAN code is used | Apache 2.0 | https://github.com/TencentARC/GFPGAN |
| Swin2SR lightweight ×2 (mv-lab), ONNX export by Xenova | Apache 2.0 | https://github.com/mv-lab/swin2sr |
| Depth Anything V2 Small, ONNX export by onnx-community | Apache 2.0 | https://github.com/DepthAnything/Depth-Anything-V2 |
| Supertonic 3 voices (Supertone Inc.), int8 export by sherpa-onnx | OpenRAIL-M (model) / MIT (code) | https://huggingface.co/Supertone/supertonic-3 |
| multilingual-e5-small (intfloat), int8 ONNX | MIT | https://huggingface.co/intfloat/multilingual-e5-small |
| SigLIP 2 base patch16-224 (Google), fp16 ONNX export by onnx-community | Apache 2.0 | https://huggingface.co/google/siglip2-base-patch16-224 |
| SFace face recognition 2021dec (OpenCV Zoo) | Apache 2.0 | https://huggingface.co/opencv/face_recognition_sface |
| Silero VAD (voice finder) | MIT | https://github.com/snakers4/silero-vad |
| GTCRN noise remover, ONNX export by sherpa-onnx | MIT | https://github.com/Xiaobin-Rong/gtcrn |
| DPDFNet-2 48 kHz noise remover (Ceva), ONNX export by sherpa-onnx | Apache 2.0 | https://github.com/ceva-ip/DPDFNet |
| punct_cap_seg_47_language (punctuation and capitals) | Apache 2.0 | https://huggingface.co/1-800-BAD-CODE/punct_cap_seg_47_language |
| Vosk-TTS ru 0.9 multi voices (Alpha Cephei), inference ported from alphacep/vosk-tts; includes ruBert-base (SberDevices, Apache 2.0) | Apache 2.0 | https://github.com/alphacep/vosk-tts |
| UVR MDX-Net Voc_FT voice separation (Ultimate Vocal Remover), ONNX export by sherpa-onnx | MIT, credit to UVR | https://github.com/Anjok07/ultimatevocalremovergui |

Opus-MT models are by the Language Technology Research Group at the University of Helsinki (CC BY 4.0: attribution
required, shown here and in the program). Parakeet TDT 0.6B v3 is by NVIDIA (CC BY 4.0: attribution required, shown
here); its ONNX export is by the sherpa-onnx project (Apache 2.0).

The Supertonic 3 voices are under the BigScience OpenRAIL-M licence: they may be used for any purpose except the use
restrictions of its Attachment A, which the program shows once before the first use and in the F1 help of «Voice-over»;
whoever passes the generated sound on for further use must pass these restrictions on too.

The UVR MDX-Net Voc_FT model was trained by the Ultimate Vocal Remover (UVR) core developers (Anjok07 and the UVR team;
Voc_FT by Kimberley Jensen; the MDX-Net architecture by KUIELab). The UVR authors ask applications that use their models
to honour the MIT licence by crediting UVR and its developers: credit is given here and on the «Isolate voice» page.
