チームでの基本的な流れ（修正）:

１．作業開始前 (毎回): まず main ブランチに移動し、git pull（VSCodeの同期ボタン）を実行して、相手の変更をすべて取り込み、ローカルを最新の状態にします。

git checkout main

git pull

２．ブランチ作成: 自分が担当する機能のブランチを作成します。

（例: feature/player-move）

git checkout -b feature/player-move

３．コーディング: 自分のブランチで集中してコードを書き、add, commit します。

git add . (ファイル指定なら例: git add main.c)

git commit -m "変更内容"

４．プッシュ: キリが良くなったら、自分の作業ブランチをGitHubにプッシュします。

git push origin feature/player-move

４．プルリクエスト (Pull Request): GitHub上で、自分のブランチ (feature/player-move) から main ブランチへの「プルリクエスト」を作成します。 これは「私の変更（ジャンプ機能）が完成したので、main に合体（マージ）してください」というレビュー依頼です。

５．レビューとマージ: もう一人の友人（または自分）がプルリクエストを見て、コード内容に問題がなければ、GitHub上で「Merge (マージ)」ボタンを押します。これで初めて、変更が main ブランチに反映されます。