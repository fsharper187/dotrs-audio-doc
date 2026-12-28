[仕様トップ](../index.md) > [codec_ogg](./index.md) > OggSyncReader ｜ [この型のコード例一覧へ](../../examples/codec_ogg/OggSyncReader.md)

# OggSyncReader

先読みバッファを備えた Ogg ページ同期リーダー `OggSyncReader` と、シーク可能ストリーム向けのヘルパー関数 `sync_next_page` を定義します。

- 所属クレート / モジュール：`dotrs_audio_codec::OggSyncReader` / `dotrs_audio_codec::sync_next_page`（再エクスポート：`dotrs_audio::codec::*`、定義：`dotrs_audio_codec::ogg::page`）
- Feature 条件：`#[cfg(feature = "ogg")]`
- ライセンス：`MITNC-1.0 OR Commercial`

## 概要と特徴

- **チャンク先読みとバッファ圧縮**：内部では 8,192 バイト単位で入力を読み取り、消費済み先頭オフセットが 16,384 バイトを超えた時点でバッファを圧縮します。
- **CRC-32 検証付き同期**：`"OggS"` キャプチャパターン・バージョン `0`・予約フラグ検証（`strict_flags` 指定時）・CRC-32 完全一致をすべて満たしたページのみを返却します。
- **再同期モード**：`allow_resync = true` の場合、破損データや偽の `"OggS"` バイト列を 1 バイトずつ読み飛ばし、`max_resync_bytes` の範囲内で次の有効ページを探索します。

## 関連型

- [OggPage](./types/OggPage.md)（`OggPage` / `OggPageHeader` / `OggPageFlags`）
- [OggDemuxer](./OggDemuxer.md)（内部で `OggSyncReader` を利用する高水準デマルチプレクサ）
- [codec ドメイン](../codec/index.md)（`CodecRead` / `CodecReadSeek` / `CodecResult`）

## `OggSyncReader` 型定義

```rust
pub struct OggSyncReader<R> { /* 内部フィールド非公開 */ }
```

## API 一覧

| シンボル / メソッド | 境界 / 種別 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `impl<R>` | `Self` | 新規同期リーダーを構築 | [例](../../examples/codec_ogg/OggSyncReader.md#new) |
| `logical_offset` | `impl<R>` | `u64` | 未消費先頭の論理バイト位置を取得（`const fn`） | [例](../../examples/codec_ogg/OggSyncReader.md#logical_offset) |
| `reset_at` | `impl<R>` | `()` | バッファを破棄し指定論理オフセットへ再設定 | [例](../../examples/codec_ogg/OggSyncReader.md#reset_at) |
| `inner_mut` | `impl<R>` | `&mut R` | 内部リーダーへの可変参照を取得 | [例](../../examples/codec_ogg/OggSyncReader.md#inner_mut) |
| `into_inner` | `impl<R>` | `R` | 自身を消費して内部ストリームを返却 | [例](../../examples/codec_ogg/OggSyncReader.md#into_inner) |
| `read_next_page` | `impl<R: CodecRead>` | `CodecResult<Option<OggPage>>` | 次の CRC 検証済みページを読み取り | [例](../../examples/codec_ogg/OggSyncReader.md#read_next_page) |
| `sync_next_page` | 自由関数 | `CodecResult<Option<OggPage>>` | 現在位置から次有効ページを探索し直後へシーク | [例](../../examples/codec_ogg/OggSyncReader.md#sync_next_page) |

## API 詳細

### new

[コード例を見る](../../examples/codec_ogg/OggSyncReader.md#new)

```rust
pub fn new(reader: R) -> Self
```

空の先読みバッファ・論理オフセット `0` で新規 `OggSyncReader<R>` を構築します。

- **引数**：`reader: R` — 入力ストリーム
- **戻り値**：初期化された `OggSyncReader<R>`

### logical_offset

[コード例を見る](../../examples/codec_ogg/OggSyncReader.md#logical_offset)

```rust
pub const fn logical_offset(&self) -> u64
```

現在の未消費先頭に対応するストリーム上の論理バイト位置を返します。

### reset_at

[コード例を見る](../../examples/codec_ogg/OggSyncReader.md#reset_at)

```rust
pub fn reset_at(&mut self, offset: u64)
```

内部先読みバッファおよび EOF フラグを破棄し、論理オフセットを `offset` に再設定します。内部リーダー `R` 自体のシークは行わないため、呼び出し元で事前に `seek_abs(offset)` を実行してください。

- **引数**：`offset: u64` — 再開先の論理バイト位置

### inner_mut

[コード例を見る](../../examples/codec_ogg/OggSyncReader.md#inner_mut)

```rust
pub fn inner_mut(&mut self) -> &mut R
```

内部リーダー `R` への可変参照を返します。

### into_inner

[コード例を見る](../../examples/codec_ogg/OggSyncReader.md#into_inner)

```rust
pub fn into_inner(self) -> R
```

`OggSyncReader` を消費して内部ストリーム `R` を取り出します。

### read_next_page

[コード例を見る](../../examples/codec_ogg/OggSyncReader.md#read_next_page)

```rust
pub fn read_next_page(
    &mut self,
    allow_resync: bool,
    max_resync_bytes: usize,
    strict_flags: bool,
    allow_eof_with_garbage: bool,
) -> CodecResult<Option<OggPage>>
```

`impl<R: CodecRead>` で提供されます。次の CRC-32 検証済み [OggPage](./types/OggPage.md) を読み取ります。

- **引数**：
  - `allow_resync: bool` — `true` の場合は破損領域や偽 `"OggS"` をスキップして再同期
  - `max_resync_bytes: usize` — 再同期時に読み飛ばせる最大バイト数
  - `strict_flags: bool` — `true` の場合はヘッダフラグの未定義予約ビットを拒否
  - `allow_eof_with_garbage: bool` — `false` の場合、未消費ゴミデータのみ残って終端へ達すると `CorruptData` エラー
- **戻り値**：取得できれば `Ok(Some(OggPage))`、終端は `Ok(None)`
- **主なエラー**：
  - `InvalidMagic` / `UnsupportedContainer` / `CorruptHeader` / `ChecksumMismatch`（`allow_resync = false` 時）
  - `UnexpectedEof`（`allow_resync = false` 時のページ途中終了）
  - `QuotaExceeded`（`allow_resync = true` 時にスキップ数が `max_resync_bytes` を超過）
  - `CorruptData`（再同期できないまま終端に到達、かつ `allow_eof_with_garbage = false`）

### sync_next_page

[コード例を見る](../../examples/codec_ogg/OggSyncReader.md#sync_next_page)

```rust
pub fn sync_next_page(
    reader: &mut dyn CodecReadSeek,
    max_resync_bytes: usize,
    strict_flags: bool,
) -> CodecResult<Option<OggPage>>
```

シーク可能ストリームの現在位置から CRC-32 検証済みの次有効ページを探索して返します。内部では `allow_resync = true`・`allow_eof_with_garbage = true` で走査し、有効ページが見つかった場合はリーダー位置をそのページ直後へ、見つからなかった場合は探索終端位置へ合わせて返します。

- **引数**：
  - `reader: &mut dyn CodecReadSeek` — シーク可能な入力ストリーム
  - `max_resync_bytes: usize` — 再同期時の最大スキップバイト数
  - `strict_flags: bool` — 予約フラグビットの厳格拒否フラグ
- **戻り値**：発見時は `Ok(Some(OggPage))`、未発見で終端到達時は `Ok(None)`
- **主なエラー**：`QuotaExceeded`（再同期上限超過）、I/O・シークエラー
