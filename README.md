# vyny-voice-assets

VyNy（通知読み上げアプリ・[NainJp](https://github.com/NainJp)）が、日本語AI音声「**VOICEVOX:ずんだもん**」をオンデバイスで提供するために実行時ダウンロードする**補助ファイルの配布ミラー**です。

各ファイルは下記の公式配布元のものを**そのまま再配布**しています（改変なし・SHA-256 で同一性を担保）。

## なぜミラーするか
従来は補助ファイルを別々の配布元（SourceForge / GitHub **Releases**）から取得していましたが、GitHub **Releases** のダウンロード経路（302リダイレクト→署名付き期限URL→別CDNエッジ）が一部端末・ネットワークで失敗し、音声のダウンロードが完了しない事象が確認されました。これらを**単一の安定経路（`raw.githubusercontent.com`）**へ集約し、信頼性を上げます。

## 収録ファイルと出所（SHA-256）

| ファイル | 出所（公式） | ライセンス | SHA-256 |
|---|---|---|---|
| `voicevox/open_jtalk_dic_utf_8-1.11.tar.gz` | [Open JTalk](https://open-jtalk.sourceforge.net/) (SourceForge) | Modified BSD | `33e9cd251bc41aa2bd7ca36f57abbf61eae3543ca25ca892ae345e394cb10549` |
| `voicevox/voicevox_onnxruntime-android-arm64-1.17.3.tgz` | [VOICEVOX/onnxruntime-builder](https://github.com/VOICEVOX/onnxruntime-builder) releases | MIT | `516a992cec029d4414260b602f38f388423517221ad5f81f0e1da4ada7104c60` |

## ずんだもん音響モデル（`0.vvm`）は本リポに含めません
音声モデル本体（`0.vvm`）は、配布元である [VOICEVOX/voicevox_vvm](https://github.com/VOICEVOX/voicevox_vvm)（`raw.githubusercontent.com`）から**直接**取得します（再ホストしません）。VOICEVOX の配布方針を尊重するためです。生成音声の利用には「**VOICEVOX:ずんだもん**」のクレジットが必要です。

## クレジット・ライセンス
- **音声: VOICEVOX:ずんだもん** — クレジット必須。規約: <https://github.com/VOICEVOX/voicevox_vvm>
- **Open JTalk 辞書** — Modified BSD（3-clause）。[`LICENSES/OpenJTalk-COPYING.txt`](LICENSES/OpenJTalk-COPYING.txt)（NAIST / UniDic Consortium / Nagoya Institute of Technology）
- **ONNX Runtime（VOICEVOX ビルド）** — MIT。[`LICENSES/ONNXRuntime-LICENSE.txt`](LICENSES/ONNXRuntime-LICENSE.txt) ＋ [third-party-notices](LICENSES/ONNXRuntime-third-party-notices.html)（Copyright (c) Microsoft Corporation ほか）

各ファイルは原本のまま（無改変）で収録しています。
