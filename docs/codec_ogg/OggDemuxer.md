[仕様トップ](../index.md) > [codec_ogg](./index.md) > OggDemuxer ｜ [この型のコード例一覧へ](../../examples/codec_ogg/OggDemuxer.md)

# OggDemuxer

RFC 3533 §4–6 標準準拠のストリーミング Ogg パケット再構成デマルチプレクサです。初期 BOS ページ群の自動選別、CRC-32 検証、255 レーシング規則によるパケット再構成、連鎖ストリーム（Chained Ogg）の継続読取、および Granule Position 二分探索シークを提供します。

- 所属クレート / モジュール：`dotrs_audio_codec::OggDemuxer`（再エクスポート：`dotrs_audio::codec::OggDemuxer`、定義：`dotrs_audio_codec::ogg::demuxer::OggDemuxer`、シーク拡張：`dotrs_audio_codec::ogg::seek`）
- Feature 条件：`#[cfg(feature = "ogg")]`
- ライセンス：`MITNC-1.0 OR Commercial`

## 概要と特徴

- **BOS 主ストリーム自動選択**：`open` は初期 BOS ページ群を先読みして主論理ストリームを確定します。`target_serial` が `None` の場合、`Skeleton` / `Theora` 以外のコーデック（`Flac` / `Opus` / `Speex` / `Vorbis` / `Unknown`）を優先選択します。主ストリームの BOS パケットは内部キューに保持されるため、初回の `next_packet` 呼び出しで返却されます。
- **継続パケット完全復元シーク**：`seek_to_granule` は最大 48 ステップの二分探索と 64 KiB 以下の線形走査を組み合わせます。直前ページ（`P_prev`）末尾に未完了の継続セグメント列がある場合は内部組立バッファへ保持して着地するため、複数の `granule = -1` ページを跨ぐ巨大パケットも先頭 1 バイト目から復元できます。
- **非破壊の終端 Granule 探索**：`total_granules` は末尾後方ウィンドウを 64 KiB から最大 16 MiB（かつ `quota.max_stream_bytes()` および `stream_len` 以下）まで倍増探索し、探索完了後に元の読み取り位置へ復帰します。
- **クォータ防御**：1 パケットの最大累積バイト数は `max_packet_bytes.min(quota.max_decode_alloc_bytes())`、非対象シリアルページのスキップ上限は `max_skipped_pages.min(quota.max_chunks())` で制限されます。

## 関連型

- [OggDemuxOptions](./types/OggDemuxOptions.md)（検証厳格度・連鎖ストリーム・再同期・上限設定）
- [OggBosInfo](./types/OggBosInfo.md) / `OggStreamCodec`（検出済み論理ストリームの BOS 情報）
- [OggPacket](./types/OggPacket.md)（再構成された論理パケット）
- [OggSeekResult](./types/OggSeekResult.md)（`seek_to_granule` の着地結果）
- [OggSyncReader](./OggSyncReader.md)（内部で使用される先読み同期リーダー）
- [codec ドメイン](../codec/index.md)（`CodecRead` / `CodecSeek` / `CodecResult` / `CodecError`）

## 型定義

```rust
pub struct OggDemuxer<R> { /* 内部フィールド非公開 */ }
```

全フィールドはクレート内部限定（`pub(crate)`）です。逐次読み取り系メソッドは `impl<R: CodecRead>`、シーク系メソッドは `impl<R: CodecRead + CodecSeek>` で実装されています。

## メソッド一覧

