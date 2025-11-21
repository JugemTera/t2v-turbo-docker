# T2V-Turbo Docker コマンド集

このドキュメントでは、T2V-TurboをDockerで使用するためのコマンド集を提供します。

## 前提条件

- Docker がインストールされていること
- NVIDIA Docker（nvidia-docker2）がインストールされていること
- NVIDIA GPU ドライバがインストールされていること

## ディレクトリ構造

```
/home/aisl/study/
├── t2v-turbo-docker/     # このリポジトリ
│   ├── docker-shell/
│   │   ├── Dockerfile
│   │   └── DOCKER_COMMANDS.md
│   └── ...
└── dataset/              # 学習用データセット（コンテナから /dataset としてアクセス可能）
```

## 1. Dockerイメージのビルド

リポジトリのルートディレクトリから以下のコマンドを実行します：

```bash
cd /home/aisl/study/t2v-turbo-docker
docker build -t t2v-turbo:latest -f docker-shell/Dockerfile .
```

### ビルドオプション

- `-t t2v-turbo:latest`: イメージ名とタグを指定
- `-f docker-shell/Dockerfile`: Dockerfileのパスを指定
- `.`: ビルドコンテキスト（カレントディレクトリ）

### ビルド確認

```bash
docker images | grep t2v-turbo
```

## 2. コンテナの作成と起動

### 基本的な起動コマンド

```bash
docker run --gpus all \
  --name t2v-turbo-container \
  -v /home/aisl/study/dataset:/dataset \
  -v /home/aisl/study/t2v-turbo-docker:/workspace \
  --shm-size=16g \
  -it t2v-turbo:latest
```

### パラメータ説明

- `--gpus all`: すべてのGPUを使用可能にする
- `--name t2v-turbo-container`: コンテナ名を指定
- `-v /home/aisl/study/dataset:/dataset`: ホストのdatasetディレクトリをコンテナの/datasetにマウント
- `-v /home/aisl/study/t2v-turbo-docker:/workspace`: ホストのリポジトリをコンテナの/workspaceにマウント（コード編集をホストで行う場合）
- `--shm-size=16g`: 共有メモリサイズを16GBに設定（DataLoaderでのエラーを防ぐため）
- `-it`: インタラクティブモードでTTYを有効化
- `t2v-turbo:latest`: 使用するイメージ名

### 特定のGPUのみ使用する場合

```bash
docker run --gpus '"device=0,1"' \
  --name t2v-turbo-container \
  -v /home/aisl/study/dataset:/dataset \
  -v /home/aisl/study/t2v-turbo-docker:/workspace \
  --shm-size=16g \
  -it t2v-turbo:latest
```

### バックグラウンドで起動する場合

```bash
docker run --gpus all \
  --name t2v-turbo-container \
  -v /home/aisl/study/dataset:/dataset \
  -v /home/aisl/study/t2v-turbo-docker:/workspace \
  --shm-size=16g \
  -dit t2v-turbo:latest
```

## 3. コンテナの管理

### コンテナ一覧の確認

```bash
docker ps -a
```

### 起動中のコンテナに接続

```bash
docker exec -it t2v-turbo-container /bin/bash
```

### 停止したコンテナを再起動

```bash
docker start t2v-turbo-container
docker exec -it t2v-turbo-container /bin/bash
```

### コンテナの停止

```bash
docker stop t2v-turbo-container
```

### コンテナの削除

```bash
docker rm t2v-turbo-container
```

### コンテナの強制削除（起動中でも削除）

```bash
docker rm -f t2v-turbo-container
```

## 4. データセットの確認

コンテナ内でdatasetディレクトリが正しくマウントされているか確認：

```bash
# コンテナ内で実行
ls -la /dataset
```

## 5. モデルのダウンロード

コンテナ内で必要なモデルをダウンロードします：

```bash
# コンテナ内で実行
cd /workspace

# VideoCrafter2 モデル
wget -P model_cache/ https://huggingface.co/VideoCrafter/VideoCrafter2/resolve/main/model.ckpt

# T2V-Turbo-v2 (with MG)
wget -P model_cache/ https://huggingface.co/jiachenli-ucsb/T2V-Turbo-v2/resolve/main/unet_mg.pt

# InternVideo2 CLIP モデル (学習用)
# ※大容量ファイルのため、git-lfsを使用するか直接ダウンロード
```

