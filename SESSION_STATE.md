# SESSION_STATE

最終更新: 2026-12-20

## 現在の状況

作業の場は WSL の `~/repos/labo`。Windows 側（`/mnt/e/work/labo`）の作業ツリーにはもう触らない。`.env` は Windows 側から写したもので、その後 `WOW_VPS_HOST` と `TF_TOKEN_app_terraform_io` を書き換えた。

2026-10-28 の停電からは復旧済み。残る firing は `SynologyDiskHighUsage` 2 件（warning、停電前から）だけ。

wow-exporter とハニーポットのダッシュボードは、2026-11-01 に PR #172〜#176 で改修・配備した（下記）。いまの exporter のイメージは `9e671a0e9408`（#199、2026-11-14 12:28:57Z 起動）。VPS のホスト鍵を固定して同期している（`StrictHostKeyChecking=yes`）。

**「次のローテーションは 2026-11-02 0:00 JST 頃」という以前の記述は誤りだった。取り消す。** 実際は 2026-11-01 0:00 JST（10-31 15:00Z）に起きていた。日付を数え違えたまま、ファイルの時刻を見ずに書いていた。週次の基準は「土曜 → 日曜に替わる 0:00 JST」。11-07 15:00Z（11-08 0:00 JST）にも同じ時刻に起きたことを、同期ログで確かめた。次は 11-14 15:00Z。

**HashiCorp CI 侵害（HCSEC-2026-64、2026-12-05）の対応中。** provider と CI の依存の固定は #215（c55382a）と #216（a8397e8）で master に入り、2026-12-09 にこのブランチへもマージした（1129c65）。HashiCorp は 12/8 時点で「公開済みリリースの改ざんの証拠なし」としている。ただし HashiCorp 管理の provider の調査は「続行中」で、鍵のローテーション完了もリリース制限の解除も、まだ発表されていない（12/9 に確認。https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844 ）。調査の記録: https://claude.ai/artifact/1iQhzbzrzjwdk8tqvShdoE

**12/9 16:13 UTC の続報で「HCP Terraform の環境の中に不正なアクセスを確認」と発表され、HCP Terraform は止まっていた。12/15 05:33 UTC に "fully restored" と発表された**（status ページは 12/16 の時点でまだ Monitoring）。このプロジェクトの state は HCP Terraform にある（`root.hcl` の `cloud {}`）。顧客の state・variables が読まれたかには、12/15 の時点でも触れていない（「影響を受けた一部の顧客には直接連絡した」のみ。こちらに連絡は来ていない）。秘密やトークンを替えよという勧めも無い。HashiCorp は再開にあたり全 workspace の auto-apply を切った（Local 実行のこちらへの影響は未確認）。監査ログは 2026-11-26 以降の分を 12/28 まで残す（Audit trails API は Standard/Premium 向け）。self-managed 製品（Terraform・Vault 本体）は対象外とされた。秘密の入れ替えは 12/16 に `GH_RUNNER_PAT` の反映と `TF_API_TOKEN`、12/20 に `SLACK_WEBHOOK_URL` まで済んだ。残りは下記。**Vault の `secret/monitoring-lab/alertmanager` の `slack_webhook_url` は、消した古い URL のまま**（vault-secrets は A が解けるまで apply しないため。2026-12-20 のユーザーの決定）。`scripts/sync-config.sh alertmanager` は `.env` に `SLACK_WEBHOOK_URL` が無いと Vault の値を使い、使えない URL でもエラーにならず配備する。A が解けて vault-secrets を apply するまで、`.env` に値がある状態でだけ流すこと。

**Zabbix 8.0 への移行を準備中。** ブランチ `feat/zabbix-8-prep` に commit して push した。PR はまだ作っていない。`.env.example` の追記（`ZBX_MCP_ALLOWEDIP`、`ZABBIX_MCP_TOKEN`）は guardrails の git 層に止められるので、`--no-verify` を含めユーザーが `!` で commit する。本番は 7.4.3 のまま。2026-11-06 に `alpine-8.0.0` が 4 リポジトリすべてに載ったのを確認し、本番のダンプでのリハーサルも失敗 0 件で通った。いまは本番用に `alpine-8.0.1` を待っている（2026-12-01 時点でも 4 リポジトリとも無い。8.0 系は `alpine-8.0.0` と `alpine-8.0-latest` だけ。`alpine-8.0-latest` は 11-30 に 4 つとも digest が変わったが、`zabbix-server-pgsql` の amd64 を開くと `ZBX_VERSION=8.0.0` のままで、変わったのは `org.opencontainers.image.revision` だけ。8.0.0 の作り直しと読む。残り 3 つは digest しか見ていない。2026-12-10 にも無かった。`alpine-8.0-latest` は 12-08 に 4 つとも再び更新されたが、`zabbix-server-pgsql` の amd64 は `ZBX_VERSION=8.0.0`・`org.opencontainers.image.version=8.0.0` のまま。残り 3 つは更新日時しか見ていない。2026-12-16 にも 4 つとも無く、`alpine-8.0-latest` の最終更新は 12-08 のまま。8.0.0 から 41 日）。手順は `docs/zabbix-8-upgrade.md`。

