[仕様トップ](../index.md) > [codec_ogg](./index.md) > OggMuxer ｜ [この型のコード例一覧へ](../../examples/codec_ogg/OggMuxer.md)

# OggMuxer

RFC 3533 §4–6 標準準拠のストリーミング Ogg ページマルチプレクサです。255 レーシング規則によるパケット分割、CRC-32 の自動算出・埋め込み、BOS/EOS 管理、および連鎖ストリーム（Chained Ogg）の出力に対応します。

- 所属クレート / モジュール：`dotrs_audio_codec::OggMuxer`（再エクスポート：`dotrs_audio::codec::OggMuxer`、定義：`dotrs_audio_codec::ogg::muxer::OggMuxer`）
- Feature 条件：`#[cfg(feature = "ogg")]`
- ライセンス：`MITNC-1.0 OR Commercial`

## 概要と特徴

- **厳格なストリーム状態遷移**：論理ストリームは必ず `write_bos_packet` または `write_bos_eos_packet` から開始する必要があります（未実行で `write_packet` を呼ぶと `InvalidParameter`）。BOS ページおよび `write_header_packet` は完了直後に必ずページフラッシュされます。
- **EOS と連鎖ストリーム**：EOS 確定後に `write_packet` を呼ぶと `AlreadyFinalized` を返します。EOS 確定後、直前と異なるシリアル番号で `begin_chained_stream` を呼ぶと連鎖ストリーム（Chained Ogg）を開始でき、`page_sequence` のみが `0` にリセットされます（累積統計値は維持されます）。
- **255 レーシング規則**：255 バイト以上のパケットを複数セグメントへ分割し、ペイロード長が 255 の倍数の場合は末尾に長さ `0` の終端セグメントを付加してパケット境界を確定します。セグメント数 255 到達時または `max_page_payload_bytes` 超過時に自動でページフラッシュし、`CONTINUED` フラグを引き継ぎます。
- **CRC-32 とクォータ検証**：各ページ書き出し時に `compute_ogg_page_crc` で CRC-32 を算出して固定ヘッダ `22..26` へリトルエンディアン格納し、`quota.validate_stream_bytes` で総出力サイズを検証します。

## 関連型

- [OggMuxOptions](./types/OggMuxOptions.md)（シリアル番号・最大ペイロード長・クォータ設定）
- [OggCrc32](./OggCrc32.md)（ページ CRC-32 計算）
- [OggConstants](./OggConstants.md)（`DEFAULT_OGG_STREAM_SERIAL`, `DEFAULT_OGG_MAX_PAGE_PAYLOAD_BYTES` 等）
- [codec ドメイン](../codec/index.md)（`CodecWrite` / `CodecResult` / `CodecError`）

## 型定義

```rust
pub struct OggMuxer<W> { /* 内部フィールド非公開 */ }
```