| メソッド | トレイト境界 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `R: CodecRead` | `Self` | 既定オプションで構築 | [例](../../examples/codec_ogg/OggDemuxer.md#new) |
| `with_options` | `R: CodecRead` | `Self` | 指定オプションで構築 | [例](../../examples/codec_ogg/OggDemuxer.md#with_options) |
| `open` | `R: CodecRead` | `CodecResult<Self>` | 初期 BOS を先読みし主ストリーム確定済みの状態で開く | [例](../../examples/codec_ogg/OggDemuxer.md#open) |
| `streams` | `R: CodecRead` | `&[OggBosInfo]` | 検出済みの全論理ストリーム BOS 情報一覧を取得 | [例](../../examples/codec_ogg/OggDemuxer.md#streams) |
| `primary_bos_info` | `R: CodecRead` | `Option<&OggBosInfo>` | 現在の主論理ストリーム BOS 情報を取得 | [例](../../examples/codec_ogg/OggDemuxer.md#primary_bos_info) |
| `active_serial` | `R: CodecRead` | `Option<u32>` | 現在ロック中の主論理ストリーム番号を取得（`const fn`） | [例](../../examples/codec_ogg/OggDemuxer.md#active_serial) |
| `options` | `R: CodecRead` | `&OggDemuxOptions` | 適用中のデマルチプレクスオプションを参照（`const fn`） | [例](../../examples/codec_ogg/OggDemuxer.md#options) |
| `into_inner` | `R: CodecRead` | `R` | 自身を消費して内部ストリームを返却 | [例](../../examples/codec_ogg/OggDemuxer.md#into_inner) |
| `next_packet` | `R: CodecRead` | `CodecResult<Option<OggPacket>>` | 次の完了済み Ogg パケットを読み取る | [例](../../examples/codec_ogg/OggDemuxer.md#next_packet) |
| `set_audio_start_offset` | `R: CodecRead + CodecSeek` | `()` | 音声データ開始オフセットを明示設定 | [例](../../examples/codec_ogg/OggDemuxer.md#set_audio_start_offset) |
| `rewind_to_bos` | `R: CodecRead + CodecSeek` | `CodecResult<()>` | ストリーム先頭 BOS へ巻き戻し初期状態を再確立 | [例](../../examples/codec_ogg/OggDemuxer.md#rewind_to_bos) |
| `total_granules` | `R: CodecRead + CodecSeek` | `CodecResult<Option<u64>>` | 終端 Granule Position を非破壊で探索 | [例](../../examples/codec_ogg/OggDemuxer.md#total_granules) |
| `seek_to_granule` | `R: CodecRead + CodecSeek` | `CodecResult<OggSeekResult>` | 二分探索で目標 Granule 直前へシーク | [例](../../examples/codec_ogg/OggDemuxer.md#seek_to_granule) |

## メソッド詳細

### new

[コード例を見る](../../examples/codec_ogg/OggDemuxer.md#new)

```rust
pub fn new(reader: R) -> Self
```

`OggDemuxOptions::new()` を適用した `OggDemuxer` を構築します。初期 BOS ページの先読みは行いません。

- **引数**：`reader: R`（`R: CodecRead`）— 入力ストリーム
- **戻り値**：初期化された `OggDemuxer<R>`
- **備考**：開いた直後に `primary_bos_info()` や `active_serial()` を確認したい場合は `open` を使用してください。

### with_options

[コード例を見る](../../examples/codec_ogg/OggDemuxer.md#with_options)

```rust
pub fn with_options(reader: R, options: OggDemuxOptions) -> Self
```

指定した [OggDemuxOptions](./types/OggDemuxOptions.md) を用いて `OggDemuxer` を構築します。初期 BOS ページの先読みは行いません。

- **引数**：
  - `reader: R`（`R: CodecRead`）— 入力ストリーム
  - `options: OggDemuxOptions` — 検証・再同期・クォータ設定
- **戻り値**：初期化された `OggDemuxer<R>`

### open

[コード例を見る](../../examples/codec_ogg/OggDemuxer.md#open)

```rust
pub fn open(reader: R, options: OggDemuxOptions) -> CodecResult<Self>
```

初期 BOS ページ群を先読みして主論理ストリームを確定し、デマルチプレクサを開きます。主ストリームの BOS パケットは内部キューへ格納されるため、初回の `next_packet()` 呼び出しで返却されます。

- **引数**：
  - `reader: R`（`R: CodecRead`）— 入力ストリーム
  - `options: OggDemuxOptions` — デマルチプレクス設定
- **戻り値**：主ストリーム確定済みの `OggDemuxer<R>`
- **主なエラー**：
  - `InvalidMagic` / `UnsupportedContainer` / `CorruptHeader` / `ChecksumMismatch` — ページヘッダ・予約フラグ・CRC-32 不整合、または先頭 BOS 不在
  - `QuotaExceeded` — パケットサイズ・再同期バイト数・スキップページ数が上限を超過
  - `UnexpectedEof` — ページ途中でストリーム終端に到達

### streams

[コード例を見る](../../examples/codec_ogg/OggDemuxer.md#streams)

```rust
pub fn streams(&self) -> &[OggBosInfo]
```

これまでに BOS ページから検出された論理ビットストリーム情報の一覧を返します（同一シリアル番号は重複登録されません）。

- **戻り値**：[OggBosInfo](./types/OggBosInfo.md) のスライス

### primary_bos_info

[コード例を見る](../../examples/codec_ogg/OggDemuxer.md#primary_bos_info)

```rust
pub fn primary_bos_info(&self) -> Option<&OggBosInfo>
```

現在選択されている主論理ストリームの BOS 情報を返します。

- **戻り値**：確定済みなら `Some(&OggBosInfo)`、未確定なら `None`

### active_serial

[コード例を見る](../../examples/codec_ogg/OggDemuxer.md#active_serial)

```rust
pub const fn active_serial(&self) -> Option<u32>
```

現在ロック中の主論理ストリームのシリアル番号を返します。

- **戻り値**：確定済みまたは `target_serial` 指定済みなら `Some(u32)`、それ以外は `None`

### options

[コード例を見る](../../examples/codec_ogg/OggDemuxer.md#options)

```rust
pub const fn options(&self) -> &OggDemuxOptions
```

適用中の [OggDemuxOptions](./types/OggDemuxOptions.md) への不変参照を返します。

- **戻り値**：`&OggDemuxOptions`

### into_inner

[コード例を見る](../../examples/codec_ogg/OggDemuxer.md#into_inner)

```rust
pub fn into_inner(self) -> R
```

`OggDemuxer` を消費し、内部の入力ストリーム `R` を取り出します。

- **戻り値**：内部ストリーム `R`

### next_packet

[コード例を見る](../../examples/codec_ogg/OggDemuxer.md#next_packet)

```rust
pub fn next_packet(&mut self) -> CodecResult<Option<OggPacket>>
```

主論理ストリームから次の完了済み [OggPacket](./types/OggPacket.md) を読み取ります。複数ページにまたがる継続パケットは内部で自動的に連結されます。

- **戻り値**：次のパケットがあれば `Ok(Some(OggPacket))`、正常終端は `Ok(None)`
- **主なエラー**：
  - `CorruptData` — `strict_sequence = true` 時の連番欠落・逆転、ボディ長とセグメントテーブル合計の不整合、または `EOS` ページ末尾の未完了パケット
  - `CorruptHeader` — `CONTINUED` フラグとパケット継続状態の矛盾
  - `QuotaExceeded` — パケット累積長・再同期バイト数・スキップページ数の上限超過
  - `UnexpectedEof` — パケット終端前にストリームが終了
  - `ChecksumMismatch` — CRC-32 不一致（`resync_corrupt_pages = false` 時）

### set_audio_start_offset

[コード例を見る](../../examples/codec_ogg/OggDemuxer.md#set_audio_start_offset)

```rust
pub fn set_audio_start_offset(&mut self, offset: u64)
```

`impl<R: CodecRead + CodecSeek>` で提供されます。音声データ開始バイトオフセットを明示的にキャッシュします。既知のヘッダ長を持つ上位デコーダ（Opus / Vorbis 等）が `seek_to_granule` 時の先頭ヘッダ走査を省略するために利用できます。

- **引数**：`offset: u64` — 音声データ最初のページの絶対バイト位置

### rewind_to_bos

[コード例を見る](../../examples/codec_ogg/OggDemuxer.md#rewind_to_bos)

```rust
pub fn rewind_to_bos(&mut self) -> CodecResult<()>
```

`impl<R: CodecRead + CodecSeek>` で提供されます。ストリームをバイト位置 `0` へ巻き戻し、内部のパケット組立バッファ・検出済みストリーム一覧・主ストリーム状態をすべてクリアしたうえで初期 BOS の確定を再実行します。

- **戻り値**：成功時は `Ok(())`
- **主なエラー**：I/O・シークエラー、または先頭 BOS の再読取エラー

### total_granules

[コード例を見る](../../examples/codec_ogg/OggDemuxer.md#total_granules)

```rust
pub fn total_granules(&mut self) -> CodecResult<Option<u64>>
```

`impl<R: CodecRead + CodecSeek>` で提供されます。ストリーム末尾の後方ウィンドウを 64 KiB から最大 16 MiB（かつ `quota.max_stream_bytes()` および `stream_len` 以下）まで倍増探索し、対象論理ストリームの最後の有効 `granule_position`（`>= 0`）を返します。読み取り位置と内部状態は破壊しません。

- **戻り値**：見つかれば `Ok(Some(u64))`、ストリーム不在または有効 Granule なしなら `Ok(None)`
- **主なエラー**：`SeekUnsupported`（`stream_len()` が `None` を返すストリーム）

### seek_to_granule

[コード例を見る](../../examples/codec_ogg/OggDemuxer.md#seek_to_granule)

```rust
pub fn seek_to_granule(
    &mut self,
    target_granule: u64,
    preroll_granules: u64,
) -> CodecResult<OggSeekResult>
```

`impl<R: CodecRead + CodecSeek>` で提供されます。`effective_target = target_granule.saturating_sub(preroll_granules)` を欠落ゼロで復元できる基準ページ直後へ二分探索（最大 48 ステップ＋64 KiB 以下の線形走査）でシークします。`P_prev` 末尾に未完了の継続セグメントが存在する場合は内部組立バッファへ保持して着地するため、後続の `next_packet()` 呼び出しで跨ぎパケットも完全復元できます。

- **引数**：
  - `target_granule: u64` — 要求する目標 Granule Position
  - `preroll_granules: u64` — デコーダ立ち上げ用に手前へ戻すプリロール Granule 数
- **戻り値**：着地位置と基準 Granule を格納した [OggSeekResult](./types/OggSeekResult.md)
- **主なエラー**：
  - `CorruptHeader` — シーク対象の論理ストリームが見つからない
  - `SeekUnsupported` — `stream_len()` が `None`
  - `CorruptData` — 着地ページの再読取失敗またはシリアル不一致
  - `QuotaExceeded` — 着地ページの継続パケット長が実効上限を超過
