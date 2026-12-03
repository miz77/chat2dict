# エージェントとの会話履歴を用いた Mozkey 用外部辞書の更新

Claude Code や Codex との会話を手がかりに、日本語で文章を書くときに変換しづらい専門用語を、エージェントが Mozkey の外部辞書に足します。どの言葉を選ぶか、どの読みでどの表記を出すかは AI に任せます。どのスケジューラーからも、同じ [共通プロンプト](PROMPT.md) を用います。

## 使い始める

1. ChatGPT アプリで  **Codex** を選びます。
2. 下の依頼文をチャットに貼り付けます。使いたい履歴や実行時刻が決まっていれば、あわせて伝えてください。

   ```text
   https://github.com/miz77/chat2dict をこのMacにクローンして、READMEに沿ってセットアップして。
   私のCodexの会話履歴から、日本語で書くときに変換しづらい専門用語を選んで、Mozkeyの外部辞書を作って。Mozkeyへの登録と、毎日1回の自動更新の設定までお願い。時刻は任せます。
   ```

## エージェント向けの初期設定

1. 指定されたリポジトリを、次回も使える Mac 上の作業フォルダにクローンします。同じリポジトリをすでにクローンしてあれば、そのフォルダを使います。
2. [PROMPT.md](PROMPT.md) に沿って辞書を作ります。Codex の場合は `~/.codex/sessions/` と `~/.codex/archived_sessions/` の本人の会話を参照します。クローン先を基準に、辞書は `local/codex.tsv`、進捗は `local/codex-checked-through.txt` に保存します。初回は直近2週間、進捗があればその続きが対象です。利用者が指定した履歴・期間があればそちらを使います。
3. Mozkey の「設定 → 辞書 → 外部辞書の設定…」で、作成した TSV を追加します。「外部辞書を使用する」を有効にし、「決定」を押して設定を保存します。登録済みなら、その TSV が有効か確認します。[Mozkey の外部辞書の使い方](https://github.com/koyasi777/mozkey/blob/v1.2.0/README.md#外部辞書tsv-ファイルの動的読み込み)
4. エージェントのローカル定期タスクを設定します。Codex ではこのチャットに1日1回の更新を予約します。各回の指示には、読む履歴、`PROMPT.md`、辞書、進捗ファイルの実際の絶対パスを記し、`PROMPT.md` に従って前回の続きから更新するよう依頼します。同じ辞書の更新予約があれば再利用します。[チャットでの定期実行](https://learn.chatgpt.com/docs/automations?surface=app#schedule-a-task-inside-a-chat)

設定後は、辞書の保存先と初回の追加件数、Mozkey への登録状況、予約した時刻を利用者に伝えます。エージェントが Mozkey の設定画面を操作できない場合も、辞書作成と更新予約まで済ませ、利用者には手順3で選ぶ TSV の場所を案内します。

| エージェント | 定期実行に使う機能 | 履歴の参照先 |
| --- | --- | --- |
| Claude Code | Claude Desktop の Code でローカル定期タスクを作成。[公式ガイド](https://code.claude.com/docs/en/desktop-scheduled-tasks) | ローカル CLI の標準保存先は `~/.claude/projects/`。本人のメッセージに含まれる本文を使う。[履歴の仕様](https://code.claude.com/docs/en/sessions#where-transcripts-are-stored) |

辞書と進捗には、**どの会話から作るか**で名前を付けます。Claude Code の履歴なら、たとえば `local/claude.tsv` と `local/claude-checked-through.txt` です。その履歴を読める別のエージェントに予約を移すときは、古い予約を停止し、新しい予約に同じ履歴・辞書・進捗を指定すれば続きから扱えます。新しい種類の履歴を加えるときは、その履歴用の TSV を Mozkey にもう一つ登録します。
