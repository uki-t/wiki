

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