

# PowerShellをインストールする
[PowerShellインストール](https://learn.microsoft.com/ja-jp/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.5#install-powershell-using-winget-recommended)
## 最新のバージョンを検索する
```
winget search Microsoft.PowerShell
```
## インストールする
```
winget install --id Microsoft.PowerShell --source winget
```

# Wsl上にUbuntuをインストールする
[wslインストール](https://learn.microsoft.com/ja-jp/windows/wsl/install)

## Ubuntuインストール
```
wsl.exe --install Ubuntu-24.04
```
※オンラインストアからダウンロードできるディストリビューションを検索するコマンド
```
wsl.exe --list --online
```
## ホストマシンのwindowsのエクスプローラーからUbuntuのディレクトリにアクセスする
Ubuntu上で実行する
```
explorer.exe .
```

# Dockerをインストールする
[Dockerインストール](https://docs.docker.com/engine/install/ubuntu/)
## インストールする
```
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```
## 主要なコンポーネントをインストールする
```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
## 動作確認
```
sudo docker run hello-world
```
## dockerグループにユーザーを追加
```
sudo usermod -aG docker $USER
```
