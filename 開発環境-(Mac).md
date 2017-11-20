開発環境構築 Mac編
### パッケージ管理ツール
1. Homebrewインストール
    ```
    $ ruby -e "$(curl -fsS http://gist.github.com/raw/323731/install_homebrew.rb)”
    $ brew update
    ```
  
### gitインストール
1. gitクライアント
    ```
    $ brew install git
    ```

### Node.jsインストール
1. Node v6.11.5インストール
    ```
    $ brew install nvm
    $ nvm install 6.11.5
    ```

### yarnインストール
1. npm互換のパッケージ管理ツールyarnインストール
    ```
    $ npm install -g yarn
    ```

### Docker環境
* [VirtualBox](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html?ssSourceSiteId=otnjp)インストール
* Dockerインストール
    ```
    > brew install docker docker-compose docker-machine
    ```
* docker-machine の作成
    ```
    > docker-machine create --driver virtualbox dev01
    ```

### その他インストール
1. [vs code](https://code.visualstudio.com)

1. [sourcetree](https://ja.atlassian.com/software/sourcetree)
