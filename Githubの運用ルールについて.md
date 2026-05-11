# ブランチ運用について
基本的に「GitLab flow」で運用する。
| ブランチ名 | 表記 | 名称例 |
----|----|----
|master|実際の製品ファイルを置くブランチ、リリーズしたらタグ付けする。| - |
|release|次期リリース用ブランチ。|release/5.x.x|
|feature|追加機能用ブランチ。releaseブランチから作成する。|feature/[issue番号]|
|hotfix|バグ修正ブランチ。masterブランチから作成する。|hotfix/[issue番号]|

# コミットメッセージの書き方
## フォーマット
>**:emoji: #issueNo. Subject**
>
>**Commit body...**

## 絵文字一覧
| 絵文字| 表記 | 種別 |
----|----|----
|🎉|`:tada:`|初めてのコミット|
|🔖| `:bookmark:` |バージョンタグ|
| ✨ | `:sparkles:` | 新機能 |
| 🔧 | `:wrench:` | 機能改修 |
| 🐛 | `:bug:` | バグ修正 |
| ♻️ | `:recycle:` | リファクタリング |
| 📚 | `:books:` | ドキュメント |
| 🎨 | `:art:` | デザインUI/UX |
| 🐎 | `:horse:` | パフォーマンス |
| :test_tube: | `:test_tube:` | テスト |
| 💤 | `:hankey:` | 非推奨追加 |
| 🗑️ | `:wastebasket:` | 削除 |
| 🚧 | `:construction:` | WIP |

