# CONTRIBUTING

## ブランチ

統合ブランチは `develop`、リリースブランチは `main`。変更は `develop` から枝を切り、作業後に `develop` へ戻す。`main` への直接コミットはしない。

ブランチ名は用途を表す prefix を完全形で付ける（`feat/` ではなく `feature/`）。

| prefix      | 用途                         |
| ----------- | ---------------------------- |
| `feature/`  | 機能追加                     |
| `fix/`      | バグ修正                     |
| `refactor/` | 挙動を変えない構造改善       |
| `chore/`    | 雑務・依存更新・リリース準備 |
| `ci/`       | CI 設定                      |
| `docs/`     | ドキュメント                 |

## コミット

`型: 要約` の一行で書き、型はブランチの prefix に揃える（`feature/` の型は `feat`）。要約は変更の目的を日本語で書き、本文は付けない。要約の書き方は architecture-standard の [commit-purpose](https://github.com/YukiIto1999/architecture-standard/blob/2d5651cae312e9d49763dd40786660f5970a1d24/principles/documentation/commit-purpose.md) と [sentence-endings](https://github.com/YukiIto1999/architecture-standard/blob/2d5651cae312e9d49763dd40786660f5970a1d24/principles/documentation/sentence-endings.md) に従う。一つのコミットには一つの関心のみを含め、無関係な変更は分ける。`Co-authored-by` などの自動生成痕跡は残さない（`commit-msg` フックが拒否する）。

## 検証

| 目的         | 入口                                                                                                                                                                                  |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 作業中の確認 | 触れた性質のテストだけ（`npm test -- <path>`）                                                                                                                                        |
| 受入         | `npm run check && npm test && npm run test:release && npm run build && npm run test:e2e`（`ci.yml` の `verify` と同じ列。`e2e-latest-vscode` は同じ e2e を最新の VS Code で走らせる） |

受入は送る候補に一度走らせ、同じ内容で重ねて待たない。受入の判定は、`develop` へ push した commit を checkout した `ci.yml` の `verify`（リリースでは `main` へ push した commit を checkout した `release.yml` の同じ列）の結果であり、判定した内容は送った commit と一致する。手元の作業木で同じ列を走らせた結果は、受入の判定にしない。テストの置き場（`src/**/*.test.ts`、`test/`）の外の判定器は、他の設定と同居する `vite.config.mts`（`test`・`lint`）、`package.json` の `scripts`、`.github/workflows/*.yml` だけで、`.gitattributes` には宣言しない。これらを変えたら、差分の説明で判定器の変更として挙げる。

## マージ

`develop` へは `--no-ff` でマージし、`chore: <branch> の develop への取り込み` のように `型: 要約` の一行で書いたマージコミットを残す。個々のコミットを保ったまま、一連の作業が履歴上で一塊として見える。`feature/` はリリースに対応する記録として残し、それ以外の作業ブランチはマージ後に削除する。`develop` への push で `ci.yml` が check・test・build を実行する。

## リリース

1. `develop` で `package.json` の `version` を更新（セマンティックバージョニング）
2. `CHANGELOG.md` に該当バージョンの節を追記
3. `chore: X.Y.Z のリリース` でコミットし `develop` へマージ
4. `main` を該当コミットへ進めて push

`main` への push を受けて `release.yml` が check・test・build を通し、Marketplace への publish、`vX.Y.Z` タグ、`CHANGELOG.md` の該当節を本文としたリリース作成までを自動で行う。
