[仕様トップ](../../index.md) > [mixer](../index.md) > VoiceStealPolicy ｜ [この型のコード例一覧へ](../../../examples/mixer/types/VoiceStealPolicy.md)

# VoiceStealPolicy

ボイスプール（シンセボイス／PCM クリップボイス）が満杯の状態で新規発音要求が届いたときのボイススチール方針を指定する列挙型です。

* **再エクスポート：** `dotrs_audio::VoiceStealPolicy` / `dotrs_audio::mixer::VoiceStealPolicy`
* **定義元：** `crates/dotrs-audio/src/mixer/voice_pool.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum VoiceStealPolicy {
    #[default]
    StealOldest,
    StealQuietest,
    RejectNew,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`
* **既定値：** `VoiceStealPolicy::StealOldest`

## バリアント一覧

| バリアント | 満杯時の動作 | 同値時のタイブレーク |
| :--- | :--- | :--- |
| `StealOldest` | 新規発音の `priority` 以下で、発音経過サンプル数が最長のボイスを奪う（既定） | 発音通し番号（`order`）が小さい（より古い）ボイスを優先 |
| `StealQuietest` | 新規発音の `priority` 以下で、現在の振幅／エンベロープ×フェード係数が最小のボイスを奪う | 発音通し番号（`order`）が小さい（より古い）ボイスを優先 |
| `RejectNew` | 空きスロットが無ければ新規発音を見送り、`None` を返す | 該当なし |

> [!NOTE]
> `StealOldest` と `StealQuietest` のいずれでも、既存ボイスの `priority` が新規発音の `priority` より厳密に高い場合はスチール対象から除外されます。全ボイスが新規より高優先度であれば発音要求は `None` を返します。

## 関連型・リンク

* [`AudioMixerOptions`](../AudioMixerOptions.md) — `with_steal_policy`
* [`VoicePlayParams`](./VoicePlayParams.md) — `with_priority`
* [`VoiceHandle`](./VoiceHandle.md) — スロット再利用時の世代保護
