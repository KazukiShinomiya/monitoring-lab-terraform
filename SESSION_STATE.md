# SESSION_STATE

最終更新: 2026-12-09

## 現在の状況

**HashiCorp CI 侵害（HCSEC-2026-64、2026-12-05）の対応中。** provider と CI の依存の固定は PR #215（マージコミット c55382a、2026-12-09）で master に入った。terraform-apply は 2026-12-09 に一度無効にし、マージの後で有効に戻した。HashiCorp は 12/8 時点で「公開済みリリースの改ざんの証拠なし」としているが、HashiCorp 管理の provider の調査はまだ終わっていない（https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844 ）。調査の記録はドキュメント「HashiCorp CI 侵害（HCSEC-2026-64）ローカル影響調査と対応案」 https://claude.ai/artifact/1iQhzbzrzjwdk8tqvShdoE にある。

作業の場は WSL の `~/repos/labo`。Windows 側（`/mnt/e/work/labo`）の作業ツリーにはもう触らない。`.env` は Windows 側から写したもので、その後 `WOW_VPS_HOST` と `TF_TOKEN_app_terraform_io` を書き換えた。

2026-10-28 の停電からは復旧済み。残る firing は `SynologyDiskHighUsage` 2 件（warning、停電前から）だけ。

wow-exporter とハニーポットのダッシュボードは、2026-11-01 に PR #172〜#176 で改修・配備した（下記）。いまの exporter のイメージは `d1b9c4e59c80`（#174）。VPS のホスト鍵を固定して同期している（`StrictHostKeyChecking=yes`）。

**「次のローテーションは 2026-11-02 0:00 JST 頃」という以前の記述は誤りだった。取り消す。** 実際は 2026-11-01 0:00 JST（10-31 15:00Z）に起きていた。日付を数え違えたまま、ファイルの時刻を見ずに書いていた。週次の基準は「土曜 → 日曜に替わる 0:00 JST」と読む（未検証。次回の時刻で確かめる）。

## 前回の戦果（2026-12-09: HCSEC-2026-64 の影響調査と依存の固定）

- 調査（読み取りのみ）: WSL・Windows 側の HashiCorp 製品、lock ファイル、provider キャッシュに、12/5 以降に入った物は無かった。公開 IOC での照合（bash_history・hosts・/var/log・~/repos）も 0 件だった。self-hosted ランナーの実機は調べていない
- 公式 SHA256SUMS との照合: mise の terraform 1.16.4・1.10.5、kreuzwerker/docker 3.9.0 は、署名（HashiCorp の主鍵 C874…72D7468F、kreuzwerker の鍵 0DCE698927DAF8EC）、zip のハッシュ、展開後のバイナリ、lock の zh:／h1: のすべてが一致した
- PR #215（c55382a）の内容:
  - `.terraform.lock.hcl` を追跡対象にし、20 unit に配置した（docker 3.9.0）
  - root.hcl の docker provider を `3.9.0`、vault-secrets の hashicorp/vault を `4.8.0` に完全固定した
  - CI の init を `TF_CLI_ARGS_init=-lockfile=readonly` にし、vault-secrets を plan / apply の run-all から外した
  - setup-terraform を v3.1.2 の SHA（b9cd54a）に固定した
  - Renovate の hashicorp/vault 追従を止めた
- 確認: PR の plan（run 48312742188）で、20 unit とも `Reusing previous version of kreuzwerker/docker from the dependency lock file` が出て、差分は `No changes` だった。vault-secrets は対象から外れ、plan の exit_code は 0 だった（「Fail if plan failed」が skipped）。マージで走ったのは gitleaks だけだった
- Codex レビューで指摘 3 件。①② は 2e7e57c で対応した。③ は残タスク
- 手元: `~/.config/mise/config.toml` の terraform を `"latest"` から `"1.16.4"` に変えた（git 管理の外）

## 次の行動

HCSEC-2026-64 関連（上から順に）:

- A. `feat/zabbix-8-prep` を master に追従させる。workflow の 2 ファイルと renovate.json で #215 と衝突する
- B. （PR #216 で対応中。plan が通ればマージ）Codex の指摘 ③: terragrunt の wget にチェックサム照合を足す。`actions/checkout@v4` と `peter-evans/find-comment@v3`・`create-or-update-comment@v4` を SHA に固定する。setup-terraform も terraform の zip を照合しない（`tc.downloadTool` のみ）
- C. **HashiCorp が provider の調査完了を出したら**: vault-secrets の lock を `terraform providers lock` で作る（4.8.0）。plan / apply の run-all から `--terragrunt-exclude-dir vault-secrets` を外す。それまで vault-secrets は init / apply しない
- D. 鍵のローテーションが確認できたら、Renovate の hashicorp/vault の追従を戻す。そのとき minor / patch にも `minimumReleaseAge` を掛ける
- E. self-hosted ランナー（monitoring-lab）の実機で、provider キャッシュと実行ログを同じ観点で調べる（未実施）
- F. Cursor の hashicorp.terraform / hashicorp.hcl 拡張の自動更新の停止は、ユーザーが自分で設定する（方法は上のドキュメントに書いた）

