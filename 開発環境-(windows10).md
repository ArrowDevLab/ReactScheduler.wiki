## 開発環境構築 Windows10編    
### パッケージ管理ツール
* 実行ポリシー変更  
    Windows PowerShellを起動し下記コマンドを実行
    > ポリシー変更の警告が表示されるので「Y」を入力する  
    ```
    PS> set-executionpolicy unrestricted -s cu
    ```
* Scoopインストール
    ```
    PS> iex (new-object net.webclient).downloadstring('https://get.scoop.sh')
    ```
  
### コマンドプロンプトの設定
* Linuxコマンド群のインストール
    > 全ユーザー共通用にsudoもインストール
    ```
    > scoop install sudo
    > sudo scoop install gow --global
    ```
  
### gitインストール
* gitクライアント
    ```
    > sudo scoop install git --global
    ```

### Node.jsインストール
* Node v6.11.5インストール
    > nvmインストール後、nodeのインストールでエラーとなる場合はコマンドプロンプトを再起動する  
    ```
    > scoop install nvm
    > nvm install 6.11.5
    ```

### windows-build-toolsインストール
* node-gypコンパイル用にインストール
    ```
    > npm install --global windows-build-tools
    ```

### yarnインストール
* npm互換のパッケージ管理ツールyarnインストール
    ```
    > npm install -g yarn
    ```

### Docker環境
* [VirtualBox](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html?ssSourceSiteId=otnjp)インストール
* Dockerインストール
    ```
    > scoop install docker docker-compose docker-machine
    > scoop install openssh
    ```
* docker-machine の作成
    ```
    > docker-machine create --driver virtualbox dev01
    ```

## その他インストール
1. [vs code](https://code.visualstudio.com)

1. [sourcetree](https://ja.atlassian.com/software/sourcetree)