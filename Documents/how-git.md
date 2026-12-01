**結論：流れはだいたい合ってる。ただ、確認してほしいことが3つあるよ。**

1. Submit Contentが**pushまでやるか**はプラグインによって違う。
2. SubmitはContent中心だから、`Config`や`.gitignore`は**git側**でコミットする。
3. 最初のアセットをコミットする前に、`.gitignore`と**Git LFS**が入ってるか確かめる（今ここが一番大事）。

## 1. Submit Contentは、commitだけ？pushまで？

プラグインで挙動が違うよ。

- ProjectBorealis版のGitプラグインは、Submitするとローカルコミットを作ってpushし、ファイルロックも解除する。
- 元になったプラグインは、Sync（pull）とpushが別のコマンドになっている。

エディタ内蔵のGitプラグインがどちらの挙動かは確認できなかった。**最初のSubmitのあとに`git status -sb`を打って**、`ahead 1`と出たらpush漏れだよ。

ちなみにUE5.2で、Source Controlの名前がRevision Controlに変わった。古い記事はSource Controlで書かれてるから、読み替えてね。

## 2. Submitの対象はContent中心

エディタのSubmitダイアログは、Contentフォルダの変更しか出てこないようだ（プロジェクトのルートに作ったファイルは出なかったという報告がある）。だから、`Config/`や`.uproject`、`.gitignore`、`.gitattributes`は、**GitHub Desktopやgitコマンドでコミット**するのが安全だよ。

## 3. 最初のコミット前の確認

コミットしていいのは、Config、Content、Source、.uprojectなどだけ。Binaries、DerivedDataCache、Intermediate、Savedは入れちゃだめ。

`.uasset`や`.umap`はバイナリだから、普通のGitだと履歴が膨らむ。ゲーム開発では大きなバイナリが大量に出るから、Git LFSで管理するのが一般的。テンプレは`MOZGIII/ue5-gitignore`に、.gitignoreと.gitattributesのセットがあるから、それを使うのがおすすめ。

今の状態を確認するコマンド：

```bash
git lfs ls-files      # .uasset / .umap が出ればLFS設定OK（空なら未設定）
git status -sb        # ahead/behind の確認。Saved/ など生成物が出ないか
git check-ignore -v Saved Intermediate Binaries DerivedDataCache
```

もしLFS未設定のまま`.uasset`をすでにコミットしてたら、まだ小さいうちに直すのが楽だよ。`git lfs migrate import`で履歴を書き換えるか、いっそリポジトリを作り直す。ひとりで使うリポジトリなら問題ないはず。GitHubのLFS無料枠には容量と帯域の上限があるから、Starter Contentを入れないとか、不要なMixamo素材を置かないで軽く保つのがいいよ。

## 4. 運用ルール

| 場面 | やること |
|---|---|
| 作業開始 | pull（Sync）してからエディタを開く |
| 作業終了 | Submitして、pushされたか確認 |
| 2台で作業する | 同じアセットを同時に編集しない（`.uasset`はマージできない） |
| マイルストーン完了 | **タグを打つ**（`M0`、`M1`…）。前の計画と対応するから、壊したら戻れる |

Gitがゲーム開発の主流になったのは最近の話で、長いあいだはPerforceが標準だった。巨大なバイナリを排他ロックで編集する運用に強いからね。ひとり開発ならGit＋LFSで十分だよ。

まずは上の3つのコマンドの結果を見せてくれたら、そこから次の手を考えられるよ。