## 前回の戦果（2026-12-20: `SLACK_WEBHOOK_URL` を替えた）

- 写しのある場所: `.env`、GitHub secret、Vault（vault-secrets）、実機の `alertmanager.yml`（`scripts/sync-config.sh` が置換して配備）。labo 以外の追跡ファイルには使っている箇所は無い（他のリポジトリの `.env` は見ていない）
- ユーザーが Slack の Demo App で、`#monitoring-alerts` 向けの Webhook を新しく足した（22:44 JST）。`.env` を書き換え、`!` で新しい URL へテストの投稿 → `200`、チャンネルに届いたのを画面で確かめた
- GitHub secret: ユーザーが `!` で `gh secret set` を打った（出力なし）。更新日時は 2026-07-11T22:29:54Z → 2026-12-20T13:46:43Z。値が正しいかは、CI が次に通知するまで分からない
- Alertmanager: `bash scripts/sync-config.sh alertmanager`（スクリプトは git でも 100644 なので `bash` を付ける）→ `alertmanager 同期完了`。`alertmanager_config_last_reload_successful 1`
- ユーザーが古い Webhook を Slack で消した後、テストのアラート `WebhookRotationTest`（severity warning、3 分で解決）を API で流した。slack の送信は 770 → 771、失敗は全項目 0 のまま。古い URL なら `clientError` が増えるはずなので、新しい URL で送れていると読む
- Vault は古い値のまま（「現在の状況」に書いた）

## 前々回の戦果（2026-12-16: HCP Terraform の再開を受けて、ランナーに新しい PAT を入れ、HCP のトークンを替えた）

- HCSEC-2026-64 の続報を読んだ（12/15 05:33 UTC までの投稿）。要点は「現在の状況」に書いた。ほかに、署名鍵の露出の調査は完了して「漏れた証拠なし」。HashiCorp が維持する provider は真正性を確認済みとされた。新しいリリースの制限と「自動アップグレードを控えよ」の勧めは、解いたとは書かれていない
- github-runner の unit を手で当てた（このブランチから。github-runner・network・root.hcl・docker_container モジュールは master と差分 0 を確認）
  - 先に plan を `-out` で保存し、`terraform show -json` で「変わるのは `docker_container.service["github-runner"]` 1 件、作り直しの理由は `env` のみ」と確かめてから、その plan だけを当てた。スクリプトは `.env` を読むので、ユーザーが `!` で打った。plan ファイルは終了時に消した
  - 14:14:51Z に新しいコンテナが起動し、新しい PAT で `Successfully replaced the runner`。古いセッションが残っていて `A session for this runner already exists.` を繰り返し、14:17:38Z に `Listening for Jobs`。API でも online・busy false（id 26 のまま）。RestartCount 0
  - 古いコンテナの destroy が 0 秒で終わり、登録解除が走っていない。`stop_timeout = 60` があるのに猶予が効かなかった理由は未調査
- `TF_API_TOKEN` を替えた。新しいユーザートークン `monitoring-lab-cli-2026-12`（期限 **2027-12-16**）
  - 手順: ユーザーが HCP で発行し、`.env` を書き換えた。その値で `organizations/<org>/workspaces` API が 200 を返すのを見てから、同じ値を `gh secret set` に流した。値は表示せず、トークンの sha256 の先頭 8 桁で新旧を照合した
  - secret の更新日時は 2026-10-25T04:14:12Z → 2026-12-16T14:27:42Z。新しいトークンで手元の plan が `No changes`
  - 古いトークンの削除の後にも新しい方で 200。古い `monitoring-lab-cli` は HCP の画面で消した（ユーザーの申告）
  - CI が新しい secret で通るかは、次の terraform の PR の plan まで分からない
- Zabbix の `alpine-8.0.1` は 4 リポジトリとも無かった（上記）

## それ以前の戦果（2026-12-10: HCP Terraform 侵入の続報を受けて、state の秘密を洗い、ランナーの PAT を替えた）

- state に平文で入りうる秘密を、コードから洗った（state 自体は読んでいない。HCP 停止中で、トークンは `.env`）。コンテナの `env`（`modules/docker_container/main.tf:88`）と vault-secrets の `data_json` が state に入る
  - 外から使える: `GH_RUNNER_PAT`（github-runner）、`SLACK_WEBHOOK_URL`（vault-secrets）、`SWITCHBOT_TOKEN`/`SECRET`（zabbix）、`NEW_RELIC_LICENSE_KEY`（newrelic）。別枠で `TF_API_TOKEN`
  - LAN の中のみ: `POSTGRES_PASSWORD`、`GRAFANA_ADMIN_PASSWORD`、`ZABBIX_PASSWORD`
  - state に入らない: `SSH_PRIVATE_KEY`（鍵のパスで、provider 設定のみ）、`VAULT_TOKEN`（provider 設定のみ）、`ZBX_MCP_ALLOWEDIP`（このブランチのみで未適用）
  - github-runner と vault-secrets は CI の apply から外れている。過去に手で apply していれば state があるが、有無は未確認
