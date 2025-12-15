①Mainでの変更を一時避難させる

git stash push -m "作業内容"

②新しいブランチを作って切り替える

git switch -c 移動先の新しいブランチ名

③一時避難させたMainでの変更を取り出す

git stash　pop