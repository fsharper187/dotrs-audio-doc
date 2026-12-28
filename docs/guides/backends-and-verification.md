[仕様トップ](../index.md) > ガイド > OS バックエンドと 3 環境実機検証

# OS バックエンドと 3 環境実機検証

`dotrs-audio` は外部のオーディオ系 C ライブラリを一切リンクせずに、Windows と Linux のネイティブ音声バックエンドを `dotrs-audio-pal` 内部へ隔離して実装しています。本ガイドでは、各 OS バックエンドの構成、2 層オプション解決規則、および 3 環境実機検証・非リンク監査の内容を解説します。

---

## 1. OS 別ネイティブバックエンド一覧

各バックエンドのコンパイル時実装有無は [`BackendCapabilities`](../output/BackendCapabilities.md)（`is_wasapi_output_implemented`, `is_pulse_output_implemented`, `is_alsa_output_implemented`, `is_native_output_implemented`）で、実行時に実際に選ばれたバックエンドは [`ActiveBackend`](../output/types/ActiveBackend.md) で確認できます。

| OS | `ActiveBackend` | 通信・実装方式 | 動的ライブラリリンク | 主な対応機能 |
| :--- | :--- | :--- | :--- | :--- |
| Windows | `Wasapi` | COM vtable 直呼び（`IMMDeviceEnumerator`, `IAudioClient`, `IAudioRenderClient`, `IAudioCaptureClient`） | `KERNEL32.dll` と `ole32.dll` のみ | Shared / Exclusive 再生、Mic / Loopback 録音、デバイス列挙 |
| Linux | `PulseSocket` | PulseAudio Native Protocol v16 を `AF_UNIX` ソケット直結実装（`pstream` / `tagstruct`） | なし（`-lpulse` 非リンク） | 再生・録音、`.monitor` ループバック解決、WSLg 対応、デバイス列挙 |
| Linux | `AlsaLib`（Tier 1） | 実行時 `dlopen("libasound.so.2")` / `dlsym` | コンパイル時なし（`-lasound` 非リンク） | 再生・録音、`snd_device_name_hint` によるデバイス列挙 |
| Linux | `AlsaIoctl`（Tier 2） | `/dev/snd/pcmC*D*{p,c}` へのカーネル UAPI `ioctl` 直接操作 | なし（標準 libc のみ） | 再生・録音、`/proc/asound/pcm` 列挙、`snd-aloop` 判定 |
| 全 OS | `Memory` / `Null` | [`VirtualDeviceBus`](../device/VirtualDeviceBus.md) および無音シンク | なし | ヘッドレス CI テスト、仮想ループバック、不在時フォールバック |

### 1.1 Windows WASAPI 固有挙動

* **共有 / 排他モード（[`ShareMode`](../output/types/ShareMode.md)）：** `ShareMode::Exclusive` で `AUDCLNT_E_BUFFER_SIZE_NOT_ALIGNED`（`0x88890019`）が発生した場合、戻り値のバッファフレーム数から 100 ns 単位の周期を再計算して再整列・再初期化を試行します。
* **排他モード自動退避：** `WindowsOutputOptions::with_exclusive_fallback_to_shared(true)` により、排他モード不可環境で自動的に `ShareMode::Shared` へ退避できます。
* **録音：** 通常のマイク入力に加え、`AUDCLNT_STREAMFLAGS_LOOPBACK` によるシステム音声ループバック録音に対応しています。

### 1.2 Linux PulseAudio v16 `AF_UNIX` 直結

* LGPL の `libpulse` に依存せず、`MSG_NOSIGNAL` / `SCM_CREDENTIALS` 付きの `AF_UNIX` ソケット経由でネイティブプロトコル v16 の認証・ストリーム作成・再生・録音・デバイス列挙（`OpGetSinkInfoList` / `OpGetSourceInfoList`）を行います。
* ループバック録音時は `OpGetServerInfo` から既定シンクの `.monitor` ソースを解決します。WSLg 環境の PulseAudio ソケットもそのまま利用できます。

### 1.3 Linux ALSA 2 段バックエンド

* **Tier 1（`AlsaLib`）：** 実行環境に `libasound.so.2` が存在すれば `dlopen` で動的ロードして利用します。コンパイル時の `-lasound` リンクは一切ありません。
* **Tier 2（`AlsaIoctl`）：** `libasound.so.2` 非搭載環境（Alpine 最小構成やコンテナなど）では `/dev/snd/pcmC*D*{p,c}` を直接 `ioctl` 操作する経路へ自動切替します。ループバック録音時は `/sys/class/sound/card*/id`（および `/proc/asound/cards`）から `snd-aloop` を検査し、物理マイク誤オープンを防止します。

---