- `GH_RUNNER_PAT` は fine-grained、対象は `monitoring-lab-terraform` のみ、権限は metadata の読みと administration の読み書きだけ（ユーザーの画面で確認）。ランナーは docker.sock をマウントしているので、偽ランナーにジョブを取られるとホストの root 相当になるのが一番の筋
- リポジトリの読み取り点検（gh api）: ランナーは `monitoring-lab-runner-01`（id 26）の 1 台のみ、コラボレーターは本人のみ、招待・deploy key・webhook・ruleset は 0 件、最終 push（12/09 23:14Z）は Dependabot の opentelemetry 更新。master にブランチ保護は無い（以前から）。改ざんの跡は無かったが、API の呼び出し履歴は見られない
- ユーザーが PAT を Regenerate した（新しい期限 **2027-12-10**）。secret の `updated_at` が 2026-03-29T05:39:18Z → 2026-12-10T12:06:20Z になったのを API で確認。`.env` はユーザーが更新した（私は見ていない）。作り直した後もランナーは online のまま
- 新しい PAT でランナーが再登録できるかは未確認。コンテナの env は古い値のままなので、コンテナが再起動すると登録に失敗しうる。github-runner の unit を手で apply して env を差し替えるまでの間の話
- 残りの秘密は HCP が戻ってから替える、とユーザーと決めた。理由: Slack は替えると通知が止まる、SwitchBot は替えると Zabbix の取得が apply まで止まり、繋いでいる機器も困るものは無いとのこと、New Relic は被害が小さい、`TF_API_TOKEN` は HCP 自体が止まっている

- アラート対応 2 件（同日）:
  - `VaultSealedOrDown`（11-28 から）: 自宅サーバーが 2026-11-28 13:28:46 に起動しており（理由は未確認）、Vault が sealed のまま 12 日経っていた。決定事項の手順でユーザーが unseal し、`/v1/sys/health` が 200・`sealed: False` になったのを確認。12 日間 sealed でも何も壊れなかった（いま Vault を読むものが無い）ので、critical である必要は薄いかもしれない（未決）
  - `TargetDown`（`antipiracy_crawler`、12-05 から）: ラズパイ（imageserver、`ssh img254`）の `crawler` と `crawler_scheduler` が 2026-12-05T15:19:38Z に同時に exit 137（`oom=false`）で止まっていた。`unless-stopped` なので明示的に止められた扱いになり、ラズパイを再起動しても戻らなかった。止めたのが誰・何かは不明（RTC が無く起動直後の時刻がずれ、journal の時刻検索が効かない）。ユーザーが `docker start crawler crawler_scheduler` で起動し、ラズパイ内から `/metrics` が 200 を返すのを確認。Prometheus 側の回復と RESOLVED の通知は未確認

## それ以前の戦果（2026-12-09: HCSEC-2026-64 の影響調査と依存の固定）

- 調査（読み取りのみ）: WSL・Windows 側の HashiCorp 製品、lock ファイル、provider キャッシュに、12/5 以降に入った物は無かった。公開 IOC での照合（bash_history・hosts・/var/log・~/repos）も 0 件だった。self-hosted ランナーの実機は調べていない
- 公式 SHA256SUMS との照合: mise の terraform 1.16.4・1.10.5、kreuzwerker/docker 3.9.0、terragrunt 0.68.0 は、公式の値と一致した。terraform と docker provider は、署名（HashiCorp の主鍵 C874…72D7468F、kreuzwerker の鍵 0DCE698927DAF8EC）も通った。docker provider は、lock の zh:／h1: とも一致した
- #215 の内容:
  - `.terraform.lock.hcl` を追跡対象にし、20 unit に配置した（docker 3.9.0）
  - root.hcl の docker provider を `3.9.0`、vault-secrets の hashicorp/vault を `4.8.0` に完全固定した
  - CI の init を `TF_CLI_ARGS_init=-lockfile=readonly` にし、vault-secrets を plan / apply の run-all から外した
  - setup-terraform を v3.1.2 の SHA に固定し、Renovate の hashicorp/vault 追従を止めた
- #216 の内容: checkout と peter-evans の 2 つを SHA に固定した。terragrunt と terraform のバイナリを、公式の値で照合するようにした。plan の起動条件に、terraform-plan.yml と terraform-apply.yml 自身を足した
- 確認: 両 PR の plan で、20 unit とも lock から docker 3.9.0 を使い、`No changes` だった。照合の 2 ステップは、ランナーの上で `OK` を返した。マージで走ったのは gitleaks だけだった
- terraform-apply は 2026-12-09 に `gh workflow disable` で止め、#215 のマージの後で `enable` に戻した
- このブランチへのマージで衝突したのは renovate.json だけで、zabbix-server-local と hashicorp/vault の両方のルールを残して解いた
- 手元: `~/.config/mise/config.toml` の terraform を `"latest"` から `"1.16.4"` に変えた（git 管理の外）

