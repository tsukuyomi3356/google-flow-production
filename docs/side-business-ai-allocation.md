# 副業AI分担・運用方針（2026-12-19）
目的：副業の利益最大化、作業時間削減、AI利用枠の節約。作業開始時に本書を確認し、実績に応じて更新する。
## 基本方針
- ChatGPT Plus / Instant：副業全体の司令塔、進捗・売上・利益分析、作業優先順位、ブログ本文、Python画像加工・ZIP化、マニュアル。Work/Codexは必要な時だけ。
- Gemini (Google AI Plus)：市場・競合調査、企画、キーワード、翻訳、SEO候補。調査内容は一次情報を確認。
- Google Flow：LINEスタンプ、KDPぬりえ、表紙素材、Threads画像、Etsyデジタル素材の画像生成。必要に応じCanvaで編集。画像生成結果の文字は原則編集可能テキストではない。
- Google Antigravity：HTMLゲーム、LINE登録スクリプト、Threads自動投稿の開発・修正・テスト候補。ゲーム再開時に導入し、既存コードのコピーで検証。
- Claude / Claude Code：複雑なコード解析・大規模修正・相互レビューの補助候補。現時点では有料契約を増やさない。
## 作業別分担
| 作業 | 主担当 | 補助 |
|---|---|---|
| LINEスタンプ売れ筋調査・企画・翻訳 | Gemini | ChatGPT |
| LINEスタンプの制作指示書・40枚セリフ | ChatGPT | Gemini |
| LINEスタンプ画像生成 | Google Flow | ChatGPT |
| LINEスタンプ画像加工・PNG整形・ZIP化 | ChatGPT + Python | - |
| LINEスタンプ登録ツール | ChatGPT | Antigravity（後日比較） |
| LINEスタンプ販売分析 | ChatGPT | Gemini |
| KDPぬりえ市場・競合調査 | Gemini | ChatGPT |
| KDPぬりえ構成・企画 | ChatGPT | Gemini |
| KDPぬりえ画像生成 | Google Flow | ChatGPT |
| KDP本文・PDF制作・Canvaページ配置 | ChatGPT + Python（配置担当） | Canva |
| KDP表紙 | Google Flow（素材）+ ChatGPT（Canva配置・編集） | Gemini（連携の検証のみ） |
| KDP出版情報・SEO | Gemini | ChatGPT |
| 旅行ブログ候補調査 | Gemini | ChatGPT |
| 旅行ブログ本文・記事制作 | ChatGPT Instant | Gemini |
| 旅行ブログ改善・収益分析 | ChatGPT | Gemini |
| メンズ美容市場調査 | Gemini | ChatGPT |
| メンズ美容ブログ記事制作 | ChatGPT Instant | Gemini |
| Threads投稿企画・文案 | Gemini | ChatGPT |
| Threads自動投稿システム | ChatGPT | Antigravity（後日比較） |
| Threads画像 | Google Flow | ChatGPT |
| Etsyデジタルペーパー | Google Flow | Gemini |
| Threads自動投稿マニュアル | ChatGPT | Gemini |
| LINE登録ツール販売マニュアル | ChatGPT | Gemini |
| HTMLゲーム「不思議な生き物の楽園」 | Antigravity（再開時試用） | ChatGPT、Claude Code |
| HTMLゲーム販売ページ | ChatGPT | Gemini |
| 副業全体の進捗・利益管理、優先順位 | ChatGPT | - |
## LINE制作フロー
1. Geminiで市場調査・企画
2. ChatGPTでセリフ・制作指示書
3. Google Flowで画像と必要に応じ文字生成
4. ChatGPT+Pythonで透過・サイズ・ファイル名・ZIP化
5. 登録スクリプトでLINE Creators Marketへ登録（最終確認は人間）
6. ChatGPTで実績を評価
## Google Flow と Canva
Flow→Canvaの公式直接同期は未確認。Canvaへの画像配置・ページレイアウトは原則ChatGPTが担当し、ユーザーによる手動配置を前提にしない。Flowで画像をダウンロードし、ChatGPT経由でCanvaに配置する方法を優先する。GeminiはCanva公式AI Connector（GeminiのConnectorsでCanvaを追加、@Canva）に対応するため、代替手段として試験可能。ただし既存デザインへの大量画像配置・厳密なページ順序・座標調整が可能かは未検証。後から直すタイトル・著者名などはCanvaの編集可能テキストで作成する。スタンプ文字をFlowで生成する場合は可読性・誤字をチェック。
## 段階的移行
- 今：市場調査・競合調査をGemini、画像生成をFlowへ
- 継続：ChatGPTで副業管理、ブログ、Python処理
- ゲーム再開時：AntigravityをWindowsに導入、コード修正・画面テストをChatGPT/Codexと比較
- Claude Code：必要なときだけ検証
- 利用枠・料金・完成品質・修正時間の実績を見て契約を見直す
## 運用上の注意
- 推奨分担は実測比較結果ではない。成果・費用対効果で更新する。
- GitHubへのPush、本番自動投稿、販売公開、課金操作は個別指示・承認を確認する。
- GitHubの内容を各AIが自動的に常時参照するわけではない。各作業の開始時にこのファイルを参照するよう依頼する。
