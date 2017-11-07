開発環境構築 Mac編
### パッケージ管理ツール
1. Homebrewインストール
    ```
    >
    ```
  
### コマンドプロンプトの設定
1. Linuxコマンド群のインストール
    > 全ユーザー共通用にsudoもインストール
    ```
    > scoop install sudo
    > sudo scoop install gow --global
    ```
  
### gitインストール
1. gitクライアント
    ```
    sudo scoop install git --global
    ```

### Node.jsインストール
1. Node v6.11.5インストール
    > nvmインストール後、nodeのインストールでエラーとなる場合はコマンドプロンプトを再起動する  
    ```
    > scoop install nvm
    > nvm install 6.11.5
    ```

### yarnインストール
1. npm互換のパッケージ管理ツールyarnインストール
    ```
    npm install -g yarn
    ```

### その他インストール
1. PostgreSQL
1. [vs code](https://code.visualstudio.com)

