# HANDOFF — F2_InputTap_vst3

このリポジトリで作業を引き継ぐためのメモです。最終更新: 2026-12-11 / 現行バージョン: v1.1.0

## 1. これは何か

入力デバイス（USBマイク、Webカメラのマイク、別のオーディオインターフェースなど）の音を、
そのままプラグインの出力に流す **Windows用VST3エフェクト**。

- DAWのオーディオデバイスとは別に、プラグイン自身が **WASAPI共有モード** で入力デバイスを開く
- 同じプロジェクトで複数インスタンスを同時に使える
- 入力デバイスとDAWのクロックのずれ・サンプルレート差はリサンプリングで吸収する
- 想定環境: Windows 11 + FL Studio（他のVST3対応DAWでも動く想定）

## 2. 名前の対応（ここが一番まぎらわしい）

| 用途 | 名前 | 設定場所 |
|---|---|---|
| GitHubリポジトリ | `pinpinpudding/F2_InputTap_vst3` | GitHub側 |
| DAWでの表示名 / 画面タイトル | `F2_InputTap_vst3` | `CMakeLists.txt` の `PLUGIN_NAME`、`PluginProcessor.h` の `getName()`、`PluginEditor.cpp` の `drawText` |
| .vst3 のファイル名 | `F2_InputTap.vst3` | `CMakeLists.txt` の `PRODUCT_NAME` |
| CMakeのプロジェクト/ターゲット名 | `F2_InputTap` | `CMakeLists.txt`（ビルド出力は `build/F2_InputTap_artefacts/`） |
| 配布zip | `F2_InputTap_vst3-v1.1.0-Windows-x64.zip` | `.github/workflows/build-windows.yml` |
| 同梱の説明書 | `readme.txt` | `dist/readme.txt` |

**変えてはいけないもの**（変えると既存のFL Studioプロジェクトでプラグインや設定が読めなくなる）

- `PLUGIN_MANUFACTURER_CODE Itap` / `PLUGIN_CODE Itp1`
- `PluginProcessor.cpp` の `params (*this, nullptr, "InputTap", ...)` の `"InputTap"`（保存データのID）
- パラメータID: `gain` / `latency` / `pan` / `passthrough` / `mute`

名前を変えるときは、表示名3か所・workflow・`dist/readme.txt`・`dist/release-notes.md`・`README.md` をまとめて直す。
過去に名前は InputTap → F2_InputTap → F2_Input_Tap → F2_InputTap → 現在の形、と何度か変わっている。

## 3. ファイル構成

```
CMakeLists.txt                  JUCE 8.0.9 を FetchContent で取得（-DJUCE_DIR=... でローカル指定も可）
Source/InputHub.h/.cpp          入力デバイス管理。プロセス内で共有し、同じデバイスは1回だけ開いて参照カウントで配る
Source/PluginProcessor.h/.cpp   FIFO読み出し、Lagrange補間でのリサンプリング、クロックずれ補正、Gain/Pan
Source/PluginEditor.h/.cpp      画面（480x320）
dist/readme.txt                 配布用説明書（ユーザーが書いた文面。勝手に書き換えない）
dist/release-notes.md           Releasesページの説明文
README.md                       リポジトリのトップページ（readme.txtの内容＋開発者向け）
.github/workflows/build-windows.yml  Windowsビルド＋Releases自動更新
```

## 4. 仕組みのポイント

- **InputHub**（`juce::SharedResourcePointer` でプロセス内シングルトン）
  - Windowsでは `createAudioIODeviceType_WASAPI(WASAPIDeviceMode::shared)`
  - デバイス名ごとに `InputDeviceStream` を1つだけ開き、各インスタンスの `InputSubscriber` に配る
  - デバイスのサンプルレートは 48k → 44.1k → 先頭 の順で選ぶ。入力は最大2ch（モノは両chに複製）
