# stackchan-ruby-server-rocm

[stackchan-ruby-server](https://github.com/C4N4242/stackchan-ruby-server) が使う推論
バックエンド(Ollama / faster-whisper)を、Tailscaleネットワーク上の別マシン
((redacted host), AMD Radeon RX 9070 XT / ROCm)で動かすためのdocker-compose構成。

ラップトップ単体でOllama/faster-whisperをGPU実行すると電力ブラウンアウトが発生したため、
推論だけをこのマシンに逃がしている。`stackchan-ruby-server`の`api`サービス
(FastAPIオーケストレータ)やVOICEVOXはここには含まれず、引き続きラップトップ側で動く。

## 機能・構成

- `ollama`: `ollama/ollama:rocm`イメージ。gfx1201(RDNA4)をネイティブサポートしているため
  `HSA_OVERRIDE_GFX_VERSION`は不要
- `faster-whisper`: `fedirz/faster-whisper-server:latest-cpu`でCPU推論
- 両サービスとも、このホスト自身のTailscale IPにバインドしてポート公開。ラップトップからは
  Tailscale経由でのみアクセス可能(パブリックインターネットには公開されない)。
  以下`100.100.100.100`は例示用のダミー値なので、実際のIPに置き換えること

## 使い方(How to Use)

### 必要環境

- AMD GPU + ROCmが利用可能なLinuxホスト(`/dev/kfd` `/dev/dri`を使用)
- Docker / Docker Compose
- Tailscale(このホストと`stackchan-ruby-server`を動かすマシンが同じtailnetにいること)

### デプロイ

```sh
docker compose up -d
```

初回は`ollama`コンテナに使いたいモデルをpullする:

```sh
docker exec stackchan-ollama ollama pull qwen3.5:9b
```

### 動作確認

```sh
curl http://100.100.100.100:11434/          # "Ollama is running"
curl http://100.100.100.100:8178/health     # "OK"
```

### `stackchan-ruby-server`側の設定

`.env`で以下のように向ける:

```
OLLAMA_URL=http://100.100.100.100:11434
WHISPER_URL=http://100.100.100.100:8178
```

## 開発者向け情報

### GPUデバイスとグループ権限について

`group_add`にホスト側の`render`/`video`グループの**数値GID**を直接指定している。
これはコンテナの`/etc/group`に`render`/`video`という名前のグループが定義されて
いないため。ホスト側のGIDは環境によって異なるので、別のホストにデプロイする場合は
`getent group render video`で確認して書き換えること。

### 応答が遅い場合

Qwen3系などの「思考モード」対応モデルは、モード有効時は応答生成にかなり時間がかかる
(実測: qwen3.5:9bで思考モード有効時9.9秒 → `"think": false`指定で1.1秒)。
`think`パラメータの指定は呼び出し側(`stackchan-ruby-server`の`api/main.py`)が行う。

### リモート(このホスト)への反映

このリポジトリは、デプロイ先ホスト自身の`~/stackchan-ruby-server-rocm`でも
直接gitリポジトリとして管理されている(`git remote -v`で`production`として登録)。
手元で変更してコミットしたら:

```sh
git push production master   # デプロイ先ホストへ直接反映
git push origin master       # GitHubへも反映
```

## ライセンス

MIT License
