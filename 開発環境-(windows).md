## 開発環境構築 Windows編    
### パッケージ管理ツール
* windows10以外の場合  
    [Windows PowerShell 3](https://www.microsoft.com/en-us/download/details.aspx?id=34595)をインストールする  
    > 再起動が必要  
    * 64bitの場合 Windows6.1-KB2506143-x64.msu 
    * 32bitの場合 Windows6.1-KB2506143-x86.msu  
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
    > sudo scoop install git-with-openssh --global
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

### テスト環境
* [VirtualBox](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html?ssSourceSiteId=otnjp)管理者権限でインストール 
* [Vagrant](https://www.vagrantup.com)インストール
    ```
    > vagrant plugin install vagrant-vbguest
    ```
* [DockerToolBox](https://github.com/docker/toolbox/releases)インストール  
    DockerToolBox内のVirtualBoxはバージョンが古いため選択しないこと  
    Docker KitematicはWindows10Homeエディションでは利用できないためインストール不要  
  
## その他インストール
1. [vs code](https://code.visualstudio.com)

1. [sourcetree](https://ja.atlassian.com/software/sourcetree)