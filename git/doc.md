# GitHubリモート接続
## 名前、メールアドレス設定
```
git config --global user.email "メールアドレス"
git config --global user.name "名前"
```
## リモートリポジトリ設定
```
git remote add origin <リモートリポジトリ>
```
## sshキー存在確認
```
ls ~/.ssh/id_*.pub
```
## sshキー登録 ※なければ
```
ssh-keygen -t ed25519 -C "メールアドレス"
cat ~/.ssh/id_ed25519.pub
# GitHubの「SSH and GPG keys」に公開鍵を登録
```
## 接続確認
```
ssh -T git@github.com
```