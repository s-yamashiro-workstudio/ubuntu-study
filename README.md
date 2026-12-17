# MacBook Air 再生 & Ubuntu Server/Desktop 構築プロジェクト

Appleのサポートが終了した古いMacBook Airを廃棄せず、自力でバッテリーを交換した上でUbuntuを導入。ネットワーク・サーバ・セキュリティ学習用の実機環境として再生・構築した記録です。

---

## 1. 環境・スペック
* **ベース機**: Apple MacBook Air（サポート終了モデル）
* **ハードウェア改修**: 互換バッテリーへ自力換装
* **OS**: Ubuntu（Linux Kernel `7.0.0-44-generic`）

---

## 2. 直面した課題とトラブルシューティング（TOSHIBA製SSD認識問題）

### 発生した事象
ライブUSBからUbuntuインストーラーを起動した際、内蔵の **TOSHIBA製SSD** が認識されず、既存macOSの削除およびインストール先の指定ができない状態に陥った。

### 原因の切り分けと解決プロセス
AI（LLM）を活用して仮説検証を行い、標準的なデバイス再スキャンや単一のNVMeオプションでは認識しないことを確認。最終的に、Apple独自ハードウェアとLinuxカーネル間の**省電力制御・通信プロトコルの衝突**が原因であると特定し、以下の3つのカーネル起動パラメータを組み合わせることで認識に成功した。

* **`pcie_port_pm=off`**: PCIeポートの電源管理（省電力移行）を無効化し、起動直後にSSDが切断される現象を防止。
* **`intel_iommu=off`**: Apple独自コントローラとIntel IOMMU間のDMA通信エラーを回避。
* **`libata.force=noncq`**: ストレージコントローラとのコマンドキューイング（NCQ）の競合・タイムアウトを解消。

### 結果
上記パラメータをGRUB設定（`/etc/default/grub`）に永続化することで、起動ごとの安定したSSD認識を実現。既存のmacOS領域を完全に消去し、Ubuntuのクリーンインストールを完了した。

---

## 3. 今後の学習・拡張ロードマップ（LPIC / CCNA / セキュリティ）
このUbuntu実機環境をベースに、以下のインフラ・セキュリティ技術の実践とコード化を進める。
* [ ] **ネットワーク基礎**: `ip`, `ss`, `ping`, `traceroute` 等を用いた通信経路とルーティングの検証
* [ ] **セキュリティ強化**: UFW（ファイアウォール）のルール設計、SSH鍵認証の導入とrootログイン禁止設定
* [ ] **コンテナ・自動化**: Docker / Docker Compose によるローカルサーバ環境の構築と構成管理（IaC）
## 4. Docker・コンテナ環境の構築と基本操作（完了）

- **導入ツール**: `docker.io` / `docker-compose-v2`（一般ユーザー権限で実行できるよう `docker` グループへ追加済み）
- **実践した基本操作**:
  - イメージ（設計図）とコンテナ（実物）の仕組みを理解
  - `docker run hello-world` によるコンテナの生成・起動テスト
  - `docker images`（イメージ一覧）および `docker ps -a`（コンテナ一覧）による状態確認
  - `docker rm` による不要コンテナの削除と、イメージの再利用性を確認
## 5. セキュリティ設定（UFWファイアウォール有効化）

- **導入・設定ツール**: `ufw`（Uncomplicated Firewall）
- **適用した基本ポリシー**:
  - `sudo ufw default deny incoming`（外部からの不要な着信通信をすべて遮断）
  - `sudo ufw default allow outgoing`（内部からの発信通信をすべて許可）
  - `sudo ufw enable` により有効化（OS起動時の自動有効化も設定完了）
- **状態確認**: `sudo ufw status verbose` にて `アクティブ` および `ロギング: on (low)` を確認済み
## ネットワーク基礎コマンドの学習
- `ip a` : 自分のPCのIPアドレスやネットワーク窓口（wlp3s0, docker0など）を確認する
- `ping -c 4 8.8.8.8` : 相手（Google DNS）と通信がつながっているか確認する
- `ss -tuln` : 自分のPCで待ち受けているポート番号（53番DNS、80番HTTPなど）を確認する



---

## カテゴリ別マニュアル目次
- **Linux・サーバ (`01_linux-server`)**
- **ネットワーク (`02_network`)**
- **セキュリティ (`03_security`)**
- **日常のPC業務効率化 (`04_pc-efficiency`)**
  - [Windowsで認識されないUSBをLinuxコマンドでNTFS初期化する手順](./04_pc-efficiency/usb-format-ntfs.md)
