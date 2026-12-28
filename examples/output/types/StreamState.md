[サンプル集トップ](../../index.md) > [output](../index.md) > StreamState ｜ [仕様リファレンスへ戻る](../../../docs/output/types/StreamState.md)

# StreamState コード例

## basic_usage

[仕様を見る](../../../docs/output/types/StreamState.md)

`StreamState` の全 5 バリアントと別名定数 `StreamState::Playing`（`Running` と同一値）を扱う例です。

```rust
use dotrs_audio::StreamState;

pub const fn describe_state(state: StreamState) -> &'static str {
    match state {
        StreamState::Playing => "running",
        StreamState::Paused => "paused",
        StreamState::Reconnecting => "reconnecting",
        StreamState::Disconnected => "disconnected",
        StreamState::Closed => "closed",
    }
}

pub const fn is_playing_alias_equal() -> bool {
    matches!(StreamState::Playing, StreamState::Running)
}
```
