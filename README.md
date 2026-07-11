# stackchan-ruby-server-rocm

[stackchan-ruby-server](../stackchan-ruby-server) が使う推論バックエンド(Ollama /
faster-whisper)を、Tailscaleネットワーク上の別マシン((redacted host),
AMD Radeon RX 9070 XT / ROCm)で動かすためのdocker-compose構成。

ラップトップ単体でOllama/faster-whisperをGPU実行すると電力ブラウンアウトが
発生したため、推論だけをこのマシンに逃がしている。`stackchan-ruby-server`の
`api`サービス(FastAPIオーケストレータ)やVOICEVOXはここには含まれず、
ラップトップ側で動き続ける。

## 構成

- `ollama`: `ollama/ollama:rocm` イメージ。gfx1201(RDNA4)をネイティブサポート
  しているため `HSA_OVERRIDE_GFX_VERSION` は不要。`/dev/kfd` `/dev/dri` を
  デバイスとして渡し、`render`/`video` グループへの参加はホスト側のGIDを
  数値で直接指定している(コンテナの`/etc/group`に名前が定義されていないため)。
- `faster-whisper`: CPU推論(`fedirz/faster-whisper-server:latest-cpu`)。

両サービスとも `100.124.115.53`(Tailscale IP)にバインドしてポート公開。

## デプロイ

```
docker compose up -d
```

`stackchan-ruby-server` 側の `.env` で `OLLAMA_URL` / `WHISPER_URL` を
このマシンのTailscale IPに向けることで接続される。
