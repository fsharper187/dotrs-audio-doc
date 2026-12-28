[仕様トップ](../index.md) > [codec_wavpack](./index.md) > WavPackCrcAndConstants ｜ [この型のコード例一覧へ](../../examples/codec_wavpack/WavPackCrcAndConstants.md)

# `WavPackCrcAndConstants`

- クレート／公開経路：`dotrs_audio_codec::<Sym>` / `dotrs_audio::codec::<Sym>`
- Feature 条件：`dotrs-audio-codec` では `wavpack` ／ `dotrs-audio` では `codec-wavpack`
- 定義元：`crates/dotrs-audio-codec/src/wavpack/header.rs`

WavPack ブロックの CRC 代替チェックサム計算関数（2 件）と、ブロックヘッダ形式に関する公開定数（7 件）を提供します。収録公開シンボル数は計 9 件です。

## 定義 / シグネチャ

```rust
pub const WAVPACK_HEADER_BYTES: usize = 32;
pub const WAVPACK_MAGIC: [u8; 4] = *b"wvpk";
pub const WAVPACK_STANDARD_SAMPLE_RATES: [u32; 15] = [
    6_000, 8_000, 9_600, 11_025, 12_000, 16_000, 22_050, 24_000, 32_000, 44_100, 48_000, 64_000,
    88_200, 96_000, 192_000,
];
pub const WAVPACK_TOTAL_SAMPLES_UNKNOWN: u64 = 0x00FF_FFFF_FFFF;
pub const WAVPACK_VERSION_ENCODE: u16 = 0x0410;
pub const WAVPACK_VERSION_MAX: u16 = 0x0410;
pub const WAVPACK_VERSION_MIN: u16 = 0x0402;
```

## 関連定数・トレイト実装

| 定数名 | 型 | 値 | 説明 |
| :--- | :--- | :--- | :--- |
| `WAVPACK_HEADER_BYTES` | `usize` | `32` | WavPack ブロックヘッダ固定長（バイト） |
| `WAVPACK_MAGIC` | `[u8; 4]` | `*b"wvpk"` | WavPack ブロック先頭マジックバイト |
| `WAVPACK_STANDARD_SAMPLE_RATES` | `[u32; 15]` | `[6_000, 8_000, 9_600, 11_025, 12_000, 16_000, 22_050, 24_000, 32_000, 44_100, 48_000, 64_000, 88_200, 96_000, 192_000]` | 標準 15 サンプルレート表（Hz） |
| `WAVPACK_TOTAL_SAMPLES_UNKNOWN` | `u64` | `0x00FF_FFFF_FFFF` | 40-bit 総フレーム数未定マーカー（全ビット 1） |
| `WAVPACK_VERSION_ENCODE` | `u16` | `0x0410` | エンコーダ出力の標準 WavPack バージョン識別子 |
| `WAVPACK_VERSION_MAX` | `u16` | `0x0410` | デコーダ受理最大バージョン |
| `WAVPACK_VERSION_MIN` | `u16` | `0x0402` | デコーダ受理最小バージョン |

## API 一覧

### wavpack_crc_init

- 公開経路：`dotrs_audio_codec::wavpack_crc_init` / `dotrs_audio::codec::wavpack_crc_init`
- シグネチャ：`pub const fn wavpack_crc_init() -> u32`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：WavPack CRC の初期値（`0xFFFF_FFFF`）を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackCrcAndConstants.md#wavpack_crc_init)

### wavpack_crc_update

- 公開経路：`dotrs_audio_codec::wavpack_crc_update` / `dotrs_audio::codec::wavpack_crc_update`
- シグネチャ：`pub const fn wavpack_crc_update(crc: u32, sample: i32) -> u32`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`crc.wrapping_mul(3).wrapping_add(sample as u32)` により 1 整数サンプル分のチェックサムを更新します。
- [コード例へ](../../examples/codec_wavpack/WavPackCrcAndConstants.md#wavpack_crc_update)

## 関連リンク

- [WavPackBlockHeader](./types/WavPackBlockHeader.md)
- [WavPackDecoder](./WavPackDecoder.md)
- [WavPackEncoder](./WavPackEncoder.md)
