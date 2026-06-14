# CLAUDE.md — rhythm-game

## プロジェクト概要

サイバー・ネオン調の縦スクロール型リズムシューティングゲーム。HTML5 Canvas と Web Audio API のみで構築し、外部依存なし・単一HTMLファイルでブラウザ上で完結して動作する。

---

## 技術スタック

| 項目 | 内容 |
|---|---|
| 言語・環境 | HTML5 / CSS3 / Vanilla JavaScript |
| 描画 | HTML5 Canvas API |
| 音響 | Web Audio API（プロシージャルBGM合成） |
| 外部依存 | なし（100%ブラウザ完結） |
| バージョン管理 | GitHub |

---

## ファイル構成

```
rhythm-game/
├── index.html     # ゲーム本体（HTML/CSS/JS一体型）
├── CLAUDE.md
├── .gitignore
└── README.md
```

---

## Git 運用ルール

### 基本方針
- **コードを変更するたびに GitHub へプッシュすること。**
- コミットとプッシュはセットで行う。変更をローカルに溜めない。

### コミット手順
1. 変更ファイルを確認: `git status`
2. 関連ファイルを個別にステージ: `git add <file>`（`git add .` は機密ファイル混入防止のため避ける）
3. コミット: `git commit -m "簡潔なメッセージ"`
4. プッシュ: `git push origin main`

### コミットメッセージ規則
- 日本語・英語どちらでもよい
- 内容を端的に表す1行メッセージ

### ブランチ
- 通常作業は `main` ブランチで行う

### 禁止事項
- `--force` プッシュは原則禁止（ユーザーが明示的に指示した場合のみ）

---

## リモートリポジトリ

- **GitHub**: https://github.com/ergtronix/rhythm-game
- デフォルトブランチ: `main`
