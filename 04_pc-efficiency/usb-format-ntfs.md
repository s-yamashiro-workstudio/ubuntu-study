# Windowsで認識されないUSBをLinuxコマンドでNTFS初期化する手順

## 発生した問題と原因
- **問題:** UbuntuでFAT32フォーマットした32GBのUSBメモリが、Windows側でデバイスとしては認識されるもののドライブとして開けない。
- **原因:** パーティションの形式やIDがWindows標準と異なり、ドライブ文字が自動割り当てされなかったため。
- **解決策:** Windows標準の **NTFS形式** でパーティションとファイルシステムを作り直す。

## 実行コマンド一覧（デバイスが `/dev/sdb` の場合）

### 1. デバイス名と状態の確認
```bash
lsblk -f
```
*(※内蔵SSD `/dev/sda` と間違えないよう、容量やマウント先を必ず確認する)*

### 2. アンマウントと既存情報の完全消去
```bash
sudo umount /dev/sdb1
sudo wipefs -a /dev/sdb
```

### 3. Windows標準（MBR / NTFS）のパーティション作成
```bash
sudo parted /dev/sdb --script mklabel msdos
sudo parted /dev/sdb --script mkpart primary ntfs 1MiB 100%
```

### 4. NTFS形式でクイックフォーマット
```bash
sudo mkfs.ntfs -f -L USB_DATA /dev/sdb1
```
*(※ `-f` はクイックフォーマット、`-L` はボリューム名の指定)*

### 5. 確認と安全な取り外し（電源オフ）
```bash
lsblk -f
udisksctl power-off -b /dev/sdb
```
