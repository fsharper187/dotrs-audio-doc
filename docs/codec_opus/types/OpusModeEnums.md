[仕様トップ](../../index.md) > [codec_opus](../index.md) > OpusModeEnums ｜ [この型のコード例一覧へ](../../../examples/codec_opus/types/OpusModeEnums.md)

# OpusModeEnums

Opus の帯域幅・フレーム長・動作モード・出力サンプルレートを表す 4 つの列挙型のリファレンスです。

- **クレート／モジュール：** `dotrs_audio_codec::opus::types`
- **必要な Cargo Feature：** `opus`

## Enum 1：`OpusBandwidth`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum OpusBandwidth {
    Narrowband,
    Mediumband,
    Wideband,
    SuperWideband,
    Fullband,
}
```

### silk_internal_khz

[コード例を見る](../../../examples/codec_opus/types/OpusModeEnums.md#silk_internal_khz)

```rust
pub const fn silk_internal_khz(self) -> usize
```

SILK 内部サンプルレート（kHz）を返します（`Narrowband = 8`, `Mediumband = 12`, `Wideband / SuperWideband / Fullband = 16`）。

### celt_end_band

[コード例を見る](../../../examples/codec_opus/types/OpusModeEnums.md#celt_end_band)

```rust
pub const fn celt_end_band(self) -> usize
```

CELT 終了バンドインデックスを返します（`Narrowband = 13`, `Mediumband / Wideband = 17`, `SuperWideband = 19`, `Fullband = 21`）。

### rank

[コード例を見る](../../../examples/codec_opus/types/OpusModeEnums.md#rank)

```rust
pub const fn rank(self) -> u8
```

帯域幅の順序インデックス（`0..=4`）を返します。

---

## Enum 2：`OpusFrameDuration`

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum OpusFrameDuration {
    Ms2_5,
    Ms5,
    Ms10,
    #[default]
    Ms20,
    Ms40,
    Ms60,
}
```

### samples_at_48k

[コード例を見る](../../../examples/codec_opus/types/OpusModeEnums.md#samples_at_48k)

```rust
pub const fn samples_at_48k(self) -> usize
```

48 kHz 換算の 1 フレームサンプル数を返します（`Ms2_5 = 120`, `Ms5 = 240`, `Ms10 = 480`, `Ms20 = 960`, `Ms40 = 1_920`, `Ms60 = 2_880`）。

### samples_at

[コード例を見る](../../../examples/codec_opus/types/OpusModeEnums.md#samples_at)

```rust
pub const fn samples_at(self, rate: OpusSampleRate) -> usize
```

指定サンプルレートでの 1 フレームサンプル数を返します。

### celt_lm

[コード例を見る](../../../examples/codec_opus/types/OpusModeEnums.md#celt_lm)

```rust
pub const fn celt_lm(self) -> Option<usize>
```

CELT 層の `LM` 指数を返します（`Ms2_5 = Some(0)`, `Ms5 = Some(1)`, `Ms10 = Some(2)`, `Ms20 = Some(3)`, `Ms40 / Ms60 = None`）。

### silk_frames_and_subframes

[コード例を見る](../../../examples/codec_opus/types/OpusModeEnums.md#silk_frames_and_subframes)

```rust
pub const fn silk_frames_and_subframes(self) -> Option<(usize, usize)>
```

SILK 層の内部フレーム数とサブフレーム数の組を返します（`Ms10 = Some((1, 2))`, `Ms20 = Some((1, 4))`, `Ms40 = Some((2, 4))`, `Ms60 = Some((3, 4))`, `Ms2_5 / Ms5 = None`）。

---

## Enum 3：`OpusMode`

Opus の動作モードを表す純粋列挙型です（固有メソッドなし）。

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum OpusMode {
    SilkOnly,
    Hybrid,
    CeltOnly,
}
```

使用例は [コード例（basic_usage）](../../../examples/codec_opus/types/OpusModeEnums.md#basic_usage) を参照してください。

---

## Enum 4：`OpusSampleRate`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum OpusSampleRate {
    Hz8000,
    Hz12000,
    Hz16000,
    Hz24000,
    Hz48000,
}
```

### from_hz

[コード例を見る](../../../examples/codec_opus/types/OpusModeEnums.md#from_hz)

```rust
pub const fn from_hz(hz: u32) -> Option<Self>
```

整数 Hz から列挙値へ変換します。`8_000`, `12_000`, `16_000`, `24_000`, `48_000` のみ `Some` を返します。

### as_hz

[コード例を見る](../../../examples/codec_opus/types/OpusModeEnums.md#as_hz)

```rust
pub const fn as_hz(self) -> u32
```

対応する整数 Hz を返します。

### celt_downsample_factor

[コード例を見る](../../../examples/codec_opus/types/OpusModeEnums.md#celt_downsample_factor)

```rust
pub const fn celt_downsample_factor(self) -> usize
```

48 kHz 基準からの CELT ダウンサンプル除数 `D`（`1`, `2`, `3`, `4`, `6`）を返します。

### samples_per_2_5ms

[コード例を見る](../../../examples/codec_opus/types/OpusModeEnums.md#samples_per_2_5ms)

```rust
pub const fn samples_per_2_5ms(self) -> usize
```

2.5 ms あたりのサンプルフレーム数（`20`, `30`, `40`, `60`, `120`）を返します。

### is_valid_frame_samples

[コード例を見る](../../../examples/codec_opus/types/OpusModeEnums.md#is_valid_frame_samples)

```rust
pub const fn is_valid_frame_samples(self, samples: usize) -> bool
```

`samples` が有効な単一フレーム長（2.5 / 5 / 10 / 20 / 40 / 60 ms）に一致するかを検証します。

### is_valid_packet_samples

[コード例を見る](../../../examples/codec_opus/types/OpusModeEnums.md#is_valid_packet_samples)

```rust
pub const fn is_valid_packet_samples(self, samples: usize) -> bool
```

`samples` が有効なパケット総長（2.5〜120 ms、48 kHz 基準最大 5,760）に一致するかを検証します。
