# gh-actions-lockfile-sample

GitHub Actions の workflow lockfile（`.github/workflows/actions.lock`）と、Dependabot の security updates を一緒に使えるかを確かめるためのリポジトリ。

ワークフローは手動実行（`workflow_dispatch`）だけで、動かすつもりはない。

## 確かめること

1. lockfile で固定した Action に、Dependabot の alert が来るか
2. security updates の PR が、`actions.lock` も作り直すか
3. composite action（`uses: $/…` に書き換えたもの）の中の Action も、1・2 と同じになるか
4. composite action のディレクトリだけ通常の版の更新を許すと、中の Action に PR が来て、`actions.lock` も直すか

脆弱性のある版として `actions/download-artifact@v4.1.2` を使う（GHSA-cxww-7g56-2vh6、`>= 4.0.0, < 4.1.3`、修正は 4.1.3）。

| ファイル | 中身 |
|---|---|
| `.github/workflows/direct.yml` | ワークフローに直接 `actions/download-artifact@v4.1.2` を書く |
| `.github/workflows/composite.yml` | composite action を呼ぶ |
| `.github/actions/sample-composite/action.yml` | composite action の中で `actions/download-artifact@v4.1.2` を使う |
| `.github/dependabot.yml` | `/` は security updates だけ。`/.github/actions/*` は通常の版の更新も許す |

## 手順

1. lockfile を作る

   ```sh
   gh extension install github/gh-actions-lock
   gh actions-lock --migrate-local-actions
   ```

   - `.github/workflows/actions.lock` ができる
   - `composite.yml` の `uses: ./.github/actions/sample-composite` が `uses: $/…` に書き換わる

2. コミットして push する
3. リポジトリの Settings → Code security で、Dependabot alerts と Dependabot security updates を有効にする
4. Security → Dependabot で alert が出るかを見る（数分〜数十分かかることがある）
5. Pull requests に Dependabot の PR が来るかを見る

## 見ること

| 確かめること | 見る場所 | 結果 |
|---|---|---|
| `direct.yml` の alert | Security → Dependabot | |
| `sample-composite` の alert | Security → Dependabot | |
| security updates の PR | Pull requests | |
| PR が `actions.lock` を変えているか | PR の Files changed | |
| PR が `$/…` の書き方を壊していないか | PR の Files changed | |
| PR のブランチで `gh actions-lock --no-fix` が通るか | 手元 | |

- 確かめ終わったら、リポジトリは消してよい