- **InputSubscriber**: インスタンスごとのロックフリーFIFO（`AbstractFifo`、2ch × 65536サンプル）
- **processBlock**
  - FIFOが目標量（Buffer設定値。ただし最低でも「1ブロック分＋15ms」）に達するまで無音で待つ（priming）
  - FIFO量を平滑化し、目標との差で再生比率を最大±0.5%補正 → クロックずれを吸収
  - 足りなくなったら Underruns を数えて priming に戻る。たまり過ぎたら目標まで捨てる
  - Gain・Panは `SmoothedValue` で左右別々にかける。Panはバランス方式（Cで左右とも等倍）。Panは入力デバイスの音にだけ効く
  - Pass through オン: トラック入力に加算 / オフ: 入力デバイスの音のみ
- **デバイスの選択** はメッセージスレッドで行う。`setStateInformation` からは `AsyncUpdater` 経由で開く
- ASIOは無効（`JUCE_ASIO=0`）。DAWがASIOを掴んでいると排他になるため

## 5. パラメータ

| ID | 名前 | 範囲 | 初期値 |
|---|---|---|---|
| gain | Gain | -60 〜 +24 dB | 0 dB |
| latency | Buffer | 3 〜 200 ms | 20 ms |
| pan | Pan | -100(L) 〜 +100(R)、表示は `25L` / `C` / `40R` | C |
| passthrough | Pass Through Track Input | bool | オン |
| mute | Mute Device | bool | オフ |

Gain・Buffer・Pan の右に Reset ボタンがあり、押すとその項目が初期値に戻る（ホストにも通知）。
選んだデバイス名は state の `device` プロパティに保存される。

## 6. ビルドと配布

- **mainにpushすると GitHub Actions（windows-latest）が自動でビルド**し、
  `v1.1.0` のReleaseのzipを差し替え、タイトル・説明文を更新し、それ以外の古いzipを削除する。
- ダウンロードURL:
  https://github.com/pinpinpudding/F2_InputTap_vst3/releases/download/v1.1.0/F2_InputTap_vst3-v1.1.0-Windows-x64.zip
- zipの中身: `F2_InputTap.vst3` と `readme.txt`（CIがCRLF＋UTF-8 BOMに変換してメモ帳で文字化けしないようにしている）
- バージョンを上げるときは `CMakeLists.txt` の `VERSION` と、workflow内の `v1.1.0`（artifact名と `$tag`）、
  `dist/readme.txt` の見出しをそろえて変える。タグを変えると新しいReleaseが作られる。
- ローカル（Windows）: Visual Studio 2022 ＋ CMake 3.22以上で
  `cmake -B build -A x64` → `cmake --build build --config Release`
- Linuxでもビルドは通る（コンパイル確認用）。`libasound2-dev libfreetype-dev libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxext-dev libfontconfig1-dev` が必要。
- **Releasesの編集・リポジトリ設定（名前、説明）の変更は、Claudeのセッションからは権限で拒否される**。
  Releasesの操作はworkflow経由で行い、リポジトリ設定はユーザーに手で変えてもらう。

## 7. 検証状況

- 確認済み: Linuxでのビルド、Windows版のCIビルド、ヘッドレスのシミュレーション
  （ホストのブロック 64〜2048、44.1k/48k、クロックずれ ±0.1% を各120秒 → 音切れゼロ。Panの左右比も確認）
- **未確認**: Windows実機・FL Studio上でのWASAPIデバイスオープンと実際の音出し。ユーザーからの不具合報告はまだない。

## 8. 未対応・今後の候補

- リポジトリの「About」の説明欄は未設定の可能性あり（ユーザーに手動設定を依頼済み。案:
  「入力デバイス直結VST3プラグイン（Windows 64bit）。マイクなどの入力デバイスの音をそのままプラグインの出力に流します。」）
- FL Studioの Smart disable がオンだと止まる件は、readme で案内しているだけ（コードでの対策はなし）
- 入力チャンネルの選択（3ch目以降）は未対応。常に先頭2ch
- これ以外の機能追加の要望は今のところなし

## 9. ユーザーとのやりとりのメモ

- ユーザーは日本語。配布物の文面（`dist/readme.txt`）はユーザー自身が書いたものなので、変えるときは確認してから。
- コミットの author は `pinpinpudding` で揃えている。
