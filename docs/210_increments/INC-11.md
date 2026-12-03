# INC-11 依存関係の自動更新監視を導入する

対応Issue: #11

## 変更範囲

GitHub Actions と GUI の Dart / Flutter 依存を対象に、Dependabot による定期的な更新提案を受け取れるようにする。利用者の定型文機能や配布形式は変えない。

## 設計と確認

リポジトリが実際に持つ依存管理対象（GitHub Actions と `client/shikomi/gui` の `pub`）だけを Dependabot の監視対象に閉じ、未対応の更新提案を漏れなく拾えるように上限を 10 件とする。導入後は既存の自動検査（`./scripts/check-all.sh`）と GitHub 上の Dependabot 設定・PR 一覧で動作を確かめる。

## 結果のありか

対応 PR を指す。
