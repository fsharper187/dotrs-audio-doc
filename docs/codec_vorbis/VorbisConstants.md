[仕様トップ](../index.md) > [codec_vorbis](./index.md) > VorbisConstants ｜ [この型のコード例一覧へ](../../examples/codec_vorbis/VorbisConstants.md)

# VorbisConstants

`codec_vorbis` ドメインが公開する全 22 個の定数（コードブック番号・Lattice VQ 寸法・Residue パーティション・ヘッダ識別子・品質／ブロックサイズ／チャンネル／サンプルレート既定値および上限値）をまとめたページです。

- **収録公開シンボル（22 件）**: `CB_FLOOR1_DELTA` ほか 21 定数
- **公開パス**: `dotrs_audio_codec::*` / `dotrs_audio::codec::*`
- **必要 Feature**: `dotrs-audio-codec`: `vorbis` / `dotrs-audio`: `codec-vorbis`
- **ライセンス**: `MITNC-1.0 OR Commercial`

## コードブック・Residue 定数

| 定数名 | 宣言と確定値 | 定義元 | 用途 |
| :--- | :--- | :--- | :--- |
| `CB_FLOOR1_DELTA` | `pub const CB_FLOOR1_DELTA: usize = 0;` | `enc_codebooks.rs` | Book 0: Floor 1 予測差分スカラ帳（`dim=1`, `entries=256`, `lookup=0`） |
| `CB_RESIDUE_CLASS` | `pub const CB_RESIDUE_CLASS: usize = 1;` | `enc_codebooks.rs` | Book 1: Residue パーティション分類スカラ帳（`dim=1`, `entries=4`, `lookup=0`） |
| `CB_RESIDUE_COARSE` | `pub const CB_RESIDUE_COARSE: usize = 2;` | `enc_codebooks.rs` | Book 2: Pass 0 Coarse Lattice VQ（`dim=2`, `289`, `[-4.0, +4.0]`, step `0.5`） |
| `CB_RESIDUE_MEDIUM` | `pub const CB_RESIDUE_MEDIUM: usize = 3;` | `enc_codebooks.rs` | Book 3: Pass 1 Medium Lattice VQ（`dim=2`, `289`, `[-0.25, +0.25]`, step `1/32`） |
| `CB_RESIDUE_FINE` | `pub const CB_RESIDUE_FINE: usize = 4;` | `enc_codebooks.rs` | Book 4: Pass 2 Fine Lattice VQ（`dim=2`, `289`, `[-1/64, +1/64]`, step `1/512`） |
| `LATTICE_BASE` | `pub const LATTICE_BASE: u32 = 17;` | `enc_codebooks.rs` | 2D Lattice VQ 1 軸あたり基底数（`-8..=+8` の 17 値） |
| `LATTICE_ENTRIES` | `pub const LATTICE_ENTRIES: usize = 289;` | `enc_codebooks.rs` | 2D Lattice VQ 総エントリ数（`17^2`） |
| `RESIDUE_ENC_PARTITION_SIZE` | `pub const RESIDUE_ENC_PARTITION_SIZE: usize = 16;` | `residue_enc.rs` | エンコーダ Residue パーティションサイズ |
| `VORBIS_ENC_CODEBOOK_COUNT` | `pub const VORBIS_ENC_CODEBOOK_COUNT: usize = 5;` | `enc_codebooks.rs` | Setup 格納コードブック総数 |
| `VORBIS_CODEBOOK_SYNC` | `pub const VORBIS_CODEBOOK_SYNC: u32 = 0x564342;` | `codebook.rs` | コードブック先頭 24-bit 同期パターン（`"BCV"`） |
| `VORBIS_FLOOR1_MAX_POSTS` | `pub const VORBIS_FLOOR1_MAX_POSTS: usize = 65;` | `floor1.rs` | Floor 1 最大 X 座標ポスト数（§7.2） |

## ヘッダパケット識別子定数

| 定数名 | 宣言と確定値 | 定義元 | 用途 |
| :--- | :--- | :--- | :--- |
| `VORBIS_PACKET_IDENTIFICATION` | `pub const VORBIS_PACKET_IDENTIFICATION: [u8; 7] = [0x01, b'v', b'o', b'r', b'b', b'i', b's'];` | `header.rs` | Packet 1 先頭識別子 |
| `VORBIS_PACKET_COMMENT` | `pub const VORBIS_PACKET_COMMENT: [u8; 7] = [0x03, b'v', b'o', b'r', b'b', b'i', b's'];` | `comment.rs` | Packet 2 先頭識別子 |
| `VORBIS_PACKET_SETUP` | `pub const VORBIS_PACKET_SETUP: [u8; 7] = [0x05, b'v', b'o', b'r', b'b', b'i', b's'];` | `header.rs` | Packet 3 先頭識別子 |

## エンコーダ既定値・上限定数

| 定数名 | 宣言と確定値 | 定義元 | 用途 |
| :--- | :--- | :--- | :--- |
| `VORBIS_DEFAULT_BLOCKSIZE_0` | `pub const VORBIS_DEFAULT_BLOCKSIZE_0: u16 = 256;` | `enc_types.rs` | 既定短ブロックサイズ（`exp0 = 8`） |
| `VORBIS_DEFAULT_BLOCKSIZE_1` | `pub const VORBIS_DEFAULT_BLOCKSIZE_1: u16 = 2_048;` | `enc_types.rs` | 既定長ブロックサイズ（`exp1 = 11`） |
| `VORBIS_DEFAULT_QUALITY` | `pub const VORBIS_DEFAULT_QUALITY: f32 = 0.5;` | `enc_types.rs` | エンコード既定品質 |
| `VORBIS_DEFAULT_VENDOR_STRING` | `pub const VORBIS_DEFAULT_VENDOR_STRING: &str = "dotrs-audio-codec";` | `enc_types.rs` | Comment 既定ベンダ文字列 |
| `VORBIS_MAX_ENCODE_CHANNELS` | `pub const VORBIS_MAX_ENCODE_CHANNELS: u16 = 8;` | `enc_types.rs` | 標準対応最大エンコードチャンネル数 |
| `VORBIS_MAX_ENCODE_SAMPLE_RATE` | `pub const VORBIS_MAX_ENCODE_SAMPLE_RATE: u32 = 200_000;` | `enc_types.rs` | エンコード最大サンプルレート（Hz） |
| `VORBIS_MAX_QUALITY` | `pub const VORBIS_MAX_QUALITY: f32 = 1.0;` | `enc_types.rs` | エンコード品質上限値 |
| `VORBIS_MIN_QUALITY` | `pub const VORBIS_MIN_QUALITY: f32 = -0.1;` | `enc_types.rs` | エンコード品質下限値 |

> [!TIP]
> 定数値の参照・整合確認コードは [コード例ページ（basic_usage）](../../examples/codec_vorbis/VorbisConstants.md) を参照してください。なお、逆 dB テーブル `FLOOR1_INVERSE_DB_TABLE` は [`VorbisFloorResidueCoupling`](./VorbisFloorResidueCoupling.md) に収録されています。
