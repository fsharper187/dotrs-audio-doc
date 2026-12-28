[仕様トップ](../index.md) > [output](./index.md) > BackendCapabilities ｜ [この型のコード例一覧へ](../../examples/output/BackendCapabilities.md)

# BackendCapabilities

現在のビルドターゲットに各ネイティブオーディオ出力バックエンドの実装が組み込まれているかを判定する `const fn` 自由関数群です。

* **定義元：** `dotrs-audio-pal::backend`（`C:\dev\dotrs-audio\crates\dotrs-audio-pal\src\backend.rs`）
* **再エクスポート：** `dotrs_audio::{is_native_output_implemented, is_wasapi_output_implemented, is_pulse_output_implemented, is_alsa_output_implemented}`
* **Feature 条件：** 常時有効
* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）

> [!NOTE]
> これらの関数はビルドターゲットにネイティブ出力実装が組み込まれているかを返す `const fn` であり、実行時にオーディオデーモンや実機デバイスが稼働中であることを保証するものではありません。実機不在の可能性がある環境では `AudioOutputOptions::with_fallback_policy(DeviceFallbackPolicy::FallbackToNull)` と組み合わせて使用します。

---

## 公開関数一覧

| 関数名 | 戻り値 | 判定対象 | コード例 |
| :--- | :--- | :--- | :--- |
| `is_native_output_implemented` | `bool` | Windows または Linux ターゲット（`const fn`） | [例](../../examples/output/BackendCapabilities.md#is_native_output_implemented) |
| `is_wasapi_output_implemented` | `bool` | Windows ターゲット（`const fn`） | [例](../../examples/output/BackendCapabilities.md#is_wasapi_output_implemented) |
| `is_pulse_output_implemented` | `bool` | Linux ターゲット（`const fn`） | [例](../../examples/output/BackendCapabilities.md#is_pulse_output_implemented) |
| `is_alsa_output_implemented` | `bool` | Linux ターゲット（`const fn`） | [例](../../examples/output/BackendCapabilities.md#is_alsa_output_implemented) |

---

## 公開関数詳細

### is_native_output_implemented

```rust
pub const fn is_native_output_implemented() -> bool
```

Windows または Linux ターゲットで `true`、それ以外のターゲットで `false` を返します。

* コード例：[is_native_output_implemented の使用例](../../examples/output/BackendCapabilities.md#is_native_output_implemented)

### is_wasapi_output_implemented

```rust
pub const fn is_wasapi_output_implemented() -> bool
```

Windows ターゲットで `true`、それ以外のターゲットで `false` を返します。

* コード例：[is_wasapi_output_implemented の使用例](../../examples/output/BackendCapabilities.md#is_wasapi_output_implemented)

### is_pulse_output_implemented

```rust
pub const fn is_pulse_output_implemented() -> bool
```

Linux ターゲットで `true`、それ以外のターゲットで `false` を返します。

* コード例：[is_pulse_output_implemented の使用例](../../examples/output/BackendCapabilities.md#is_pulse_output_implemented)

### is_alsa_output_implemented

```rust
pub const fn is_alsa_output_implemented() -> bool
```

Linux ターゲットで `true`、それ以外のターゲットで `false` を返します。

* コード例：[is_alsa_output_implemented の使用例](../../examples/output/BackendCapabilities.md#is_alsa_output_implemented)

---

## 関連項目

* 出力オプション：[AudioOutputOptions](./AudioOutputOptions.md)
* フォールバック方針：[DeviceFallbackPolicy](./types/DeviceFallbackPolicy.md)
* 稼働中バックエンド：[ActiveBackend](./types/ActiveBackend.md)
* Windows バックエンド種別：[WindowsBackend](./types/WindowsBackend.md)
* Linux バックエンド選択方針：[LinuxBackendPolicy](./types/LinuxBackendPolicy.md)