## 2. 2 層オプション解決と `LinuxBackendPolicy`

[`AudioOutputOptions`](../output/AudioOutputOptions.md) および [`AudioCaptureOptions`](../capture/AudioCaptureOptions.md) は、全 OS 共通層と OS 固有層（`Windows*Options` / `Linux*Options`）の 2 層構造になっており、全 OS で常時コンパイル可能です。

| 解決項目 | 優先順位 |
| :--- | :--- |
| Windows 駆動モード | `windows.drive_mode_override` → 共通 `drive_mode` |
| Linux 駆動モード | `linux.drive_mode_override` → 共通 `drive_mode` |
| Windows 共有/排他モード | `windows.share_mode`（既定 `ShareMode::Shared`） |
| Linux バックエンド試行順 | `linux.backend_policy`（[`LinuxBackendPolicy`](../output/types/LinuxBackendPolicy.md) の 4 モード） |

### `LinuxBackendPolicy` の 4 モード

* `PulseThenAlsa`：PulseAudio `AF_UNIX` を優先し、利用不可なら ALSA（`AlsaLib` → `AlsaIoctl`）を試行します。
* `AlsaThenPulse`：ALSA（`AlsaLib` → `AlsaIoctl`）を優先し、利用不可なら PulseAudio `AF_UNIX` を試行します。
* `PulseSocketOnly`：PulseAudio `AF_UNIX` のみを試行します。
* `AlsaOnly`：ALSA（`AlsaLib` → `AlsaIoctl`）のみを試行します。

```rust
use dotrs_audio::{
    AudioOutputOptions, DriveMode, LinuxBackendPolicy, LinuxOutputOptions, OutputTarget,
    ShareMode, WindowsOutputOptions,
};

pub fn build_portable_options() -> AudioOutputOptions {
    let win = WindowsOutputOptions::new()
        .with_share_mode(ShareMode::Shared)
        .with_exclusive_fallback_to_shared(true);
    let linux = LinuxOutputOptions::new()
        .with_backend(LinuxBackendPolicy::PulseThenAlsa)
        .with_drive_mode_override(DriveMode::Polling);

    AudioOutputOptions::new()
        .with_sample_rate(48_000)
        .with_channels(2)
        .with_target(OutputTarget::Hardware)
        .with_windows(win)
        .with_linux(linux)
}
```

---

## 3. 3 環境実機検証と 3 フェーズ計測（`cargo test-all`）

`dotrs-audio` のテストランナー（`tests/runner`）は、以下 3 環境すべてに対して自動ビルド・実機テスト・ソース監査・非リンク監査を実行します。

* **Windows MSVC：** `x86_64-pc-windows-msvc`
* **WSL Debian (`glibc`)：** `dotrs-debian`（`x86_64-unknown-linux-gnu`）
* **WSL Alpine (`musl`)：** `dotrs-alpine`（`x86_64-unknown-linux-musl`）

### 3.1 3 フェーズ秒数計測と Phase 1 ゲート

| フェーズ | 計測対象 | ゲート基準 |
| :--- | :--- | :--- |
| **Phase 1** | ライブラリ全 5 クレート ＋ `dotrs-audio-link-probe`（`--lib`） | **上限 `<= 5.000` 秒**（超過は即 FAIL） |
| **Phase 2** | `dotrs-audio-test-suite` バイナリビルド | 警告ゼロ（`-D warnings`）・別枠記録 |
| **Phase 3** | `dotrs-audio-test-suite` 実機実行 | 全項目 `PASS:`（`FAIL:` 0 件） |

### 3.2 禁止 8 ライブラリ非リンク監査と許可ホワイトリスト

`tests/runner` は、`link-probe` が生成した共有ライブラリ（Windows `dotrs_audio_link_probe.dll` を `llvm-readobj --coff-imports` で解析、Linux `libdotrs_audio_link_probe.so` を `readelf -d` で解析）に対し、以下を厳密に監査します。

* **禁止 8 ライブラリ（混入 0 件必須）：** `ws2_32`, `secur32`, `crypt32`, `ncrypt`, `libssl`, `libcrypto`, `libpulse`, `libasound`
* **許可動的インポート最小ホワイトリスト：**
  * **Windows MSVC：** `KERNEL32.dll` および `ole32.dll`（WASAPI COM 用・DCE 除去されていないことも検査）のみ
  * **WSL Debian (`glibc`)：** `libc.so.6` のみ
  * **WSL Alpine (`musl`)：** `libc.musl-*` のみ

デバイス列挙や再生・録音・自動再接続を実環境で検証する際は、[`DeviceEnumeration`](../device/DeviceEnumeration.md) および [`VirtualDeviceBus`](../device/VirtualDeviceBus.md) もあわせて参照してください。