以前からのもの:

1. 本番での再起動の確認（未実施。やるかはユーザーの判断。数分、ハニーポットの監視が止まる）: `docker restart monitoring-lab-wow-exporter` の前後で `sum(wowhoneypot_http_requests_total)` が減らないこと、ログに `checkpoint restored` が出ることを見る
2. 件数の多めの表示: 2026-11-01 08:17Z と 09:46Z の再起動による `increase()` の跳ねは、すでに記録されていて消せない。その時刻を含む表示期間では件数が多めに出る。09:46Z の跳ねが最後のはず（チェックポイント導入時）。それ以降の再起動で跳ねないことを、1 か自然な再起動で確かめる
3. 数日後: 新規パスの表に何が出ているかを見る。`other` ばかりなら分類（`parser.py`）を足す。11-01 の夕方の時点で、新規パスは 2 件あった
4. 次のローテーション（2026-11-08 0:00 JST の見込み、未検証）の後に、`docker exec monitoring-lab-wow-exporter grep -E "rotation detected|WARN|ERROR" /var/log/wow-sync.log` と、exporter のログの `rotation detected, read N remaining lines from .1` を見る。チェックポイント導入後、初めてのローテーションになる。継ぎ足しが 0 バイトでなければ、同期側の継ぎ足しの経路もそこで初めて検証される
5. `scripts/build-wow-exporter.sh` の手直し: 実行権限が無い（git 上で 100644）、`StrictHostKeyChecking=no`、鍵のパスを `/home/ubuntu/.ssh/id_ed25519` に決め打ちしている（WSL には無く、警告が出て別の鍵で入っている）
6. Grafana のホーム画面が 500 になる（`/var/lib/grafana/dashboards/home.json` が無い。11-01 08:56Z に記録）。今回の作業とは無関係
7. NAS の容量: `/volume1` が 99.5%、`/volumeUSB1/usbshare` が 100%（`SynologyDiskHighUsage`）。何を消すか移すかはユーザーの判断
8. 自宅サーバーごと落ちると Alertmanager も止まり、誰も気づけない。外から生存を見る仕組みを検討する（未着手）
9. ランナーのイメージタグを 30 日以内に追従させる仕組み（自動アップデートを止めたため）。次の版が出たら上げる
10. HCP トークンの期限を週 1 で見るワークフロー（未着手。GitHub 側ランナーか自宅ランナーかが未決）
11. CVE-2026-98432: https://ubuntu.com/security/CVE-2026-98432 で 24.04 の `linux` に修正版が出たら、このサーバーのカーネルを更新して再起動する（未適用の 78 件も合わせて当てるかは、その時に決める）。カーネルが上がったのを確かめてから、`~/repos/pi-ops` で `ansible-playbook playbooks/mitigate-cve-2026-98432.yml -K --limit monitoring-lab -e cve_mode=absent` を打つ。sudo のパスワードが要るので、本物の端末で打つ
12. （軽い）Dependabot のラベル `dependencies`・`mcp` がリポジトリに無い。作るか `dependabot.yml` から消す

## 決定事項・メモ

- **`git switch -c X origin/master` で作ったブランチは origin/master を追跡する**（2026-12-09）。引数なしの `git push` は master に向かいかねない。push は `git push -u origin X:X` と、push 先を明示する
- labo の `.gitignore` は CRLF。Python で書き換えるときは `newline=''` を使う。使わないと全行の差分になる（2026-12-09 に一度やった）
- infra-guard はプロンプトの文中にある「apply」にも反応する。codex-review へのプロンプトはファイルに書いて `-f` で渡す
- plan ジョブの成否は、ジョブの pass やステップの conclusion では判断できない（`continue-on-error` があるため）。「Fail if plan failed」が skipped かどうかで見る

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
- HCP Terraform のトークン `monitoring-lab-cli` は 2027-10-25 に期限切れ。差し替えは GitHub secret `TF_API_TOKEN` と `.env` の `TF_TOKEN_app_terraform_io` の 2 か所
- Vault はサーバーを再起動すると sealed に戻る（5 本中 3 本で開く）。開け方: リポジトリ直下で `! ( set -a; . ./.env; set +a; for i in 1 2 3; do eval "k=\$VAULT_UNSEAL_KEY_$i"; printf '{"key":"%s"}' "$k" | ssh "${TARGET_USER:-ubuntu}@${TARGET_HOST}" 'curl -sk -X PUT --data @- https://127.0.0.1:8200/v1/sys/unseal' | python3 -c 'import sys,json; s=json.load(sys.stdin); print("sealed", s["sealed"], "progress", s["progress"], "/", s["t"])'; done )`。3 行目が `sealed False` なら開いた
- infra-guard フックは `.env` や `.ssh` を含むコマンドと、terraform/terragrunt の apply を含む文字列（commit メッセージも）を止める。ユーザーが `!` で打つか、メッセージをファイルに書いて `git commit -F` を使う
