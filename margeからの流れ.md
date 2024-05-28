1. masterブランチに移動
2. mergeをする（github） 
3. git fetch --allをする

-- そこから特定のブランチを切って作業をする場合　--
1. git checkout -b 新しいブランチ名 で新しいブランチを作成・移動する

-- cherry-pickでほかのブランチのコミット内容を取り込むとき --
1. git chryy-pick 取り込みたいコミットのハッシュ(4桁で十分)でコミット内容を取り込む
2. git pushでgithubに反映される（pushしたくないときはgit push -f）

-- コミットを削除する --
1. git reset --hardで一つ削除
2. git reset ハッシュでそのハッシュの直前のコミットまで削除
3. git pushする 