## それ以前の戦果（2026-11-14: 細かい残タスクの片付け）

- **#197**（945d5b0）`scripts/build-wow-exporter.sh` の ssh を `build-zabbix-server.sh` に揃えた。鍵パスの決め打ちと `StrictHostKeyChecking=no` をやめ、実行権限を付けた（100755）。確かめたのは `bash -n` だけ。本番でのビルドは未検証
- **#198**（9aa7dac）Grafana の `GF_DASHBOARDS_DEFAULT_HOME_DASHBOARD_PATH`（初期コミットから存在しない `home.json` を指していた）を外した。ユーザーの決定で、標準のホームに戻す案を採った。PR の plan で置き換わるのが `docker_container.service["grafana"]` だけ（理由は env）と確かめてからマージした。本番への反映は success（grafana は 1 件作り直し、他の 19 モジュールは変更 0）。ホームに「Welcome to Grafana」が出て、ダッシュボード 10 枚が残っていることを、ユーザーが画面で確かめた
- Dependabot 用のラベル `dependencies`・`mcp` を `gh label create` で作った（一覧で 2 件あるのを確認）
- 11-08 0:00 JST のローテーション（チェックポイント導入後で初めて）を、ユーザーが `!` で打ったコマンドの出力で確かめた。私が打つと `.env` を読むので infra-guard に止められる
  - 同期側: 4 本とも検知し、WARN・ERROR は 0 行。2 本で中身のある継ぎ足しが初めて起きた（https の access_log が 506 バイト、http の access_log が 504 バイト）。手元の `.1` の大きさは 4 本とも VPS 側の値と一致した
  - exporter 側: 4 本とも `read 0 remaining lines from .1`。継ぎ足し分の 4 行は、UA がすべて blackbox のプローブ（`PROBE_USER_AGENT`）で、`stats["lines"]` に入らないのが正しい。同じ周期に `skipped 2 probe lines`（https）と `skipped 4 probe lines`（http。`.1` の 2 行と新しいファイルの 2 行と読むが、内訳は未確認）が出ていた。取りこぼしは無い
  - exporter は 11-01 09:46:30Z に起動してから、#199 の入れ替えまで再起動していなかった
