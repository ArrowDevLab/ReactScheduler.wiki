## GitHub利用によるチーム開発の手順  
### ブランチ  

| ブランチ名  | 用途  |
| ---------- | ---------- |
| master  | 本番稼働しているモジュールの格納先ブランチ  |
| develop  | 開発中モジュールのマージ先ブランチ  |
| issueブランチ  | Issue単位に開発を行うブランチ  |
| hotfix  | 緊急リリース用のブランチ  |
  
### 開発フロー  
1. 開発者はdevelopブランチのcloneをローカルに作成する。  
1. リモートリポジトリにissueブランチを作成する。
1. Issueブランチには頻繁にローカルブランチの変更内容をpushする。  
1. コードレビューを受ける場合はissueブランチをdevelopに向けてPullRequestする。  
    * PullRequestを送る際は競合が無いこと。  
    * PullRequestのコメントには対応するIssue番号を記載する。  
1. レビューOKの場合はmasterにマージされます。
1. レビューNGの場合、PullRequestは差し戻されます。
    * issueブランチに指摘内容を反映したらpull-requestにコメントを記載する。
