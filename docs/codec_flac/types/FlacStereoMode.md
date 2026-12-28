[仕様トップ](../../index.md) > [codec_flac](../index.md) > FlacStereoMode ｜ [この型のコード例一覧へ](../../../examples/codec_flac/types/FlacStereoMode.md)

# FlacStereoMode

2ch ステレオ相関除去モードを指定する `FlacStereoMode` と、RFC 9639 フレームヘッダのチャンネル割当を表す `FlacChannelAssignment`（計 2 型）です。

* **所属クレート：** `dotrs_audio_codec`
* **Feature 条件：** `#[cfg(feature = "flac")]`
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## `FlacStereoMode`

* **定義：** `dotrs_audio_codec::flac::options::FlacStereoMode`（再エクスポート：`dotrs_audio_codec::FlacStereoMode`）
* **実装トレイト：** `Clone`, `Copy`, `Debug`, `Default`（`Adaptive`）, `Eq`, `PartialEq`

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum FlacStereoMode {
    #[default]
    Adaptive,
    Independent,
    LeftSide,
    MidSide,
    SideRight,
}
```

| バリアント | 説明 |
| :--- | :--- |
| `Adaptive`（既定） | フレームごとに 4 方式すべての最小ビット長を自動選択 |
| `Independent` | L/R 独立符号化 |
| `LeftSide` | `L`, `L - R` 符号化を強制 |
| `MidSide` | `(L + R) >> 1`, `L - R` 符号化を強制 |
| `SideRight` | `L - R`, `R` 符号化を強制 |

※`FlacStereoMode` は純粋列挙型のため、コード例は [basic_usage](../../../examples/codec_flac/types/FlacStereoMode.md#basic_usage) に掲載しています。

---

## `FlacChannelAssignment`

* **定義：** `dotrs_audio_codec::flac::frame::FlacChannelAssignment`（再エクスポート：`dotrs_audio_codec::FlacChannelAssignment`）
* **実装トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum FlacChannelAssignment {
    Independent(u8),
    LeftSide,
    SideRight,
    MidSide,
}
```

| メソッド | 概要 | コード例 |
| :--- | :--- | :--- |
| `channels` | 割当が表すチャンネル数を返却（`const fn`） | [例](../../../examples/codec_flac/types/FlacStereoMode.md#channels) |
| `subframe_bps` | 指定チャンネルのサブフレーム有効ビット幅を返却（`const fn`） | [例](../../../examples/codec_flac/types/FlacStereoMode.md#subframe_bps) |

### channels

[コード例を見る](../../../examples/codec_flac/types/FlacStereoMode.md#channels)

```rust
pub const fn channels(self) -> u8
```

`Independent(ch)` の場合は `ch`、`LeftSide` / `SideRight` / `MidSide` の場合は `2` を返します。

### subframe_bps

[コード例を見る](../../../examples/codec_flac/types/FlacStereoMode.md#subframe_bps)

```rust
pub const fn subframe_bps(self, ch_idx: usize, stream_bps: u8) -> u32
```

指定チャンネルのサブフレーム有効ビット幅を返します。Side チャンネル（`LeftSide` / `MidSide` の `ch_idx == 1`、`SideRight` の `ch_idx == 0`）は `stream_bps + 1` ビットになります。
