[サンプル集トップ](../index.md) > codec_vorbis ｜ [仕様リファレンスへ戻る](../../docs/codec_vorbis/index.md)

# codec_vorbis コード例一覧

`codec_vorbis` ドメインの全公開 API に対する Panic-Free・添字ゼロ・`#![no_std]` 対応の実践コード例集です。

- **ライセンス**: `MITNC-1.0 OR Commercial`（デュアルライセンス）
- **必要 Feature**: `dotrs-audio-codec`: `vorbis`（ファイル I/O は追加で `fs`） / `dotrs-audio`: `codec-vorbis`（ファイル I/O は追加で `fs`）

## 主役コード例ページ

| ページ | 内容 | 仕様 |
| :--- | :--- | :--- |
| [VorbisDecoder](./VorbisDecoder.md) | ストリーミング復号・シーク・ループタグ・メタデータ取得（23 例） | [仕様](../../docs/codec_vorbis/VorbisDecoder.md) |
| [VorbisEncoder](./VorbisEncoder.md) | ストリーミング符号化・短縮エイリアス `VorbisEncoder`（15 例） | [仕様](../../docs/codec_vorbis/VorbisEncoder.md) |
| [VorbisDecodeHelpers](./VorbisDecodeHelpers.md) | バイト列・ファイル一括復号・ブリッジ関数群（11 例） | [仕様](../../docs/codec_vorbis/VorbisDecodeHelpers.md) |
| [VorbisEncodeHelpers](./VorbisEncodeHelpers.md) | バイト列・ファイル一括符号化・ブリッジ関数群（10 例） | [仕様](../../docs/codec_vorbis/VorbisEncodeHelpers.md) |
| [VorbisBitIo](./VorbisBitIo.md) | LSB-first ビット I/O および §9.2 数値変換ヘルパー（27 例） | [仕様](../../docs/codec_vorbis/VorbisBitIo.md) |
| [VorbisMdctAndWindow](./VorbisMdctAndWindow.md) | MDCT / IMDCT・スロープ窓・Overlap-Add・過渡検出（20 例） | [仕様](../../docs/codec_vorbis/VorbisMdctAndWindow.md) |
| [VorbisFloorResidueCoupling](./VorbisFloorResidueCoupling.md) | Floor 1 / Residue 符号化・ステレオ結合・ヘッダ生成（21 例） | [仕様](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md) |
| [VorbisConstants](./VorbisConstants.md) | 全 22 定数の参照・整合確認 | [仕様](../../docs/codec_vorbis/VorbisConstants.md) |

## 補助型コード例ページ（`types/`）

- [VorbisDecodeOptions](./types/VorbisDecodeOptions.md) — `VorbisDecodeOptions`, `VorbisDecodedAudio`
- [VorbisEncodeOptions](./types/VorbisEncodeOptions.md) — `VorbisBlockMode`, `VorbisEncodeOptions`
- [VorbisCommentAndLoop](./types/VorbisCommentAndLoop.md) — `VorbisCommentEntry`, `VorbisLoopInfo`, `VorbisComment`
- [VorbisIdentAndSetup](./types/VorbisIdentAndSetup.md) — `VorbisIdentHeader`, `VorbisSetup`, `VorbisMode`
- [VorbisCodebook](./types/VorbisCodebook.md) — `VorbisLookupType`, `VorbisCodebook`, `EncCodebook`
- [VorbisFloorTypes](./types/VorbisFloorTypes.md) — `VorbisFloor`, `VorbisFloor0`, `VorbisFloor1`
- [VorbisResidueTypes](./types/VorbisResidueTypes.md) — `VorbisResidueType`, `VorbisResidue`
- [VorbisMappingTypes](./types/VorbisMappingTypes.md) — `VorbisCouplingStep`, `VorbisMapping`
