# Git LFS 導入手順（未導入・保留中）

## 現在の方針

このプロジェクトでは **Git LFS を使わず、素の Git + `.gitignore` で運用している**。

理由：
- 個人開発でまだアセット量が少ない（2026-12 時点で `Content/` 約1MB）
- GitHub の Git LFS 無料枠（1GB storage / 1GB 帯域/月）がすぐ枯渇する見込みで、課金を避けたい
- レベル編集は [One File Per Actor](https://dev.epicgames.com/documentation/unreal-engine/one-file-per-actor-in-unreal-engine?lang=ja) を使い、1ファイルあたりの差分サイズを抑える方針でカバーする

## 今後ぶつかる可能性のある壁

- GitHub は **1ファイル100MBを超えるとpush自体が拒否される**（LFSなしでは回避不可）
- バイナリ差分はLFSなしだと履歴にそのまま積み重なり、リポジトリが肥大化し続ける
- 高解像度テクスチャ・大型スタティックメッシュ・ベイク済みライティングデータ（`umap`）は単体で100MBを超えることがある

上記に当たった場合、本ドキュメントの手順でLFSを導入するか、GitLab（無料枠10GB、LFS込み）への移行を検討する。

## 導入手順（必要になったとき用）

### 1. git-lfs 本体（このマシンには導入済み）

```bash
brew install git-lfs
git lfs install
```

### 2. `.gitattributes` を作成

リポジトリルートに以下を配置する（拡張子ベースで `Content/` 以外のPlugins等も自動カバーされる）。

```gitattributes
# Unreal Engine binary assets
*.uasset filter=lfs diff=lfs merge=lfs -text
*.umap filter=lfs diff=lfs merge=lfs -text
*.upk filter=lfs diff=lfs merge=lfs -text
*.udk filter=lfs diff=lfs merge=lfs -text

# 3D / art source files
*.fbx filter=lfs diff=lfs merge=lfs -text
*.obj filter=lfs diff=lfs merge=lfs -text
*.psd filter=lfs diff=lfs merge=lfs -text
*.tga filter=lfs diff=lfs merge=lfs -text
*.png filter=lfs diff=lfs merge=lfs -text
*.jpg filter=lfs diff=lfs merge=lfs -text
*.jpeg filter=lfs diff=lfs merge=lfs -text
*.exr filter=lfs diff=lfs merge=lfs -text
*.hdr filter=lfs diff=lfs merge=lfs -text

# Audio / video
*.wav filter=lfs diff=lfs merge=lfs -text
*.mp3 filter=lfs diff=lfs merge=lfs -text
*.mp4 filter=lfs diff=lfs merge=lfs -text
*.mov filter=lfs diff=lfs merge=lfs -text

# Fonts
*.ttf filter=lfs diff=lfs merge=lfs -text
*.otf filter=lfs diff=lfs merge=lfs -text

# Archives
*.zip filter=lfs diff=lfs merge=lfs -text
*.rar filter=lfs diff=lfs merge=lfs -text
*.7z filter=lfs diff=lfs merge=lfs -text
```

### 3. 既存コミット済みファイルをLFSへ移行（履歴書き換えが発生）

すでにコミット済みのバイナリも遡ってLFS管理にしたい場合：

```bash
git lfs migrate import --include="*.uasset,*.umap,*.fbx,*.png,*.psd,*.tga,*.wav,*.mp4" --everything
```

**注意**：これは全コミットのハッシュを書き換える。GitHubに既にpushしている場合は `git push --force` が必須になるので、他のメンバーが同じブランチをクローン済みなら事前に周知すること。

### 4. 無料枠が厳しい場合の代替

| 選択肢 | 容量 |
|---|---|
| GitHub LFS 無料 | 1GB storage + 1GB帯域/月 |
| GitHub LFS Data Pack | +50GB / $5月額 |
| **GitLab 無料**（LFS込み） | **10GiB / プロジェクト** |

個人開発で無料を維持したいなら、GitHub→GitLabへのリモート移行が一番コスパが良い。