## 6. 学習の実行

### T2V-Turbo-v2 の学習

```bash
# コンテナ内で実行
cd /workspace
bash train_t2v_turbo_v2.sh
```

### T2V-Turbo-v1 の学習

```bash
# コンテナ内で実行
cd /workspace
bash train_t2v_turbo_v1.sh
```

### 学習コマンドの編集

学習用のシェルスクリプトを編集して、データセットのパスなどを調整してください：

```bash
# コンテナ内で実行
vim train_t2v_turbo_v2.sh
```

データセットパスの例：
```bash
--train_shards_path_or_url /dataset/your_training_data.csv
```

## 7. 推論の実行

### Gradio アプリの起動

```bash
# コンテナ内で実行
cd /workspace
python app.py \
  --unet_dir model_cache/unet_mg.pt \
  --base_model_dir model_cache/model.ckpt \
  --version v2 \
  --motion_gs 0.0
```

### ポートフォワーディング付きでコンテナを起動

Gradioアプリにブラウザからアクセスする場合：

```bash
docker run --gpus all \
  --name t2v-turbo-container \
  -v /home/aisl/study/dataset:/dataset \
  -v /home/aisl/study/t2v-turbo-docker:/workspace \
  --shm-size=16g \
  -p 7860:7860 \
  -it t2v-turbo:latest
```

その後、ブラウザで `http://localhost:7860` にアクセス

## 8. ログとモニタリング

### コンテナのログを確認

```bash
docker logs t2v-turbo-container
```

### リアルタイムでログを表示

```bash
docker logs -f t2v-turbo-container
```

### GPU使用状況の確認

```bash
# コンテナ内で実行
nvidia-smi
```

### リソース使用状況の確認

```bash
docker stats t2v-turbo-container
```

## 9. トラブルシューティング

### 共有メモリエラーが発生する場合

`--shm-size`を増やしてください：

```bash
docker run --gpus all --shm-size=32g ...
```

### GPUが認識されない場合

NVIDIA Dockerが正しくインストールされているか確認：

```bash
docker run --rm --gpus all nvidia/cuda:11.8.0-base-ubuntu22.04 nvidia-smi
```

### ディスク容量不足の場合

不要なイメージやコンテナを削除：

```bash
# 停止中のコンテナを削除
docker container prune

# 未使用のイメージを削除
docker image prune -a

# 全ての未使用リソースを削除
docker system prune -a
```

## 10. 開発ワークフロー

### ホスト側でコード編集、コンテナで実行

1. ホスト側でコードを編集
2. コンテナはマウントされているため、変更が即座に反映される
3. コンテナ内で実行

```bash
# ホスト側
cd /home/aisl/study/t2v-turbo-docker
vim train_t2v_turbo_v2.sh

# コンテナ内（別ターミナル）
docker exec -it t2v-turbo-container /bin/bash
cd /workspace
bash train_t2v_turbo_v2.sh
```

## 11. イメージのバックアップとエクスポート

### イメージの保存

```bash
docker save t2v-turbo:latest | gzip > t2v-turbo-latest.tar.gz
```

### イメージの読み込み

```bash
docker load < t2v-turbo-latest.tar.gz
```

## 12. よく使うコマンドのエイリアス

以下を `~/.bashrc` または `~/.zshrc` に追加すると便利です：

```bash
alias t2v-build='cd /home/aisl/study/t2v-turbo-docker && docker build -t t2v-turbo:latest -f docker-shell/Dockerfile .'
alias t2v-run='docker run --gpus all --name t2v-turbo-container -v /home/aisl/study/dataset:/dataset -v /home/aisl/study/t2v-turbo-docker:/workspace --shm-size=16g -it t2v-turbo:latest'
alias t2v-exec='docker exec -it t2v-turbo-container /bin/bash'
alias t2v-start='docker start t2v-turbo-container && docker exec -it t2v-turbo-container /bin/bash'
alias t2v-stop='docker stop t2v-turbo-container'
alias t2v-rm='docker rm t2v-turbo-container'
```

エイリアス適用後：

```bash
source ~/.bashrc  # または source ~/.zshrc
```
