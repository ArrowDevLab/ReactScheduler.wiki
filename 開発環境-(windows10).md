# 開発環境構築 Windows10編  
## パッケージ管理  
### Scoopインストール
1. 実行ポリシー変更  
Windows PowerShellを起動し下記コマンドを実行
```
PS> set-executionpolicy unrestricted -s cu
PS> iex (new-object net.webclient).downloadstring('https://get.scoop.sh')
```
ポリシー変更の警告が表示されるので「Y」を入力する  