- **#199**（6f24a46）新規パスの一覧（上位 20 件）と `wowhoneypot_new_paths_24h` から、オープンプロキシの探索（`path_bucket=proxy`）を除いた。送信元が自分自身の IP:80 への中継を試すので送信元ごとに別のパスになり、上位 20 件中 5 件を占めていた
  - ダッシュボードで `{path_bucket!="proxy"}` と絞る案は、本番で値を取ったところ使えないと分かった。上位 20 件で切った後に絞るだけで（20 → 15 件）、24h の数をダッシュボード側で数え直すと 0 になった（147 が正しい）。exporter の `Insights` で、上位で切る前に除く形にした。proxy かどうかは初見の記録のキーに `categorize_path` を当て直して決めるので、`first_seen.json` の移行は要らない。環境変数 `NEW_PATH_EXCLUDE_BUCKETS=proxy`（terragrunt）
  - 設計は Codex にも見せた（`codex-review`、effort high）。(c') を推す点は一致した。「分類が永続化されないので既存の項目は判定できない」という指摘は、コードを読んで採らなかった
  - 確認: pytest 71 件 pass。上位で切った後に除く実装に差し替えると、足したテストが落ちる。#197 のスクリプトでの本番ビルドが通った（`9e671a0e9408`）。入れ替えの前後で、通算の件数は 57,863 → 57,863（跳ねも減りもなし。ただし間に新しい行が無かった）、ログに `checkpoint restored: 141 counter series, 4 files`。一覧は 20 件で proxy は 0 件、24h の数は 147 → 146（proxy の分か、窓がずれた分かは区別できない）。ダッシュボードは `sync-config.sh grafana` で配った。新規パスの表から `IP:80` の行が消え、押し出されていたパス（`/.env-sample`、phpunit など）が入ったことを、ユーザーが画面で確かめた（説明文はマウスを載せたときに出るもので、見ていない）
- `.codex-review` を master にも入れた（#199 に同梱）

## それ以前の戦果（2026-11-06: Zabbix 8.0.0 のリハーサル）

- `alpine-8.0.0` と `alpine-8.0-latest` が server / web / agent2 / mcp-server のすべてにあることを、Docker Hub の API と `docker manifest inspect` で確認した（pull はしていない）
- 本番のダンプ（80MB、取得 19 秒）で `scripts/zabbix-upgrade-rehearsal.sh` を手元で実行し、失敗 0 件。`dbversion` 7040000 → 8000000、移行を含む server の起動は 6 秒（手元の環境での値で、本番の見積もりにはそのまま使わない）。web と agent2 は 8.0.0 で応答。MCP は TLS・許可外 IP の 403・読み取りツール 7 個のみ・`maintenance_delete` の拒否を確認。本番の Admin のパスワードで API トークンも発行できた
- ダンプは本番・手元とも消し、リハーサルのコンテナ・ネットワーク・ボリュームも残っていないことを確認した
- 未確認: `alpine-8.0.1` での動作、`terragrunt plan` と本番への適用、SwitchBot の実取得、Claude Code からの MCP 接続

## さらに以前の戦果（2026-11-01: ハニーポットの表示を「何を狙われているか」が読める形にした）

- **#172**（c285924）exporter に `insights.py` を足した。ログの時刻で 1 時間ごとに数え、直近の種類別・上位（パス・IP・UA・ASN・国）を `wowhoneypot_recent_*` で出す。新規パス: 初見の時刻を `/data/wow-state/first_seen.json`（ボリューム `monitoring-lab-wow_state`）に残し、直近 7 日の新規を `wowhoneypot_new_path_*` で出す。分類を 7 種足した（ai-agent=/mcp・/sse、config-leak、backup、app-exploit、vpn-appliance、cms、proxy）。2 世代・13,114 件で `other` が 13.9% → 5.8%。上位ゲージが落ちた系列を残す不具合も直した。pytest を初めて導入した
- **#173**（be21b6b）ダッシュボードの文言を平坦にした。問いかけの見出しや比喩をやめ、新規パス・前期間比・上位・初回観測などの用語にした（ユーザーから「AI がすぎる」と指摘があった）
- **#174**（59850f9）チェックポイント（`checkpoint.py` → `/data/wow-state/checkpoint.json`）を入れた。ファイルごとの読み終えた位置・先頭のハッシュと、カウンタの値を残す。起動時にカウンタを戻し、記録した位置より後の行だけを足す。ファイルの入れ替わりは先頭のハッシュで見分け、運転中・停止中のどちらのローテーションでも `.1` の未読の末尾を数える。SIGTERM は処理の切れ目まで待つ。最初の 1 周は HTTP サーバーを立てる前に済ませる。直近の窓は 1h・24h・7d で、`window` ラベルを付けた（`RECENT_WINDOWS`）
  - ダッシュボード: リクエスト数・種類別・前期間比・推移は `increase(...[$__range])` で表示期間に連動する。送信元 IP 数と上位の一覧は、変数「IP 数・上位の集計期間」（`window`）で選ぶ
  - 確認: pytest 69 件 pass。修正をわざと戻した写しで該当テストが落ちることも確認した。本番ログの写しで、初回起動 → チェックポイントからの再起動でカウンタが 444 → 444（二重計上なし）。本番では起動ログに `no checkpoint: counting all lines`、`checkpoint.json` ができ、IP 数は 1h=3・24h=123・7d=805、`up`=1
- **#175**（8de7e31）内訳の 5 枚のバーゲージを `sizing: manual`・高さ 14〜18px・文字 12px に固定した。マージ前に本番へ配り、ユーザーが画面で確認した（「めちゃめちゃいい感じ」）
- **#176**（148a880）上段の「種類別リクエスト数」も同じ設定にそろえた（`version` 9）。マージ前に本番へ配り、ユーザーが画面で確認した
- Grafana への配布は 3 回とも、配ったファイルの sha が手元と一致し、起動後の `provisioning.dashboard` にエラーは無かった。画面はユーザーが確認した
- ローテーション（11-01 0:00 JST）: 4 本とも検知し、VPS の `.1` の大きさは手元と一致（取りこぼしなし）。継ぎ足しは今回も 0 バイト

## 次の行動

HCSEC-2026-64 関連:

- A. **HashiCorp が provider の調査完了を出したら**: vault-secrets の lock を `terraform providers lock` で作る（4.8.0）。plan / apply の run-all から `--terragrunt-exclude-dir vault-secrets` を外す。それまで vault-secrets は init / apply しない。続報は上の URL で見る
- B. 鍵のローテーションが確認できたら、Renovate の hashicorp/vault の追従を戻す。そのとき minor / patch にも `minimumReleaseAge` を掛ける
- C. self-hosted ランナー（monitoring-lab）の実機で、provider キャッシュと実行ログを同じ観点で調べる（未実施。やるかはユーザーの判断）
- D. Cursor の hashicorp.terraform / hashicorp.hcl 拡張の自動更新の停止は、ユーザーが自分で設定する（方法は上の調査の記録に書いた）
- A について: 12/15 の発表で「HashiCorp が維持する provider は真正性を確認済み」とされた。A の条件を満たしたと読むかはユーザーに尋ねる（B のリリース制限の解除はまだ）
- F. **HCP Terraform の再開を受けた秘密の入れ替え**（1・2 と `TF_API_TOKEN` は 12/16、`SLACK_WEBHOOK_URL` は 12/20 に済み）:
  1. 残りを 1 つずつ替える。順は `SWITCHBOT_TOKEN`/`SECRET`（次はこれ） → `NEW_RELIC_LICENSE_KEY`、LAN 内のみの DB・Grafana・Zabbix のパスワードは後。どれも「新しい値を発行 → `.env` と GitHub secret → その unit の plan を `-out` で保存して中身を検査 → 当てる → 古い値を無効にする」。12/16 の github-runner と同じ型（スクリプトは scratchpad にあったので消えうる。型は前回の戦果に書いた）。SwitchBot はアプリの開発者向けオプションに作り直す手段があるか未確認
  2. 確認待ち: CI の plan が新しい secret で通るか（次の terraform の PR）、CI の Slack 通知（terraform-plan / apply、queue-watchdog）が新しい `SLACK_WEBHOOK_URL` で届くか、auto-apply を切られた影響が Local 実行の workspace に無いか
  3. ついでに: GitHub secret に `ZABBIX_PASSWORD` が無く、CI の apply では Grafana の Zabbix 用パスワードが既定値 `"zabbix"` になっているはず（`grafana/terragrunt.hcl:66`、未確認）
  4. （軽い）github-runner の destroy が 0 秒で終わり、`stop_timeout = 60` の猶予が効かず登録解除が走らなかった理由
- `GH_RUNNER_PAT` の期限は 2027-12-10。切れるとランナーの再登録ができず CI が止まる
- E. （軽い）gitleaks.yml と mcp-ci.yml の Action はまだタグ参照のまま。SHA で固定した Action は Renovate も Dependabot も追従しないので、上げるときは手で替える。terraform / terragrunt の版を上げるときは、workflow の照合値も替える

以前からのもの:

1. Zabbix 8.0: 4 リポジトリに `alpine-8.0.1` が載るのを待つ。載ったらタグの既定値（`terraform/envs/local/zabbix/terragrunt.hcl`、`terraform/envs/local/zabbix-agent/terragrunt.hcl`、`config/zabbix/server/Dockerfile`）を上げ、`docs/zabbix-8-upgrade.md` の 2 のリハーサルをそのタグで撃ち直してから、3 以降へ進む。ユーザーの決定（2026-11-05、11-06 に再確認）: 本番は 8.0.1 を待つ。理由: `.0` は動かし続けて初めて出る不具合の修正前で、DB の移行は戻せず切り戻すと移行後のデータを失う。MCP も、運用する版とセットで使い始める（手元の写しで先に試す案は見送った）。公式の予定は無く、過去の `.0` → `.1` は 21〜48 日なので、11 月下旬〜12 月下旬と推定。11 月の最終週から覗く。MCP は読み取り専用のまま。`ZBX_MCP_ALLOWEDIP` は、RTX の DHCP レンジを含む `/26` に決めた（2026-11-06 のユーザーの決定。VPN の接続先も同じプールなので許可に入るのは想定内。公開リポジトリなので値は書かない）。secret は 2026-11-06 に登録した。RTX の設定では、8443 は IPv4 でも IPv6 でも外から通していない（2026-11-06 に `show config` で確認）。MCP の起動後に、実際に外からも叩いて確かめる。PR は 8.0.1 まで作らない（マージすると本番に適用される）
2. （軽い）`scripts/build-wow-exporter.sh` の `rsync` に `--exclude .venv` を足す。手元のテスト用 venv まで送られ、build context が 27.68MB になっていた（イメージの中身には入らない）
3. （軽い・別件）新規パスと上位パスのラベルは 64 文字で切っており（`main.py` の `k[:64]`）、先頭 64 文字が同じ別のパスは同じ系列に上書きされる（Codex の指摘、コードで確認）。長いパスでたまに起きる程度
4. NAS の容量: `/volume1` が 99.5%、`/volumeUSB1/usbshare` が 100%（`SynologyDiskHighUsage`）。何を消すか移すかはユーザーの判断
5. 自宅サーバーごと落ちると Alertmanager も止まり、誰も気づけない。外から生存を見る仕組みを検討する（未着手）
6. ランナーのイメージタグを 30 日以内に追従させる仕組み（自動アップデートを止めたため）。次の版が出たら上げる
7. HCP トークンの期限を週 1 で見るワークフロー（未着手。GitHub 側ランナーか自宅ランナーかが未決）
8. CVE-2026-98432: https://ubuntu.com/security/CVE-2026-98432 で 24.04 の `linux` に修正版が出たら、このサーバーのカーネルを更新して再起動する（未適用の 78 件も合わせて当てるかは、その時に決める）。カーネルが上がったのを確かめてから、`~/repos/pi-ops` で `ansible-playbook playbooks/mitigate-cve-2026-98432.yml -K --limit monitoring-lab -e cve_mode=absent` を打つ。sudo のパスワードが要るので、本物の端末で打つ
9. （軽い）`categorize_path` は `%2e` を含むだけでパストラバーサルにする。`/%2eaws/s3/config.json`（`.aws` を符号化しただけで、狙いは認証情報）もトラバーサルになる。急がない

## 決定事項・メモ

- **`git switch -c X origin/master` で作ったブランチは origin/master を追跡する**（2026-12-09）。引数なしの `git push` は master に向かいかねない。push は `git push -u origin X:X` と、push 先を明示する
- **SESSION_STATE.md の最新は、master ではなく作業中のブランチにあることがある**（2026-12-09 に、master の 11-01 版を土台に書いてしまい、取り消した）。書く前に `git log --all -3 -- SESSION_STATE.md` で、どのブランチが新しいかを見る
- labo の `.gitignore` は CRLF。Python で書き換えるときは `newline=''` を使う。使わないと全行の差分になる
- infra-guard はプロンプトの文中にある「apply」にも反応する。codex-review へのプロンプトはファイルに書いて `-f` で渡す
- plan ジョブの成否は、ジョブの pass やステップの conclusion では判断できない（`continue-on-error` があるため）。「Fail if plan failed」が skipped かどうかで見る。ログの行頭にはジョブ名とステップ名が付くので、`^` を付けた grep では拾えない

- **`master` のまま `scripts/setup-remote-config.sh` を実行しない**（`feat/zabbix-8-prep` のマージまで）。本番の `init-zabbix-server.sh` は `docker-entrypoint.sh` を経由するが、master の版は経由しない。上書きして再起動すると `ZBX_DB_*` が渡らず、server は DB に繋がらないはず（実際に動かしては確かめていない）。ブランチではこのスクリプトを廃止した。本番ホストのファイルは、切り戻しに要るので移行後もしばらく残す
- **`.env` の `DOCKER_HOST=npipe:...` は 2026-11-06 にコメントにした**（Windows 側から写した名残。`grep -c '^DOCKER_HOST=' .env` は 0）。この値があると手元の `docker` が `Failed to initialize: protocol not available` で止まる。別のマシンに写した `.env` やスキルの注意書きには同じ罠が残りうる。Terraform は `TF_DOCKER_HOST` を見るので、この値を使わない
- `ZBX_ALLOWEDIP` は CIDR とカンマ区切りが効く（2026-11-06 に手元の使い捨て環境で確認。範囲内は 401、範囲外は 403）。`.1-.50` のような範囲指定は効かず、起動時のエラーも無いまま全部 403 になる。LAN から公開ポート経由で繋いだときに送信元 IP がそのまま届くかは未確認で、移行後に見る。403 になればまずここを疑う
- 8.0 のイメージは entrypoint が Go のバイナリで、`docker-entrypoint.sh` は無い。既定のユーザーは 1997。`/var/lib/zabbix` のボリュームは既に 1997 の所有
- MCP の `ZBX_ALLOWEDIP` は GitHub secret `ZBX_MCP_ALLOWEDIP` から渡す（未設定なら loopback のみ）。ツールのルールを書くと既定の拒否リストは置き換わるので、許可リストで書いている
- 本番で `docker run` すると、読み取りの確認でもイメージの pull が起きる（2026-11-05 に `alpine:3.20` を入れてしまい削除した）。確認は動いているコンテナへの `docker exec` で行う
- `check_switchbot.py` のタイムアウトが、移行前からログに出ている（2026-11-05 に確認）。移行後の確認では頻度を比べる

- **応答の中で英字だけの行が「（英語の行を伏せた。日本語での書き直しを待て）」に置き換わり、ユーザーに届かないことがある**（2026-11-01、`!` で打つコマンドを 2 回取りこぼした）。どこで伏せているかは未調査。コマンドを渡すときは「打つコマンド → ! …」のように、日本語と同じ行に入れる
- **PR のマージは Claude からは止められることがある**（2026-11-01、auto mode の判定が `Merge Without Review` で拒否した）。ユーザーがその PR のマージをはっきり指示したときは通った。予告に対してユーザーが別の操作で応じただけでは、マージの許可と読まない
- **`docker logs` が当てにならないことがある**（2026-11-01、Grafana コンテナ）。`--since` が 0 行を返した（2 回）。`--tail 2000` は今日の行を 1 行も返さず、10/27〜10/28 の古い 175 行だけを返した（log driver は `json-file`、ローテーション設定なし。理由は未調査）。`--tail 300` は正しかった。件数を小さくして取り、`t=` の最小・最大を確かめてから数える。ssh の中で awk や grep を何重にも引用すると崩れるので、ログは手元に持ってきて Python で数える
- **wow-exporter のカウンタは、再起動をまたいで続く**（#174 以降）。件数を期間で見るなら `increase(wowhoneypot_http_requests_total[$__range])` を使う。重複を除いた IP 数と上位の一覧は、任意の期間では出せないので `wowhoneypot_recent_*{window="1h|24h|7d"}` を使う。折りたたみ行の累計は「#174 導入以後の通算」になった
- `checkpoint.json` を消すと、次の起動で全部を数え直し、`increase()` が 1 回跳ねる。`first_seen.json` を消すと、手元のログにあるパスがすべて既知として記録し直される
- wow-exporter のテストは `uv venv` で作った venv で動かす（`python3 -m venv` は ensurepip が無く失敗する）。`config/wow-exporter` で `python -m pytest tests`
- wow-exporter のログはホストの `/data/wow-logs` には無い。名前付きボリューム `monitoring-lab-wow_logs` なので、`docker exec monitoring-lab-wow-exporter …` で読む
- Grafana の API（`/api/search` 等）は認証が要る。パスワードは `.env` の `GRAFANA_ADMIN_PASSWORD`。Claude から見られるのは health とコンテナのログまで
- 見た目の調整は、マージの前に手元のファイルをそのまま配り（`! bash scripts/sync-config.sh grafana`）、ユーザーに画面で見てもらってから commit する。配り直せば戻るので、取り返しはつく
- ローテーションの検知は、同期側は「VPS 側が手元より小さい」こと、exporter 側は先頭のハッシュに頼る。同期が 1 周期（週）以上止まると、`.1` も上書きされて取りこぼす
- WOW_VPS_HOST の注入経路: GitHub secret → apply workflow の env → `terragrunt.hcl` の `get_env` → コンテナの env
- イメージは `wow-exporter:latest` 固定なので、作り直しただけではコンテナは入れ替わらない。env かマウントの変更で作り直させる。ビルドはマージの前に行う（`! ( set -a; . ./.env; set +a; bash scripts/build-wow-exporter.sh )`）
- VPS のホスト鍵が変わったら、同期は `Host key verification failed` で止まる。指紋を独立の経路で確かめてから `/home/ubuntu/.ssh/wow-exporter-known_hosts` を差し替える。**指紋やホスト名は、このリポジトリのファイルにも commit メッセージにも書かない**（公開リポジトリ。値は honeypot-vps の SESSION_STATE にある）
- 定期実行のワークフローは、GitHub が自動で止めることがある（`disabled_inactivity`）。止まっても通知は来ない。`gh workflow list --all` で時々見る
- 手元で terragrunt を回すときは CI と同じ版を使う: `mise exec terraform@1.10.5 terragrunt@0.68.0 -- terragrunt …`。plan は env を平文で出すので、値を伏せて表示する
- HCP Terraform のトークン `monitoring-lab-cli-2026-12`（ユーザートークン）は 2027-12-16 に期限切れ（2026-12-16 に替えた。前の `monitoring-lab-cli` は 2027-10-25 期限だった）。差し替えは GitHub secret `TF_API_TOKEN` と `.env` の `TF_TOKEN_app_terraform_io` の 2 か所
- github-runner を作り直すと、古いセッションが GitHub 側に残り、新しいコンテナは `A session for this runner already exists.` を数分繰り返す（2026-12-16 は約 2 分 40 秒）。待てば `Listening for Jobs` になる。API の online だけでは新旧の区別がつかないので、ログで確かめる
- ユーザーが打った `! コマンド` が、bash モードに入らずふつうのメッセージとして届くことがある（2026-12-16）。`<bash-stdout>` が付いていなければ、実行されていない
- Vault はサーバーを再起動すると sealed に戻る（5 本中 3 本で開く）。開け方: リポジトリ直下で `! ( set -a; . ./.env; set +a; for i in 1 2 3; do eval "k=\$VAULT_UNSEAL_KEY_$i"; printf '{"key":"%s"}' "$k" | ssh "${TARGET_USER:-ubuntu}@${TARGET_HOST}" 'curl -sk -X PUT --data @- https://127.0.0.1:8200/v1/sys/unseal' | python3 -c 'import sys,json; s=json.load(sys.stdin); print("sealed", s["sealed"], "progress", s["progress"], "/", s["t"])'; done )`。3 行目が `sealed False` なら開いた
- infra-guard フックは `.env` や `.ssh` を含むコマンドと、terraform/terragrunt の apply を含む文字列（commit メッセージも）を止める。ユーザーが `!` で打つか、メッセージをファイルに書いて `git commit -F` を使う
- 2026-11-01 08:17Z と 09:46Z の再起動による `increase()` の跳ねは記録されていて消せない。その時刻を含む表示期間では、件数が多めに出る（11-14 の #199 の入れ替えでは跳ねなかった）
- `gh pr merge` は手元の `origin/master` を動かさない。マージの直後にブランチを切るときは、先に `git fetch origin master` する（2026-11-14、マージ前の master から切ってしまい、載せ直した）
- `wow-exporter` の新規パスは、7 日の件数の多い順に上位 20 件（`TOP_N`）しか出ない。ダッシュボードで絞っても、20 件から漏れたものは戻らない。24h の数は全件を数えた値（11-14 で 146）
- infra-guard は、heredoc で書くファイルの中身に `.env`・`.ssh` の文字列があるだけでも止める（2026-11-14）。そういうファイルは Write ツールで書く
- `terragrunt hclfmt --terragrunt-check` は `terraform/envs/local/grafana/terragrunt.hcl` で失敗する。master でも同じなので、変更を確かめるときは master と比べる（2026-11-14）。zabbix のブランチでも整形チェックは通らず、`hclvalidate` は通る
