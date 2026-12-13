# dnd-kanata

## Pull requests

PR を作成したら、レビューループを回す。開いている PR があるブランチ（`gh pr view <ブランチ> --json number,state` の state が `OPEN`）に、ループ外で作ったコミットを push したときも同じ。

### レビューループ

1. 組み込みの `/code-review high --max-findings default <PR 番号>` でレビューする（`--comment` や `--fix` は付けない）。
2. 新しい指摘と判断待ちの指摘ごとに、有意かどうかの見立てと理由をチャットで報告し、どれを修正するかユーザーの判断を待つ。ユーザーが判断を答えたら、保留と答えた指摘を除き、選ばれなかった指摘を判断済みとする。保留と答えた指摘と、質問だけが返ってきた指摘は判断待ちとする。判断済みの指摘は報告から省く。修正したのに残っている指摘と、その後の変更で前提が変わった指摘は新しいものとして扱う。
3. 修正すると決まった指摘と判断待ちの指摘がともに0件ならループを終える。
4. 修正すると決まった指摘をすべて修正し、ドキュメントだけの変更を除きテストが通ることを確かめ、まとめて1回で push して 1 に戻る。修正では解決できない理由でテストが通らないときは、push せずユーザーに確認する。

**有意な指摘**: この PR の変更に関わる問題のうち、実際に起きる不具合、または保守や動作に実害があるもの。コードを読むか実行して成立を確かめられないものや、好みの問題は有意としない。

## Agent skills

### Issue tracker

Issues are tracked in this repo's GitHub Issues via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels are used as-is (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one root `GLOSSARY.md` plus `docs/adr/`. See `docs/agents/domain.md`.

### Rules reference

D&D のルールは SRD5J（SRD 5.1 日本語版）を参照する。ローカルの clone `~/ghq/github.com/paladin-nekohaus/SRD5J` を優先して読む。See `docs/agents/rules-reference.md`.