全メソッドは `impl<W: CodecWrite>` で実装されています。

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 指定オプションでマルチプレクサを構築 | [例](../../examples/codec_ogg/OggMuxer.md#new) |
| `with_default_options` | `Self` | 既定オプションで構築 | [例](../../examples/codec_ogg/OggMuxer.md#with_default_options) |
| `pages_written` | `u64` | 書き出し済みページ総数（`const fn`） | [例](../../examples/codec_ogg/OggMuxer.md#pages_written) |
| `packets_written` | `u64` | 書き出し済みパケット総数（`const fn`） | [例](../../examples/codec_ogg/OggMuxer.md#packets_written) |
| `bytes_written` | `u64` | 書き出し済み総バイト数（`const fn`） | [例](../../examples/codec_ogg/OggMuxer.md#bytes_written) |
| `is_finished` | `bool` | 現在の論理ストリームが EOS 確定済みか（`const fn`） | [例](../../examples/codec_ogg/OggMuxer.md#is_finished) |
| `stream_serial` | `u32` | 現在の論理ストリームシリアル番号（`const fn`） | [例](../../examples/codec_ogg/OggMuxer.md#stream_serial) |
| `writer_mut` | `&mut W` | 内部ライターへの可変参照を取得 | [例](../../examples/codec_ogg/OggMuxer.md#writer_mut) |
| `into_inner` | `W` | 自身を消費して内部ライターを返却 | [例](../../examples/codec_ogg/OggMuxer.md#into_inner) |
| `begin_chained_stream` | `CodecResult<()>` | EOS 確定後に新しいシリアル番号で連鎖ストリームを開始 | [例](../../examples/codec_ogg/OggMuxer.md#begin_chained_stream) |
| `write_bos_packet` | `CodecResult<()>` | 先頭 BOS パケットを書込＆即時フラッシュ | [例](../../examples/codec_ogg/OggMuxer.md#write_bos_packet) |
| `write_bos_eos_packet` | `CodecResult<()>` | 1 パケット完結（`BOS \| EOS`）ストリームを書込 | [例](../../examples/codec_ogg/OggMuxer.md#write_bos_eos_packet) |
| `write_header_packet` | `CodecResult<()>` | `granule_position = 0` でヘッダ書込＆即時フラッシュ | [例](../../examples/codec_ogg/OggMuxer.md#write_header_packet) |
| `write_packet` | `CodecResult<()>` | 255 レーシング規則に従ってパケットを書込 | [例](../../examples/codec_ogg/OggMuxer.md#write_packet) |
| `flush_page` | `CodecResult<()>` | 保留中のセグメント・ボディを即時 1 ページ書出 | [例](../../examples/codec_ogg/OggMuxer.md#flush_page) |

## メソッド詳細

### new

[コード例を見る](../../examples/codec_ogg/OggMuxer.md#new)

```rust
pub fn new(writer: W, options: OggMuxOptions) -> Self
```

指定した [OggMuxOptions](./types/OggMuxOptions.md) で `OggMuxer` を構築します。

- **引数**：
  - `writer: W`（`W: CodecWrite`）— 出力先ライター
  - `options: OggMuxOptions` — シリアル番号・最大ペイロード長・クォータ設定
- **戻り値**：初期化された `OggMuxer<W>`

### with_default_options

[コード例を見る](../../examples/codec_ogg/OggMuxer.md#with_default_options)

```rust
pub fn with_default_options(writer: W) -> Self
```

`OggMuxOptions::new()`（シリアル番号 `1`・最大ペイロード `4_096` バイト）を適用して構築します。

- **引数**：`writer: W`（`W: CodecWrite`）— 出力先ライター
- **戻り値**：初期化された `OggMuxer<W>`

### pages_written

[コード例を見る](../../examples/codec_ogg/OggMuxer.md#pages_written)

```rust
pub const fn pages_written(&self) -> u64
```

これまでに書き出された Ogg ページの総数を返します（連鎖ストリームを跨いで累積されます）。

### packets_written

[コード例を見る](../../examples/codec_ogg/OggMuxer.md#packets_written)

```rust
pub const fn packets_written(&self) -> u64
```

これまでに書き出された論理パケットの総数を返します（連鎖ストリームを跨いで累積されます）。

### bytes_written

[コード例を見る](../../examples/codec_ogg/OggMuxer.md#bytes_written)

```rust
pub const fn bytes_written(&self) -> u64
```

これまでに書き出された総バイト数（ヘッダ・セグメントテーブル・ボディ合計）を返します。

### is_finished

[コード例を見る](../../examples/codec_ogg/OggMuxer.md#is_finished)

```rust
pub const fn is_finished(&self) -> bool
```

現在の論理ストリームが EOS 確定済みであるかを返します。

### stream_serial

[コード例を見る](../../examples/codec_ogg/OggMuxer.md#stream_serial)

```rust
pub const fn stream_serial(&self) -> u32
```

現在の論理ビットストリームのシリアル番号を返します。

### writer_mut

[コード例を見る](../../examples/codec_ogg/OggMuxer.md#writer_mut)

```rust
pub fn writer_mut(&mut self) -> &mut W
```

内部ライター `W` への可変参照を返します。

### into_inner

[コード例を見る](../../examples/codec_ogg/OggMuxer.md#into_inner)

```rust
pub fn into_inner(self) -> W
```

`OggMuxer` を消費し、内部ライター `W` を返却します。

### begin_chained_stream

[コード例を見る](../../examples/codec_ogg/OggMuxer.md#begin_chained_stream)

```rust
pub fn begin_chained_stream(&mut self, new_stream_serial: u32) -> CodecResult<()>
```

EOS 確定済みの論理ストリームに続けて、新しいシリアル番号による連鎖ストリーム（Chained Ogg）を開始します。`page_sequence`・BOS/EOS フラグ・保留バッファのみがリセットされ、累積統計値は保持されます。

- **引数**：`new_stream_serial: u32` — 直前とは異なる新しいシリアル番号
- **主なエラー**：
  - `NotFinalized` — 現在のストリームが未 EOS
  - `InvalidParameter` — `new_stream_serial` が直前のシリアル番号と同一

### write_bos_packet

[コード例を見る](../../examples/codec_ogg/OggMuxer.md#write_bos_packet)

```rust
pub fn write_bos_packet(&mut self, payload: &[u8], granule_position: i64) -> CodecResult<()>
```

論理ストリーム先頭の BOS パケットを書き込み、完了直後に必ずページを即時フラッシュします。

- **引数**：
  - `payload: &[u8]` — BOS パケットペイロード
  - `granule_position: i64` — 完了 Granule Position（通常は `0`）
- **主なエラー**：
  - `InvalidParameter` — 同一論理ストリームで BOS を既に書き込み済み
  - `QuotaExceeded` — 総出力バイト数がクォータ上限を超過

### write_bos_eos_packet

[コード例を見る](../../examples/codec_ogg/OggMuxer.md#write_bos_eos_packet)

```rust
pub fn write_bos_eos_packet(&mut self, payload: &[u8], granule_position: i64) -> CodecResult<()>
```

BOS と EOS の両フラグを立てた 1 パケット完結の論理ストリームを書き込み、即座に確定します。

- **引数**：
  - `payload: &[u8]` — 単一パケットペイロード
  - `granule_position: i64` — 完了 Granule Position
- **主なエラー**：
  - `InvalidParameter` — BOS を既に書き込み済み
  - `QuotaExceeded` — 総出力バイト数がクォータ上限を超過

### write_header_packet

[コード例を見る](../../examples/codec_ogg/OggMuxer.md#write_header_packet)

```rust
pub fn write_header_packet(&mut self, payload: &[u8]) -> CodecResult<()>
```

コメント・セットアップ等のヘッダパケットを `granule_position = 0`・`is_eos = false` で書き込み、完了直後にページを即時フラッシュします。

- **引数**：`payload: &[u8]` — ヘッダパケットペイロード
- **主なエラー**：`InvalidParameter`（BOS 未書込）、`AlreadyFinalized`（EOS 確定済み）、`QuotaExceeded`

### write_packet

[コード例を見る](../../examples/codec_ogg/OggMuxer.md#write_packet)

```rust
pub fn write_packet(
    &mut self,
    payload: &[u8],
    granule_position: i64,
    is_eos: bool,
) -> CodecResult<()>
```

通常パケットまたは終端 EOS パケットを 255 レーシング規則に従って保留バッファへ追加します。`max_page_payload_bytes` やセグメント数上限 255 を超える箇所では自動でページがフラッシュされ、`is_eos = true` の場合は完了直後に強制フラッシュしてストリームを EOS 確定します。

- **引数**：
  - `payload: &[u8]` — パケットペイロード
  - `granule_position: i64` — このパケット完了時の Granule Position
  - `is_eos: bool` — 論理ストリーム終端パケットかどうか
- **主なエラー**：`InvalidParameter`（BOS 未書込）、`AlreadyFinalized`（EOS 確定済み）、`QuotaExceeded`

### flush_page

[コード例を見る](../../examples/codec_ogg/OggMuxer.md#flush_page)

```rust
pub fn flush_page(&mut self) -> CodecResult<()>
```

保留中のセグメントおよびボディを即座に 1 ページとして書き出し、内部ライターの `flush_bytes()` を呼び出します。保留データが空の場合は何もしません。

- **主なエラー**：`QuotaExceeded`（総出力サイズ上限超過）、I/O 書込エラー
