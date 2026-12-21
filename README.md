# update-forgejo

systemd で動かしているバイナリ版 Forgejo を安全にアップデート・ロールバックするためのスクリプトです。

## 機能

- Codeberg のリリース一覧から最新バージョンを調べ、バイナリを取得して SHA-256 を検証
- サービスを止めて `forgejo dump` でバックアップしてから入れ替え、再起動
- 1 世代前のバイナリを `/usr/local/bin/forgejo.prev` に保存
- 再起動後のヘルスチェック（`http://127.0.0.1:3000/api/healthz`）に失敗した場合、同じメジャーバージョン内の更新なら自動で前のバージョンへロールバック
- 入れ替え前に失敗・中断した場合は、元のバージョンのまま起動し直す
- `flock` による二重起動防止

## 前提

- x86_64 の Linux（`curl`, `sha256sum`, `flock`, `su`, `systemctl`）。root で実行
- 公式手順どおりの構成（`/usr/local/bin/forgejo`, `/etc/forgejo/app.ini`, `/var/lib/forgejo`, ユーザー `git`, `forgejo.service`）
- `codeberg.org` へ IPv4 で接続できること（`curl -4` を使用）

## セットアップ

サーバー上で root として配置します。

```bash
install -o root -g root -m 0755 update-forgejo /usr/local/bin/update-forgejo
```

## 使い方

```bash
update-forgejo            # 今のメジャーバージョンの最新版へ更新
update-forgejo --check    # 現在のバージョンと最新版を確認するだけ
update-forgejo 18.0.0     # バージョンを指定して更新（メジャー更新は指定が必須）
update-forgejo --rollback # 1 つ前のバイナリへ戻す（同じメジャーバージョン内のみ）
```

## 注意事項

- **メジャー更新は自動でも `--rollback` でも戻せません。** データベースの形式が変わるためです。事前にリリースノートを確認し、VM やコンテナのスナップショットを取ってください。
- 更新中は Forgejo が止まります。その間の webhook は送られません。
- バックアップは `/var/backups/forgejo` に毎回増え、自動では消えません。秘密情報を含むので取り扱いに注意してください。
- パスやサービス名はスクリプト先頭の定数で変更できます。
