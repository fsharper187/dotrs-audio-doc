[仕様トップ](../../index.md) > [output](../index.md) > StreamState ｜ [この型のコード例一覧へ](../../../examples/output/types/StreamState.md)

# StreamState

オーディオ出力ストリームのライフサイクル状態を表す列挙体です。

* **定義元：** `dotrs-audio::stream::StreamState`（`C:\dev\dotrs-audio\crates\dotrs-audio\src\stream.rs`）
* **再エクスポート：** `dotrs_audio::StreamState`、`dotrs_audio::stream::StreamState`
* **Feature 条件：** 常時有効
* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）
* **コード例：** [StreamState の使用例](../../../examples/output/types/StreamState.md#basic_usage)

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum StreamState {
    Running,
    Paused,
    Reconnecting,
    Disconnected,
    Closed,
}

impl StreamState {
    #[allow(non_upper_case_globals)]
    pub const Playing: Self = Self::Running;
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

---

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `Running` | 再生・送出中の通常稼働状態です。 |
| `Paused` | `pause()` により一時停止中の状態です。書き込みは可能ですが、`pump_device_frames()` は `Ok(0)` を返します。 |
| `Reconnecting` | デバイス切断後に自動再接続を試行している状態です。書き込みは可能ですが、`pump_device_frames()` は `Ok(0)` を返します。 |
| `Disconnected` | 再接続無効または試行回数枯渇により切断確定した状態です。入出力操作は `AudioErrorKind::StreamDisconnected` を返します。 |
| `Closed` | `close()` またはドロップにより閉じられた終端状態です。入出力操作は `AudioErrorKind::StreamClosed` を返します。 |

---

## 公開関連定数

### Playing

```rust
#[allow(non_upper_case_globals)]
pub const Playing: Self = Self::Running;
```

`StreamState::Running` と完全に同一値の別名定数です。`match` パターンおよび等価比較（`==`）のどちらにおいても `StreamState::Running` と等価に扱われます。

---

## 関連項目

* 出力ストリーム：[AudioOutputStream::state](../AudioOutputStream.md#state)
* 再接続ポリシー：[ReconnectPolicy](../../device/ReconnectPolicy.md)
* フォールバック方針：[DeviceFallbackPolicy](./DeviceFallbackPolicy.md)
