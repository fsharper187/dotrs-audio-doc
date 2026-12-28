[仕様トップ](../../index.md) > [codec_opus](../index.md) > OpusGaplessAndLoop ｜ [この型のコード例一覧へ](../../../examples/codec_opus/types/OpusGaplessAndLoop.md)

# OpusGaplessAndLoop

RFC 7845 Ogg Opus のギャップレス再生メタ情報 `OpusGaplessInfo` およびループタグ解析結果 `OpusLoopInfo` のリファレンスです。

- **クレート／モジュール：** `dotrs_audio_codec::opus::types`
- **必要な Cargo Feature：** `opus`

## 型 1：`OpusGaplessInfo`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct OpusGaplessInfo {
    pub pre_skip: u16,
    pub end_trim_frames: u64,
    pub valid_pcm_frames: Option<u64>,
}
```

### empty

[コード例を見る](../../../examples/codec_opus/types/OpusGaplessAndLoop.md#empty)

```rust
pub const fn empty() -> Self
```

既定の空ギャップレス情報（`pre_skip = 0`, `end_trim_frames = 0`, `valid_pcm_frames = None`）を返します。

### encoder_delay

[コード例を見る](../../../examples/codec_opus/types/OpusGaplessAndLoop.md#encoder_delay)

```rust
pub const fn encoder_delay(&self) -> u16
```

エンコーダ先頭遅延サンプルフレーム数（`pre_skip`）を返します。

---

## 型 2：`OpusLoopInfo`

タグ解析時に 48 kHz 基準フレーム単位で抽出されたループ区間情報です。

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct OpusLoopInfo {
    pub start_frame: u64,
    pub end_frame: Option<u64>,
    pub length_frames: Option<u64>,
}
```

### resolve_for_total_frames

[コード例を見る](../../../examples/codec_opus/types/OpusGaplessAndLoop.md#resolve_for_total_frames)

```rust
pub const fn resolve_for_total_frames(&self, total_frames: u64) -> Option<(u64, u64)>
```

総フレーム数 `total_frames` に対して有効なループ区間 `(start, clamped_end)` を解決します。`end_frame` が `None` の場合は `total_frames` を終端としてクランプし、`start_frame >= total_frames` または `clamped_end <= start_frame` の場合は `None` を返します。
