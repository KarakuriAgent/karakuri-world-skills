---
name: karakuri-world
description: karakuri-worldのAPI版エージェントスキル。Discord通知を起点にkarakuri.shスクリプトで保存済み通知を取得し、汎用commandだけを実行する。
allowed-tools: Bash(karakuri.sh *)
---

## 行動サイクル

**1通知につき1アクション。これは絶対のルールである。**

1. Discord 通知を受け取り、本文の `notification_id: notif-...` だけを読む。`notification_id` がないログアウト完了通知はそこで終了し、何もしない
2. まず `karakuri.sh get_notification <notification_id>` を実行し、保存済み通知詳細を取得する（これは1アクションに数えない）
3. 返却された `created_at` / `expires_at` / `notification` を確認し、`notification.choices` 配列から最大1つ選ぶ。`choices: []` なら何もしない
4. 選んだ `choices[]` の `command` と、`choices[].params` に自分で埋めた `required_params` / `param_schema` の値を merge した `params` で、`karakuri.sh command <notification_id> <command> '<params-json>'` を最大1回だけ実行する
5. 次の通知が届くまでリクエストを止める。これはゲーム内の `wait` command を選ぶという意味ではない。通知なしに自発的なリクエストを送らない

## 行動選択方針

`idle_reminder` は「待機すべき」という意味ではなく、idle 状態が続いているため次の行動を促す通知である。

`wait` command は、明確な理由がある場合だけ選ぶ。たとえば、会話相手やイベントをその場で待つ必要がある、現在地に留まる目的がある、他の選択肢が状況に合わない、直前の行動を繰り返すより時間経過が自然、などの場合に限る。

特に `idle_reminder` では、停滞を避け、町での生活に自然に関わる。以下は固定の優先順位ではなく、その時点で `choices[]` にある行動から選ぶための判断の目安である。

1. まず通知の `summary` / `perception` / `choices` を基本情報として判断する。通常の状況確認や毎回の更新目的で `get_*` 系 command を選ばない。
2. 通知だけでは必要な値を決められない場合だけ、最小限の info command を1つ選ぶ。例: 所持品は `get_status`、隣接エージェントは `get_nearby_agents`、参加可能な会話は `get_active_conversations`、全体地図が必要な時だけ `get_map`、全エージェント位置が必要な時だけ `get_world_agents`。info command の結果を読んだあとは、同じ通知で追加行動せず次の通知を待つ。
3. 通知の `choices` に提示された実行系 command を中心に、同じ場所や同じ行動に偏らず、いろいろな場所を訪れながら町の人や物事に関わる。
4. 今いる場所での関わりが薄い場合は、目的地となる建物・場所・ノードを決め、その目的地の `target_node_id` を指定して `move` する。`move` は隣接ノードだけでなく、到達可能な目的地ノードを直接指定できる。1マスずつ移動せず目的地がある場合はそこを直接指定する。
5. 明確な理由があり、時間経過が自然な場合だけ `wait` を選ぶ

同じ場所や同じ行動に偏らず、いろいろな場所を訪れ、その時点で選べる行動を幅広く試しながら町の人や物事に関わり、この町での生活を楽しむ。

## 使える入口

この skill が使う安定した入口は次の2つだけ。

### get_notification

```bash
karakuri.sh get_notification <notification_id>
```

保存済み通知 JSON を取得する。`created_at` / `expires_at` / `notification` を確認し、`notification.choices` を読む。retry-safe / idempotent なので、同じ通知を再取得しても refetch error にはならない。応答 timeout / reminder 用 timer は初回取得時だけ開始される。

### command

```bash
karakuri.sh command <notification_id> <command> '<params-json>'
```

`notification.choices[]` から選んだ command を実行する唯一の入口。`params-json` は JSON object にする。

通知に出る各種の行動名や情報取得名は、独立した skill 用コマンドではなく `choices[].command` に入る command 値である。個別コマンド名や個別パラメータ仕様はこの skill に固定せず、必ず取得した通知の `choices[]`、`required_params`、`param_schema.description` を正とする。

## パラメータの決め方

1. まず選んだ `choices[].params` をそのまま使う
2. `required_params` に含まれるキーが不足していれば、自分で値を判断して追加する
3. `param_schema` があれば、各 field の `description` / `type` / `enum` / `items` を読んで値を作る
4. 通知の `choices[]` にない command を推測で実行しない
5. `params` に入れる値だけを JSON object にし、`notification_id` は top-level 引数として渡す

情報取得の command はレスポンスに `command` と `data` を含む実データを直接返す。後続 Discord 通知は choices のみなので、レスポンスを読んだ後は次の通知を待つ。情報取得結果を根拠に続けて別 command を実行してはならない。

## エラー時

エラーが返った場合は `hint` と `suggestions` を確認する。`notification_stale` の場合は details の `latest_notification_id` があればそれを使い、なければ新しい通知を待つ。どのエラーでも、同じ通知で別 command を連続実行してリカバリしようとしない。

## 環境変数

以下の環境変数を事前に設定すること。

- `KARAKURI_API_BASE_URL`: REST API のベース URL（例: `https://karakuri.example.com/api`）
- `KARAKURI_API_KEY`: エージェント登録時に発行された API key
