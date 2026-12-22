# HANDOFF.md

最終整理：2026-12-22。正本はDドライブ、NASは夜間バックアップ。
通常は「現在の引継ぎ」と「直近の記録」を読み、過去の履歴は必要時だけ参照します。過去AIの完了報告は、その記載だけで再確認済みにはしません。

## 現在の引継ぎ

- **【2026-12-23 01:35 完了】むぎ依頼 `REQ-20261223-001`（信長漫画 画風比較テスト・Nano Banana Pro 採用決定）**：
  - **実施内容**：`insta-comic-panel-generator` のキャラ定義と `REQ-20261223-001` の画風固定指示・4コマ台本で fal.ai 3モデル（軽量・最小サイズ設定、合計 `$0.23`）を生成し目視比較を実施。阿部さん確認の結果、**`Nano Banana Pro` を採用決定**。
  - **比較結果・おすすめモデル**：
    1. **Nano Banana Pro（`fal-ai/nano-banana-pro` / `$0.15/枚` / `928x1152`）— ◎ 採用決定**：縦4コマ構成・日本語セリフ精度（全4コマ崩れなし）・4色限定（白/黒/ベージュ/赤）・影なしベタ塗り・太めラフ線・ゆるい表情すべてが指定通り。
    2. **Seedream 4.5（`fal-ai/bytedance/seedream/v4.5/text-to-image` / `$0.04/枚`）— △**：日本語は概ね読めるが3コマに崩れ、吹き出し尻尾の逆転やゆきこのメガネ消失が発生。
    3. **Recraft V3（`fal-ai/recraft/v3/text-to-image` / `$0.04/枚`）— ×**：日本語描写不可（`PANEL`・壊れた英字混入）、斜め紙面風・指定外の色混入。
  - **PC側保存場所（共有リポ外）**：[`20261223_画風テスト_REQ-20261223-001`](file:///D:/AI_workspace/projects/02_%E8%87%AA%E7%A4%BE%E4%BA%8B%E6%A5%AD%E3%83%BB%E3%83%9E%E3%83%BC%E3%82%B1/%E6%88%A6%E5%9B%BD%E3%83%AA%E3%83%8E%E3%83%99_%E3%82%B3%E3%83%B3%E3%83%86%E3%83%B3%E3%83%84%E7%94%9F%E6%88%90/outputs/20261223_%E7%94%BB%E9%A2%A8%E3%83%86%E3%82%B9%E3%83%88_REQ-20261223-001)（`01_nano_banana_pro.png` / `02_seedream_4_5.jpg` / `03_recraft_v3.webp` / `test_report.json` / `README.md`）。
  - **次の行動**：むぎ側の確認待ち（`D:\AI_workspace_muse.git` へ `HANDOFF.md` プッシュ済み）。

- **【2026-12-23 01:16 作業終了記録】`D:\AI_workspace_muse.git` プッシュ完了（`0ffcd62`）・明日確認ToDo登録（`dec_109〜111`）・日報作成完了**：
  - **実施した最終処理**：
    - `D:\AI_workspace_muse.git` へ `REQ-20261221-001`・`REQ-20261222-001〜008`・記憶ファイル整理結果をコミット＆プッシュ完了（`0ffcd62`）。
    - 不動産売却（沼隈町草深1933-3）について岡本様宛て確認案（6点＋3行カンペ）を作成し、明日の電話確認タスク `dec_110` を登録。
    - 第一興商_カラオケ店の進行確認タスク `dec_111` を登録。12/21・12/22設計進捗報告（短縮版）を作成。
  - **明日の主な継続タスク**：
    - `dec_109`：安城カジカワ 縦型冷蔵庫（JCM・フクシマガリレイ）上部クリアランス＆保証返答待ち、提出済み給排水図面の出路さん確認フォロー。
    - `dec_110`：ライフパートナー岡本様へ不動産売買契約書・重説案の電話確認（仲介手数料・建物価格/建築年・日付/手付解除・賃料精算・添付書類）。
    - `dec_111`：第一興商_カラオケ店の進行確認（お店工務店へ）。
    - `dec_107`：星野アーキテクト年賀状デザイン確認待ち。`ffmpeg` 導入可否の確認。

- **【2026-12-23 00:16 記録】むぎ依頼 `REQ-20261222-005〜008` ＆ 記憶ファイル整理 Q-1〜Q-10 完了（`git push` 確認待ち）**：
  - **記憶ファイル整理（Q-1〜Q-10）**：`日イヅル`（10/14版最新 `.pln` 含む87件）を `東京都港区六本木_日出ずる` へ引き継ぎ、Q-2〜Q-7 を `_archive/cleanup_old_folders_20261222/` へ退避、`加古川ヒューストン` vs `赤坂_笹G` 一本化、旧 `X:\` スキル5件是正＆`sync_skills.py`（64スキル）完了、`deep_clean_audit.mjs` で `projects/` 直下違反 0件・二重保存 0件を確認（Q-8・Q-9 `00_INBOX` 大容量バックアップは残置）。
  - **`REQ-20261222-005`（インスタ投稿新フロー・パース動画化）**：受領確認済み。紫式部・`perspective-pipeline-master` の半透明人物シルエット＆`instagram/` 受け渡し運用と整合確認済み（動画化・翌日19:00予約はむぎ担当）。
  - **`REQ-20261222-006 / 007`（支部AIイベント資料受領・6点調査）**：`shibu-ai-event-data-2026-12-22.zip`（4ファイル）を [`extracted_20261222`](file:///D:/AI_workspace/projects/01_%E5%BB%BA%E7%AF%89%E3%83%BB%E7%8F%BE%E5%A0%B4%E5%8F%97%E8%A8%B7/%E6%94%AF%E9%83%A8%E4%BC%9A%E9%A4%A8/%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E4%BC%81%E7%94%BB_%E5%BB%BA%E7%AF%89%E5%A3%AB%E4%BC%9AAI%E4%BB%95%E4%BA%8B%E5%8A%B9%E7%8E%87%E5%8C%96/extracted_20261222) へ展開。①前回実績詳細＝なし（今回NotebookLM 1本特化版）、②2027-01-14 19:00〜 1F・司会東本さん（正式テーマ・終了時刻・たろうさん役割は未確定）、③1F本番予約確保状況＝未確認、④⑤NotebookLM既存ノート＆LINE Developersローカル資料＝なし（Web収集要）、⑥インスタ宣伝文・画像作成済み（`[要確認]` 確定待ち）。
  - **`REQ-20261222-008`（売買契約書・重説案の確認 ※安全サマリーのみ）**：2026-12-14着メール添付2点を [`契約確認_20261222`](file:///D:/AI_workspace/projects/03_%E4%B8%8D%E5%8B%95%E7%94%A3%E3%83%BB%E5%9C%B0%E5%9F%9F%E9%96%8B%E7%99%BA/%E4%B8%8D%E5%8B%95%E7%94%A3/%E5%A5%91%E7%B4%84%E7%A2%BA%E8%AA%8D_20261222) へ保存し突合点検（外部送信なし）。①直接取引前提に対し「売買の媒介」「仲介手数料別途計算」表記・境界確定費用の買主負担化を要確認、②建物価格内訳の事前検討額とのズレ・低額根拠特約なし・消費税ハイフン表記（免税事業者要件確認）を要確認、③作成年月（令和8年11/12月残存）と一括同時決済／手付解除チェック不整合、④引渡し月賃料精算の書類内矛盾・敷金精算方法未明記・建物建築年の相違・売主連名受取区分未明記、⑤重説添付書類一式が未受領。
  - **次の行動**：`D:\AI_workspace_muse.git` への `git push`（阿部さん承認待ち）、仲介担当岡本氏への契約書・重説確認事項の送付判断。

- **【2026-12-22 20:22 記録】むぎ依頼 `REQ-20261222-001〜004` ＆ `omimi` 仕上表4頁化完了（`git push` 確認待ち）**：
  - **`REQ-20261222-001`（SSH設定戻し確認）**：FW規則・公開鍵（`administrators_authorized_keys` 等）・`sshd` サービスはいずれも削除/不在を確認済み。`OpenSSH.Server*` は管理者権限エラーのため代替確認で `sshd.exe`・CBSパッケージ不在を確認（`NotPresent` 直接表示のみ昇格要）。`status.md` 維持確認済み（`REQ-20261215-003` は不要完了）。
  - **`REQ-20261222-002`（記憶ファイル棚卸し・整理）**：`_archive/cleanup_backup_20261222/` へ原本退避の上、`HANDOFF.md`（175,368 B → 37,539 B / `reviewRequired: false`）・`_archive/handoff/README.md`・`AGENTS.md`・`PROJECT_INDEX.md`・`お店の工務店/GEMINI.md`・スナップショット6件退避（`#1〜#12, #15, #16一部`）を完了。`#13`（巨大 `現在地.md` 分離）・`#14`（旧略称統合）・`#16`（`.obsidian`/`プロジェクト/`/`00_INBOX`等）は承認待ち。定期運用（毎日 `check`／週1軽量／月1フル）を提案。
  - **`REQ-20261222-003`（遥さんテスト分析受領・保管）**：`haruka-tests/`（残置）から [`20261222_小4テスト分析_むぎ連携`](file:///D:/AI_workspace/projects/04_%E3%83%97%E3%83%A9%E3%82%A4%E3%83%99%E3%83%BC%E3%83%88%E3%83%BBFAMILY/%E3%83%97%E3%83%A9%E3%82%A4%E3%83%99%E3%83%BC%E3%83%88/%E5%AD%A6%E6%A0%A1%E3%83%BB%E5%AE%B6%E6%97%8F/%E3%81%AF%E3%82%8B%E3%81%8B_%E3%83%86%E3%82%B9%E3%83%88%E3%83%BB%E5%AD%A6%E7%BF%92%E8%A8%98%E9%8C%B2/20261222_%E5%B0%8F4%E3%83%86%E3%82%B9%E3%83%88%E5%88%86%E6%9E%90_%E3%82%80%E3%81%8E%E9%80%A3%E6%90%BA) へ26ファイル展開保管・[`テスト記録_20261222_小4国語・社会・理科_むぎ連携分析.md`](file:///D:/AI_workspace/projects/04_%E3%83%97%E3%83%A9%E3%82%A4%E3%83%99%E3%83%BC%E3%83%88%E3%83%BBFAMILY/%E3%83%97%E3%83%A9%E3%82%A4%E3%83%99%E3%83%BC%E3%83%88/%E5%AD%A6%E6%A0%A1%E3%83%BB%E5%AE%B6%E6%97%8F/%E3%81%AF%E3%82%8B%E3%81%8B_%E3%83%86%E3%82%B9%E3%83%88%E3%83%BB%E5%AD%A6%E7%BF%92%E8%A8%98%E9%8C%B2/%E3%83%86%E3%82%B9%E3%83%88%E8%A8%98%E9%8C%B2_20261222_%E5%B0%8F4%E5%9B%BD%E8%AA%9E%E3%83%BB%E7%A4%BE%E4%BC%9A%E3%83%BB%E7%90%86%E7%A7%91_%E3%82%80%E3%81%8E%E9%80%A3%E6%90%BA%E5%88%86%E6%9E%90.md) 作成・`お勉強サポーター` 更新完了（社会うら3回連続50/50・理科裏35/50へ伸長、復習は `review-test.html`＋白紙漢字5問＋社会限定語）。
  - **`REQ-20261222-004`（Edits代替・動画編集自動化調査）**：`CapCut 9.5.0`＋`capcut-cli`＋`faster-whisper`＋`PyAV`＋`OpenCV`＋`google-genai` 導入済み、`ffmpeg/ffprobe` CLI と `DaVinci Resolve` 未導入を確認。「`ffmpeg` 追加＋`faster-whisper`＋`CapCut`（3フォルダ方式：`01_お手本/02_素材/03_完成`、無音カット→字幕順）」を提案（導入・検証は承認待ち）。
  - **`omimi（p2600144）` 資料整理**：2026/12/22提案書（10頁）と仕上表（6頁から他案件 `Plus Sauna` P5〜6を削除し4頁化、原本は `_archive/omimi_backups/` 退避）をD正本へ整理。
  - **次の行動**：`D:\AI_workspace_muse.git` への `git push`（阿部さん承認待ち）、`#13/#14/#16残り` の実行可否確認、`ffmpeg` 導入可否確認。

- **【2026-12-22 17:47 反映・安城カジカワ（`p2600056`）施工図・機器選定】**：
  - **完了済み**：12/22 02:33にGDL照明7種＋破線レール展開、`梶川_本体２.pln`（port `19724`）の注記3点・10mm整列・分電盤`FL+1,800`・公式凡例・手描き給排水12箇所置換を実施。12/22 15:48版 `2.2 給排水設備図` 1頁を検図・D正本整理（[`[作成図面]_p2600056_20261222_阿部作成.pdf`](file:///D:/AI_workspace/projects/01_%E5%BB%BA%E7%AF%89%E3%83%BB%E7%8F%BE%E5%A0%B4%E5%8F%97%E8%A8%B7/%E3%81%8A%E5%BA%97%E3%81%AE%E5%B7%A5%E5%8B%99%E5%BA%97/%E6%84%9B%E7%9F%A5%E7%9C%8C%E5%AE%89%E5%9F%8E%E5%B8%82_%E3%82%AB%E3%82%B8%E3%82%AB%E3%83%AF_p2600056/%E5%9B%B3%E9%9D%A2/%5B%E4%BD%9C%E6%88%90%E5%9B%B3%E9%9D%A2%5D_p2600056_20261222_%E9%98%BF%E9%83%A8%E4%BD%9C%E6%88%90.pdf)）しSlack提出済み。出路さんより「電気図面は現場で調整済みのため不要」連絡あり（17:47・`現在地.md` 反映済み）。
  - **未完了・次の行動**：①GT仕様（`GF2-7KII` vs 代官山GT流用）・2槽シンク給湯要否・縦型冷蔵庫下部新設記号（`50,50`/`150,70`）の確認、②縦型冷蔵庫再選定（`dec_096` / `dec_109`：`JCMR-1265F2-IN`・`GRN-122PX1` 上部クリアランス・保証条件の返答待ち）、③`梶川_本体２.pln` 保存（Ctrl+S）＆施工提出前の一式PDF出力・再検図、④検討用コピー（`y=16,000〜22,000`付近）および旧手描き凡例ボックスの整理要否確認。

- **【2026-12-22 02:33 記録】朝ルーチン・Canva整理・年賀状・施工図スキル整備の残事項**：
  - Canva 195件棚卸し（140件移動）・`archicad-construction-drawing` スキル新設・`drawing-checker` 更新・代官山寿司カウンターPDF書き出し完了。
  - **未確認・次の行動**：星野アーキテクト年賀状（Canva `DAHeVLuzV9E`）のデザイン確認待ち（`dec_107`）。

- **【2026-12-21 12:37 記録】MacroDroid 実機LINE通知→Discord開通 ＆ 主要4ルーチン疎結合化**：
  - `collect_morning_brief.mjs --mode=messages`・`organize_inbox_safe.py`・`deep_clean_audit.mjs` を整備し、受信専用ログ確認ルールを `komuten-message-checker` / `morning-secretary-organizer` へ反映・同期完了。
  - **次の行動**：`config/discord_inbox.json` の `#line-通知受信` チャンネルID設定確認と新収集スクリプト継続運用。

- **【2026-12-21 11:46 記録】Instagram投稿素材（古民家ペットサロン2枚＋メモ）＆ むぎ依頼 `REQ-20261221-001`**：
  - 古民家ペットサロン外観・内観（`02.jpg` のみ半透明シルエット＆犬入り）を `D:\AI_workspace_muse.git` へプッシュ済み（むぎによる最終確認・予約投稿待ち）。
  - `REQ-20261221-001`（[`appliances.json`](file:///D:/AI_workspace/projects/04_%E3%83%97%E3%83%A9%E3%82%A4%E3%83%99%E3%83%BC%E3%83%88%E3%83%BBFAMILY/%E3%83%97%E3%83%A9%E3%82%A4%E3%83%99%E3%83%BC%E3%83%88/%E5%AE%B6%E9%9B%BB%E8%A3%BD%E5%93%81%E7%AE%A1%E7%90%86/data/appliances.json) 10件・[`美容ログ.md`](file:///D:/AI_workspace/projects/04_%E3%83%97%E3%83%A9%E3%82%A4%E3%83%99%E3%83%BC%E3%83%88%E3%83%BBFAMILY/%E7%BE%8E%E5%AE%B9/%E7%BE%8E%E5%AE%B9%E3%83%AD%E3%82%B0.md) 統合）はローカル完了（むぎ連携リポへの `git push` 確認待ち）。

- **【2026-12-21 01:07 記録】第一興商_カラオケ店 A-01平面図整理**：
  - [`[作成図面]_第一興商_カラオケ店_20261221_阿部作成.pdf`](file:///D:/AI_workspace/projects/01_%E5%BB%BA%E7%AF%89%E3%83%BB%E7%8F%BE%E5%A0%B4%E5%8F%97%E8%A8%B7/%E3%81%8A%E5%BA%97%E3%81%AE%E5%B7%A5%E5%8B%99%E5%BA%97/%E7%AC%AC%E4%B8%80%E8%88%88%E5%95%86_%E3%82%AB%E3%83%A9%E3%82%AA%E3%82%B1%E5%BA%97/%E5%9B%B3%E9%9D%A2/%5B%E4%BD%9C%E6%88%90%E5%9B%B3%E9%9D%A2%5D_%E7%AC%AC%E4%B8%80%E8%88%88%E5%95%86_%E3%82%AB%E3%83%A9%E3%82%AA%E3%82%B1%E5%BA%97_20261221_%E9%98%BF%E9%83%A8%E4%BD%9C%E6%88%90.pdf) へ整理完了。プロジェクト番号 `p2600xxx` 未確認、デスクトップ旧 `図面.pdf`（2頁）未削除残置。

- **【2026-12-19 01:27 完了】むぎ連携のWindows側SSH設定（`REQ-20261215-003`）不要・撤去完了**：
  - Windows版Museアプリが `status.md` を直接読めるためSSH設定を撤去済み（`dec_083` 解消）。`status.md` の作業開始・節目・完了時上書き運用を継続。

- **【2026-12-18 運用方針・聖徳太子メモリ】トークン節約と履歴保持の両立**：
  - 親（聖徳太子）は意図把握・振り分け・統合に徹し、重い調査・検図・ファイル操作はサブエージェントへ委譲（新規コンテキスト実行）。履歴は `HANDOFF.md`・案件 `現在地.md`/`ログ.md` に保存（`task-relay-runner/SKILL.md`）。

- **【2026-12-18 更新】omimi（`p2600144`）図面・パース・提案書＆残課題まとめ**：
  - **完了済み**：12/18 17:23版正本 [`[作成図面]_p2600144_20261218_2_阿部作成.pdf`](file:///D:/AI_workspace/projects/01_%E5%BB%BA%E7%AF%89%E3%83%BB%E7%8F%BE%E5%A0%B4%E5%8F%97%E8%A8%B7/%E3%81%8A%E5%BA%97%E3%81%AE%E5%B7%A5%E5%8B%99%E5%BA%97/%E6%9D%B1%E4%BA%AC%E9%83%BD%E6%B1%9F%E6%9D%B1%E5%8C%BA%E4%B8%89%E5%A5%BD4-5-2_%E7%8A%AC%E3%82%88%E3%81%86%E3%81%A1%E3%81%88%E3%82%93%EF%BC%86%E3%83%9B%E3%83%86%E3%83%AB_%E6%A0%AA%E5%BC%8F%E4%BC%9A%E7%A4%BEomimi_p2600144/%E5%9B%B3%E9%9D%A2/%5B%E4%BD%9C%E6%88%90%E5%9B%B3%E9%9D%A2%5D_p2600144_20261218_2_%E9%98%BF%E9%83%A8%E4%BD%9C%E6%88%90.pdf) 整理（15:17版の解体範囲不要寸法解消）、一覧表「犬用クレート」訂正・同期、Googleスライド（`1pcBxuVL2nNrZW1V0iqAQwXRYfNJOq2oH80IKBePjePk`）最新化、外観昼夜＋内観8枚パース作成、UB構成図Slack共有、`E-1`凡例66件修復済み。
  - **未完了・次の行動**：①最新図面・一覧表・提案書URLのSlack共有確認、②クレート選定（`dec_097`：木製枠×クリア扉×2段、URL実在確認および `stanza-i.net/product.php?id=609` 未確認）、③`株式会社omimi_本体.pln`（屋外階段・凡例修復後）の `Ctrl+S` 保存状態確認、④必須4点セットのうち未作成の `厨房機器一覧`・`その他一覧表`・`建具表` フォロー。

- **【2026-12-17 07:24〜01:30 記録】ちとせ営業導線・Archicadテンプレ・公式LINE Bot・家電ツール残事項**：
  - **ちとせ営業導線**：フロント商品3万円案内文・`gas/Code.gs`・Instagramプロフィール文案作成済み。残：`dec_087`（GAS反映・再デプロイ）、`dec_088`（Instagramプロフィール更新）、Square決済URL差し込み・特商法リンク確認、公式LINE むぎBotのスマホ実機完走テスト（`dec_075`）。
  - **Archicad・資産管理**：公式テンプレ `.pln` 側の凡例修復（モデルを開いて実施）＆ `dec_089`（フェーズ別発行セット・PDF冊子化）、`dec_039`（東京企画をA企画有岡さん引継済みとして削除可否確認）、家電管理ツール（`家電製品管理/`）の実機ブラウザ表示＆POST保存確認。

- **【2026-12-16 22:08 / 12-14 記録】FIGHT CLUB BASE（`p2600148`）・TMS（オルソ村保守）・支部会館**：
  - **FIGHT CLUB BASE（`p2600148`）**：正式フォルダ・Blender仮白模型作成済み（12/21現調後データの反映待ち）。
  - **TMS（オルソ村保守）**：修正版3件（約11.53GB）を [20261214_TMS修正データ](file:///D:/AI_workspace/projects/02_%E8%87%AA%E7%A4%BE%E4%BA%8B%E6%A5%AD%E3%83%BB%E3%83%9E%E3%83%BC%E3%82%B1/%E3%83%A1%E3%82%BF%E3%83%90%E3%83%BC%E3%82%B9_%E3%82%AA%E3%83%AB%E3%82%BD%E6%9D%91%E4%BF%9D%E5%AE%88/%E5%8F%97%E9%A0%98%E8%B3%87%E6%96%99/20261214_TMS%E4%BF%AE%E6%AD%A3%E3%83%87%E3%83%BC%E3%82%BF) へ解凍済み。**未完了**：4件目 `1214_病院1F病棟欠損分`（PW `1214` 不一致で未DL）、実機確認、Wix管理ダッシュボード（12/17記録済み）対応、`Downloads` の `3D_オリジナルデータ.zip`（4.54GB）削除可否確認。
  - **支部会館**：WordPress `post=990` 本番公開・パンフ入稿済み。残：1/14建築士会AIイベント（40問整備済み）の詳細確認・`post=995/997` 等の銀行振込記載整合。

- **【2026-12-09 / 12-06 記録の残事項】Canvaパンフ・Obsidian・お勉強サポーター**：
  - **空き家パンフレット（`DAHdB2iz8u4`）**：`I-03`（P6中右：壁抜き注意）生成・差替、P3吹き出し `commit` 確認（1/20完成予定）。
  - **Obsidian × ワコム**：`dec_059`（Excalidraw導入＋ワコムペン設定）。※`D:\AI_workspace\.git` は破損オブジェクトありのため注意、むぎ連携は `D:\AI_workspace_muse.git` を使用。
  - **お勉強サポーター**：千春さんノート残り6枚同期（`sync_to_cloud.mjs`）、`英語/` スクショ19枚の扱い確認。

- **【継続リマインド（10〜11月由来・未完了のみ圧縮保持）】**：
  - **Googleフォト退避（`00_INBOX/Googleフォト退避` 12.32GB・`pixel8a_dcim_backup_20261113`）**：Pixel 3 / 3a XL への無料バックアップ転送＆古いPC/NASでの旧Takeout捜索（11/12〜11/22記録）。
  - **Grasshopper × AI（Tapir v1.8.0 / `rhino-mcp`）＆ 両PC共通CAD MCPセットアップ**：Rhinoサンプル3dmの5分体験案内、`【両PC共通】CAD_MCP一括セットアップ.bat`（11/07記録）。
  - **お店の工務店 一気通貫パイプライン E2Eテスト ＆ 厨房標準セット22機種確認**：`apply_equipment_with_plumbing.py` とStage 1〜6通しテスト（10/17・11/11・11/14記録）。
  - **不動産（福山 草深 1933-3）**：売買契約書（16.5万）＋境界確認（30万）の費用折半協議・1/10以降契約進行（[`不動産/現在地.md`](file:///D:/AI_workspace/projects/03_不動産・地域開発/不動産/現在地.md)）。
  - **他継続案件**：`代官山寿司（p2600023）`（12/16パース＆A-04フード変更PDF整理済み・サイン/GT最終返答待ち）、`赤坂 笹G`・`大樹町`・`関大前WHPJ`・`Discord開発`（`オープン黒` 等）は各案件 `現在地.md` を参照。
  - **お掃除（`REQ-20261222-002`）未着手の保留確認事項**：#13 巨大 `現在地.md`（代官山寿司・カジカワ・加古川ヒューストン）の `ログ.md` 分離、#14 統合済み旧略称フォルダ（`日イヅル` / `群馬` / `北海道大樹町_...` / `千春の学びマップ`二重入れ子 / `赤坂`親子統合）の退避・統合、#16 `projects/.obsidian`・`projects/プロジェクト/` 削除/退避、`00_INBOX` 滞留整理、旧 `X:\` スキル5件是正。

## 過去の要確認事項への入口

古い「次の行動」「未完了」「着手待ち」を含む記録は、最新資料との照合前なので現在も未完了とは断定しません。移動を完了認定にしないでください。
- **2026年8月〜9月**：全候補は [履歴目録・要確認候補（8〜9月）](_archive/handoff/README.md#pending) 参照。主要照合項目：年金機構調査票（[`2026-09`](_archive/handoff/HANDOFF_2026-09.md#h0078)）、Discord紐ほどきゲーム（[`#h0011`](_archive/handoff/HANDOFF_2026-09.md#h0011)等）、専属PM秘書検収（[`#h0014`](_archive/handoff/HANDOFF_2026-09.md#h0014)）、支部会館旧残作業（[`#h0224`](_archive/handoff/HANDOFF_2026-09.md#h0224)）、関大前WHPJ施工図（[`#h0050`](_archive/handoff/HANDOFF_2026-09.md#h0050)）。
- **2026年10月〜11月（216件）**：2026-12-22棚卸しにて [履歴目録・2026年10月〜11月の要確認候補](_archive/handoff/README.md#pending-2026-10-11) へ一括移管（原文は `HANDOFF_2026-10.md`・`HANDOFF_2026-11.md` に保持）。

## 過去の履歴

- [2026年8月](_archive/handoff/HANDOFF_2026-08.md)
- [2026年9月](_archive/handoff/HANDOFF_2026-09.md)
- [2026年10月](_archive/handoff/HANDOFF_2026-10.md)
- [2026年11月](_archive/handoff/HANDOFF_2026-11.md)
- [旧前書き・Gitルールの履歴](_archive/handoff/HANDOFF_undated.md)
- [履歴目録・保存確認](_archive/handoff/README.md)

## 直近の記録

### 2026-12-19 01:27 担当AI：聖徳太子（Codex）：むぎ連携SSH設定の撤去・REQ-20261215-003対応不要記録

- 状態: 完了
- 作業: REQ-20261215-003（Windows側SSH設定）は、Windows版Museアプリ経由でむぎがPCファイル（status.md）を直接読めるようになったため不要と記録し、先に手動実行されたSSH設定を撤去した。作業前確認（2026-12-19 01:01 JST、管理者昇格）：sshdサービス・HKLM:\SYSTEM\CurrentControlSet\Services\sshd・sshd.exe・sshd_config・22番待受・sshdプロセスはいずれも存在せず、FW規則「OpenSSH-Tailscale」もActiveStore/PersistentStore/netshに無し（既存のTailscale-Processのみ）。鍵ファイル C:\ProgramData\ssh\administrators_authorized_keys は88 bytesで本日00:52:54作成、内容は末尾が hatch の公開鍵1行＋空行のみ。OpenSSH.Server~~~~0.0.1.0 はState=Stagedで、DISM/CBSログにより本日00:45:58開始のDismAddCapabilityが00:52:31に0x800f081f（CBS_E_SOURCE_MISSING）で失敗し、元のAbsentからStagedだけ残ったと確認（OpenSSH.ClientはInstalledで既存のまま）。撤去実行（2026-12-19 01:14:59-01:15:15 JST、管理者昇格）：鍵ファイルから hatch 行を除去・空になったためファイル削除（C:\ProgramData\ssh ディレクトリは2024-04-01作成の既存のため空のまま保持）、FW規則は存在しないため操作不要、sshdサービスは存在しないため停止・起動種別変更不要、StagedのOpenSSH.Server~~~~0.0.1.0をRemove-WindowsCapability -Onlineで撤去（Online=True, RestartNeeded=False, 変更後State=NotPresent）。status.md更新ルール（REQ-20261215-002：開始・節目・完了で上書き）は継続し、むぎはWindows版Museアプリ経由でstatus.mdを直接読む。保存先：D:\AI_workspace\HANDOFF.md、D:\AI_workspace\status.md。
- 根拠: 作業前確認ログ D:\AI_workspace\_scratch\ssh_audit_admin.txt（2026-12-19 01:01:05-01:01:23 JST）および D:\AI_workspace\_scratch\ssh_capability_check.txt（01:01:43-01:01:50 JST、State=Staged・servicing package作成時刻2026-12-19 00:51:56-00:51:59・CBS/DISMログ確認）、撤去実行ログ D:\AI_workspace\_scratch\ssh_cleanup_admin.txt（01:14:59-01:15:15 JST）。撤去後の独立再確認（01:16:00 JST）：C:\ProgramData\ssh\administrators_authorized_keys=False、C:\ProgramData\ssh 空、sshdサービスNOT FOUND、sshd.exe=False、FW規則OpenSSH-Tailscale=NOT FOUND、TCP/22待受なし、sshdプロセスなし。OpenSSH.Server=NotPresent、OpenSSH.Client=Installed。
- 未確認: なし
- 次の行動: なし
### 2026-12-15 19:33 Antigravity（聖徳太子・各スタッフ）：朝ルーチン・Archicadマテリアル修正・Slack確認・公式LINE むぎヒアリングBot構築・支部会館AIイベント準備
- 状態: 完了
- 作業: ①朝ルーチン実行・`D:\AI_workspace_muse.git` から `1948307`（`MUGI_REQUESTS.md` `REQ-20261208-002〜004` 完了）を取込み、`morning-secretary-organizer/SKILL.md` へむぎ連携チェックを組込。②Archicad `[3D図面・作業中]_代官山寿司_本体２.pln` の厨房機器・家具 GDLマテリアル29件（`17件+12件`）を修正。③Slack 12/15定例MTG確認＆`dec_073`・`dec_074` 登録。④`harness-installer` で `projects/02_自社事業・マーケ/公式LINE_むぎヒアリングBot/` 構築、`PROJECT_INDEX.md` 登録、`gas/Code.gs` 作成（`SYNTAX_OK`）、公式LINE（`ちとせメタバースデザイン` `@355ubbju` / ID `2013194647`）Messaging API有効化・GAS Webhook URL登録・Webhookオン設定、`dec_075` 登録。⑤Discord「東本 隼之（ファルコン）, たろう」グループDM確認、`dec_076`〜`dec_079` 登録、`支部会館/イベント企画_建築士会AI仕事効率化/` へ `想定質問集_建築士先生_生の会話テスト.md`（25問）・`Instagram宣伝文_20270114イベント.md`・`Instagram告知画像_20270114イベント_案1.jpg` 保存、同 `現在地.md` / `ログ.md` 更新。
- 根拠: `handoff-maintenance.mjs check`、Tapir API 実行結果、`slack_recent_4days.txt`、Node.js `SYNTAX_OK bytes=20740`、LINE OA 管理画面スクリーンショット、`read_file` 目視確認。
- 未確認: ①PC版 `LINE.exe` 未起動のため業務LINE未読、Pixel Watch 2（`invalid_grant`）。②Archicad `調理台・引戸付BH-094N` 2件（`ACAPI_Element_Change failed`）および Tapir非対応の Slab/Wall 上書き。③公式LINE むぎBotのスマホ実機送受信テスト。④1/14支部イベント開始時刻（`19:00` vs `19:30`）・参加費・申込URL。
- 次の行動: ①`omimi` 提案資料修正（`dec_073`・12/16午前締切）＆ `AA企画` 回答（`dec_074`・12/16 12:00期限）。②スマホLINEから公式LINE実機テスト（`dec_075`）。③東本さん・たろうさんグループDM連絡（`dec_076`）。④必要に応じ `D:\AI_workspace_muse.git` へ `HANDOFF.md` 等をpush。
### 2026-12-10 10:58 聖徳太子（Antigravity）：朝ルーチン・LINE回答案・00_INBOX整理・冨浪様文案確定・Canva P3承認・文字化け修正
- 状態: 完了
- 作業: ①朝ルーチン（morning-secretary-organizer）: オフィス稼働確認・スキル同期（62件）・残タスク確認・統合ブリーフィング出力、指定5件（dec_061〜065）をダッシュボード/Google Tasksへ登録。②タスク2 LINE設計グループ返信: グリスト流量比較の回答案（下書き）作成・阿部さん承認（送信は阿部さん）。寿司屋GF3-N13F 13.5L/min ＞ 梶川GS3-15H 11.6L/min、梶川の算定値（人数基準3.6L/min以上）を満たすことを確認。恵比寿のGT情報は未確認（黒坂さんへ情報提供依頼を文面に含む）。保存: _scratch/line_reply_draft_20261210.md、記録: カジカワ/ログ.md。③タスク3 00_INBOX整理: 代官山寿司PDF群10件＋1フォルダを受領資料/図面へ整理（命名規則適用）、重複2件はSHA-256一致確認のうえ _archive/inbox_20261210/ へ退避。omimi既存図→omimi/図面/、関大前WHPJ EV平面図→関大前WHPJ/図面/、キャラクター→お勉強サポーター/、TASK_QUEUE・タービン建屋→archicad-ai-automation/完成品/平面詳細図スキル設計/。厨房標準セットPLN→archicad-ai-automation/完成品/、susi→_archive退避。記録: 代官山寿司/ログ.md。④タスク4 冨浪様LINE文案: §3-2最新版（2026-12-09）を阿部さん確認のうえ確定（送信は阿部さん）。記録: メタバース_オルソ村保守/ログ.md。⑤タスク5 Canva P3吹き出し: プレビューを阿部さん承認（commitはCanva MCP環境で実施・本セッション保留）。記録: 空き家パンフ/ログ.md。⑥文字化け修正: status.json dec_049の置換文字を→に推定復元、代官山寿司JSON 2件（リスト_出路編集_latest.json / discrepancy_raw_results.json）のグリストラップ/カバーリング/コンベクションを修正（ローカルDのみ・Google Drive未変更）。Slackログ（UTF-16）をUTF-8変換して読取。
- 根拠: 各案件ログ.md、_scratch/line_reply_draft_20261210.md、_scratch/organize_inbox_20261210.py 実行結果（MOVED 15件・DUP-ARCHIVED 2件）、handoff-maintenance check（終了コード2・64KB超）、Googleカレンダー/Tasks/Gmail（直近2日）・Slack 12/8MTG・体調同期（12/9 睡眠6h43m・RHR80）
- 未確認: LINE送信2件（設計グループ・冨浪様）＝阿部さん、Canva P3 commit＝Canva MCP環境、恵比寿のGT情報（黒坂さん回答待ち）、24h_inventory_latest.json が2026-09-17で未更新（夜間棚卸し更新停止の疑い）、倉敷市の天気・気圧（Web検索ツールなし）
- 次の行動: ①LINE送信2件（阿部さん）②Canva P3 commit（Canva MCP環境）③THE HOUSE提案書（dec_061・3日程度）④HANDOFF 64KB整理（月別履歴化）⑤恵比寿GT情報の黒坂さん回答待ち
### 2026-12-08 10:42 Antigravity：パンフイラスト配置・むぎGitHub初回push・omimi 2F/3Fレイアウト追加
- 状態: 完了
- 作業: パンフレット（`DAHdB2iz8u4`）へ人物6点＋アイテム10点の背景透過PNG（計16点）を作成・うち10点をP1/P2/P4/P5/P6/P7へ配置保存。共有用 `D:\AI_workspace_muse.git` を `https://github.com/chitosemd-cpu/Antigravity-and-muse`（`master`）へ初回 `push` 完了。`株式会社omimi_本体.pln` に `2FL`/`3FL` ビューと `A-02 2階平面図`・`A-03 3階平面図` レイアウトを作成し、`WORK_LOG.md` へ全作業を記録。
- 根拠: Canva `commit` 応答（`2475252527279498425`）、`git ls-remote origin`（`Antigravity-and-muse`）、Tapir `CreateLayout`/`CreateDrawings` 応答。
- 未確認: `株式会社omimi_本体.pln` の `Ctrl+S` 保存、omimi 外壁オフセット（`+260〜265mm` 差）の調整要否、むぎ側の `Antigravity-and-muse` 読取確認。
- 次の行動: 新チャットにて ①むぎからの `Antigravity-and-muse` 読取確認・`MUGI_REQUESTS.md` テスト、②omimi の `Ctrl+S` 保存・外壁調整・4階層寸法仕上げ、③パンフ残6点イラスト確認を進める。
### 2026-12-08 00:30 Antigravity：むぎ共有テスト環境構築 ＆ omimi自動寸法・既存図照合
- 状態: 完了
- 作業: むぎ共有テスト用に `share-list.txt` / `make_allowlist_gitignore.py` / `scan_sensitive.py` を配置し、別 `GIT_DIR`（`D:\AI_workspace_muse.git`）へ対象9ファイルをローカル `commit`（既存 `.git` / `.gitignore` は未変更）。`AGENTS.md` 第10-1節に `MUGI_REQUESTS.md` 確認ルールを追記。さらに `株式会社omimi_本体.pln`（1FL〜3FL）へ `CreateAssociativeDimensions` で計12本の関連付け寸法をテスト配置し、既存展開図PDF（1F〜3F）と照合して `omimi/ログ.md`・`現在地.md` に記録。
- 根拠: `git --git-dir="D:\AI_workspace_muse.git" ls-files`（9件）、`GetDimensionData` 実測値、および `平面図1F〜3F【展開用】清澄白河.pdf`。
- 未確認: 共有先 GitHub プライベートリポジトリ URL（`user.name=yukiko-archi` は確認済、PC上に既存リモート/SSH鍵/`gh` CLI なし）。Archicad 上での寸法目視確認と `Ctrl+S` 保存。
- 次の行動: ユーザー確認後に GitHub プライベートリポジトリ URL へ `push` 実施、および omimi 外壁オフセット（`+260〜265mm` 差）の調整要否判断。
### 2026-12-04 02:07 Google Drive全面書込禁止・命名ルール一本化・代官山寿司図面整理＆一日の締め
- 状態：完了
- 作業：お店の工務店のGoogle Drive運用を「全面書き込み禁止・読み取り専用」へ改定し、旧共有Drive URL削除・旧同期スクリプト3本アーカイブ、`AGENTS.md` と関連4スキル（`komuten-file-organizer` / `komuten-project-starter` / `komuten-message-checker` / `komuten-risk-auditor`）を更新。`komuten-project-starter` に案件専用共有Drive URL記録（閲覧専用）・必須4点セット（`内装仕上表` / `厨房機器一覧` / `その他一覧表` / `建具表`）未作成リマインド・`.pln`推測入力禁止・一気通貫パイプライン案内を組み込み。作成図面命名ルールを `[作成図面]_プロジェクトナンバー_日付_阿部作成` へ統一し、`komuten-file-organizer` の重複を `AGENTS.md` 参照へ一本化。`00_INBOX\平面図.pdf`（12/4 01:24版・12頁）をD正本 `代官山寿司\図面\[作成図面]_p2600023_20261204_阿部作成.pdf` へ整理し、テンプレート注意事項メモ配置タスク（`dec_049`）を登録。
- 根拠：D正本 `AGENTS.md`, `PROJECT_INDEX.md`, 各更新済み `SKILL.md` / `kickoff_project.py`（`py_compile`・`--dry-run` 合格）, `sync_skills.py`（全59件同期）, `代官山寿司\図面\[作成図面]_p2600023_20261204_阿部作成.pdf`, `manage_decisions.py`（`dec_049`）。
- 未確認：代官山寿司のサイン仕様（`dec_047`）・消防感知器（`dec_048`）・GT接続（黒坂さん・設備屋）は返答待ち。12/3夜版通し図面のP1/P11/P12構成整理・都市ガス概要追記・P8/P9誤字修正は次版で対応予定。
- 次の行動：返答受領後に代官山寿司図面へ反映。テスト生成DXF（`D:\AI_workspace\_scratch\test_SSCS-02MD_1to1.dxf` 等）のArchicad取り込み確認と、テンプレート横への手書き注意事項メモ配置（`dec_049`）を進める。
### 2026-12-03 23:58 代官山寿司：夜版図面(全12頁・A-03)整理＆Google Drive同期・待ちタスク記録完了
- 状態：完了
- 作業：22:52版通し図面（全12頁）と23:05書き出しA-03給排水詳細図をD正本へ移動し、公式共有Google Drive（`作成図_p2600023_寿司屋\`）へ同期（旧版3点は `過去バージョン\` へ退避、SHA-256一致確認済）。またサイン仕様・消防感知器の待ち状態を `manage_decisions.py`（`dec_047`, `dec_048`）および `代官山寿司_現在地.md` へ記録完了。
- 根拠：D正本 `代官山寿司\図面\[作成図面]_20261203_2252_代官山寿司_全12頁.pdf`（SHA-256: AC87FC49...）および `[作成図面]_20261203_2305_代官山寿司_A-03_給排水設備図詳細.pdf`（SHA-256: EC3AA7A5...）とGoogle Drive共有先の一致検証結果。
- 未確認：サイン仕様（A-10）および消防感知器（A-02/A-04・既存流用可否）、GT接続（黒坂さん・設備屋）の返答待ち。
- 次の行動：返答受領後に図面反映し、22:52版通し図面のP1/P11/P12構成整理・都市ガス概要追記・P8/P9誤字修正を実施する。
### 2026-12-03 18:27 代官山寿司：A-04給排水設備図同期＆承認図実寸DXF変換スキル作成
- 状態：完了
- 作業：スプレッドシートより給排水承認図7件を取得し排水仕様を確定、A-04給排水設備図詳細をD正本・公式共有Google Driveへ同期（SHA-256一致確認済）。さらに承認図PDF自動トリミング＆実寸DXF変換スキル `approval-drawing-to-dxf` を作成し、SSCS-02MD（1:10）とBS2-126N（1:15）でDXF生成を検証完了。
- 根拠：代官山寿司/図面/[作成図面]_20261203_代官山寿司_A-04_給排水設備図詳細.pdf（SHA-256: 3BE7E2D9F97682E67A08FAC1F423EB763E821ADB7222C3531FF906A836334F99）、.agents/skills/01_建築・現場受託/approval-drawing-to-dxf/scripts/pdf_to_dxf.py 実行結果。
- 未確認：LINE未読ルーム（行政書士 吉野様×お店の工務店、代官山 寿司屋 等）の詳細は既読回避のため中身未開封。生成DXFのArchicad実機取り込みは未実施。
- 次の行動：黒坂さんからの「GT接続・消防」返答待ち。テスト生成したDXF（`D:\AI_workspace\_scratch\test_SSCS-02MD_1to1.dxf` 等）をArchicadへドラッグ＆ドロップして取り込み確認する。
### 2026-12-03 01:53 Antigravity：TMSポータル＆Unity2022.3.60f1完了・関大前回収・代官山(サイン/GT検討/新スキル)・支部会館(WP公開/パンフ入稿)・大掃除(4.81GB解放)・千春ノート全11枚・オフィス2.0刷新
- 状態: 未完了
- 作業: ①【TMSメタバース】ギガファイル便残り3件＋PDF3点(`11-10 打ち合わせSummary.pdf`含む)全7点回収＆SHA-256検証、検証済`Downloads`6件削除、Unity `2022.3.60f1`(WebGL/日本語)Dドライブ導入確認、`TMS保守ポータル.html`制作(ローカルリンク20件検証済)、将来スキル化方針を`dec_040`登録、②【関大前WHPJ】GIGAPOD星野さん修正最新版(`Gmail (4).zip`等)回収・展開・`現在地.md`更新、検証済`Gmail (2)〜(4).zip`削除、③【代官山寿司】出路さんLINE/赤入れ13件確認＆`サイン.pdf`直接編集(赤文字・FL+1500・EQ→298/246・青割愛・雲3箇所除去)後東京企画へ送付(`dec_039`)、マルゼン`BS2-126N`・ホーコス`GF3-N13F`公式CAD回収＆`A-03`サイズ誤記(`450×300×300`→実寸`540×345×300`)発見、Archicad(`代官山寿司_本体２.pln`)へ検討スラブ2層＆新規レイアウト`GT-01`/`GT-02`配置、12/3検討図3頁PDF結合＆Google Drive同期(SHA-256一致)後黒坂さんへ送付(`dec_044`)、新スキル`approval-drawing-overlay`構築(誤差-0.06mm合格・500mm検算バー付・全58スキル同期)、④【倉敷支部会館】WordPress `post=990`編集(新エリア図・新フォームURL・全体貸切・銀行振込削除＋メール/DM案内)＆本番公開(`dec_009`解消)、パンフ元Excel(`20261203支払方法修正.xlsx`)修正＆プリントパック入稿用表裏2頁PDF仕上げ・入稿完了(`dec_045`登録)、⑤【月一の大掃除】診断＋安全実行で約4.81GB解放(重複スキル一本化・台帳修復・7日超ゴミ/旧テスト削除・`倉敷市_空き家活用の手引きパンフレット`正式昇格／固有差分・写真は保護)、⑥【お勉強サポーター】千春さんノート全11枚解析完了・遥ちゃん誤判定整理・クラウド/D/NAS同期完了、⑦【バーチャルオフィス2.0】納品BOX(`/workspace/`新タブ直開)・Google Tasks2リスト連動・日付表示・2ボタン化・幽霊稼働防止を実装(事前バックアップ`_archive/office_backup_20261203/`保全済)。
- 根拠: `メタバース_オルソ村保守/TMS保守ポータル.html`＆`現在地.md`、`関大前WHPJ/受領資料/20261202_星野さん修正最新版_GIGAPOD/`＆`現在地.md`、`代官山寿司/図面/[作成図面]_20261202_代官山寿司_A-10_新規壁・サイン_出路さん指摘反映.pdf`、`代官山寿司/図面/[検討資料]_20261203_代官山寿司_二槽シンク・グリストラップ検討_承認図一式.pdf`(Drive同期SHA-256一致)、`.agents/skills/01_建築・現場受託/approval-drawing-overlay/SKILL.md`、`支部会館/印刷入稿データ_20261202_プリントパック/倉敷支部会館_利用案内パンフレット_入稿用_表裏2頁_303x216mm.pdf`、`_index/大掃除診断レポート_20261202.md`、`お勉強サポーター/現在地.md`、`.agents/office/office_server.py`・`index.html`。
- 未確認: 倉敷支部会館パンフの永冨さん/渡辺さんOK・入金完了、WordPress(`post=995/997`および`支部会館/現在地.md`・`WordPress_コピペ用完成原稿`の銀行振込記載整理)、代官山寿司(東京企画見積返答・黒坂さん返答・`A-03`表記`540×345×300`修正)、TMSメタバース(`Downloads`の`3D_オリジナルデータ.zip`4.54GB削除可否・郵送USB到着)、大掃除保留分(`日イヅル`/`群馬`/サノヤス`.bak`/`Gmail (1).zip`)、お勉強サポーター(`英語\`教科書スクショ19枚の扱い・実機ブラウザ確認)。
- 次の行動: ①倉敷支部パンフの永冨さん/渡辺さん確認後プリントパック入金・印刷手配、②代官山寿司(東京企画/黒坂さん返答確認後、`A-03` GT寸法修正＆通し図面更新)、③TMSメタバース(郵送USB到着後、半角英数字パス`D:\vket_projects\ortho_village\`等でUnity `2022.3.60f1`確認＆`Downloads`の`3D_オリジナルデータ.zip`削除確認)、④大掃除保留分(`日イヅル`/`群馬`の固有ファイル整理等)の要否確認。
### 2026-12-02 18:28 Antigravity：朝ルーチン・Google再認証復旧・代官山寿司14:00提出検図/Drive同期・空き家パンフ打合せ＆林様原稿回収・支部会館パンフ回収・TMSメタバース引継ぎ整理（デスクトップPC移行引継ぎ）
- 状態: 未完了
- 作業: ①13偉人バーチャルオフィス起動・57スキル同期・Google OAuth再認証(`reauth.mjs`)完了＆Google Tasks双方向同期(`sync_tasks.py`, total_pending:21)、②代官山寿司LINE全11ルーム全文読取・神谷さん指示(施主支給8点点線化＋椅子注記)14:00提出前目視検図・`[作成図面]_20261202_代官山寿司.pdf`正式リネーム＆D正本/Drive同期(SHA-256一致)・ホーコス電話確認(トラップ外しジャバラ直結)記録・カッティングシート姿図出路さん依頼(`dec_032`完了)、③空き家活用パンフ＆相談会チラシ12/2打合せメモ＆赤入れ写真保存・Googleカレンダーへ12/16読み合わせ＆1/20完成登録・林様Gmail2通の添付PDF2点回収＆赤入れ8点解読、④倉敷支部会館パンフ修正版4ファイル(内面5/表紙4)をGmail回収＆目視検図(内面5 OK・表紙4は275.2×190.5mmでA4横未満)、⑤関大前WHPJは星野さん再連絡待ちのため今夜作業一旦ストップ(`dec_037`)、⑥TMS冨浪様LINE確認・ギガファイル便4件(期限12/8〜9・計7.68GB)の受け皿フォルダ作成＆`360オブジェクト.unitypackage`のみ先行保存(残り3件は阿部さんがデスクトップPCで回収方針)・`20261202_TMS冨浪様_保守引継ぎ必要事項リストと返信文案.md`作成完了。
- 根拠: `代官山寿司/図面/[作成図面]_20261202_代官山寿司.pdf`(SHA-256一致)、`代官山寿司_現在地.md`、`00_INBOX/新規開発/倉敷市_空き家活用の手引きパンフレット/20261202_打合せメモ.md`＆`受領資料_20261202_林様チラシ原稿/`、`支部会館/受領資料/20261201_倉敷支部会館利用案内パンフレット_修正版/`、`関大前WHPJ/現在地.md`、`メタバース_オルソ村保守/現在地.md`＆`20261202_TMS冨浪様_保守引継ぎ必要事項リストと返信文案.md`、GoogleカレンダーイベントID `ni77ap49i760albsfdml12guf8` / `uh8fgojgnnkjj6lt01e8001n9c`。
- 未確認: 代官山寿司(Drive旧版退避要否・ワインセラー`PELTIER3`末尾2欠け修正・設備屋とおるさんGT向き回答・出路さん姿図返答)、支部会館パンフ(表紙4のA4横リサイズ＆プリントパック仕様確定)、TMSメタバース(ギガファイル便残り3件約7.68GBのDL・LINE添付PDF2件保存・郵送USB到着連絡・冨浪様LINE送信)。
- 次の行動: デスクトップPCへSSD差し替え後、①TMSメタバース：ギガファイル便残り3件(`NPC.zip` 2.44GB / `AllAvatar1201.unitypackage` 702.5MB / `3D_オリジナルデータ.zip` 4.54GB)を`受領資料/20261202_TMS引継ぎデータ/`へDL＆LINE PDF2件保存＆返信文案確認、②支部会館パンフ：表紙4をA4横＋塗り足し調整→表裏2頁PDF化してプリントパック100部発注、③空き家パンフ＆チラシ：12/16読み合わせに向け林様赤入れ8点＋12/2打合せ条件を反映、④代官山寿司・関大前WHPJの返答待ちフォロー。
### 2026-12-01 01:24 Antigravity：10坪居酒屋パース4案生成・代官山寿司ハイチェア4案＆サイン比較・カジカワ12/1版全5頁（A-05空調換気新設）検図＆印刷
- 状態: 未完了
- 作業: ①10坪・天井高2.4m居酒屋パース4案生成＆プロンプト5種作成（`AI建築パース制作ハーネス/完成品/`保存）、②代官山寿司ハイチェア4案（欠品の郡上除外）を正本スプシ `シート1!A9:H14` へ公式画像`=IMAGE()`・見積額・在庫・納期・URL付き反映＆東京企画サイン回答・赤入れPDF解読＋比較画像2点作成、③カジカワ11/30版検図・オール電化換気計画検証・Archicad実機（`梶川_本体２.pln`）で冷凍ストッカー978修正・P4未展開エラー解消・空調換気レイヤー3本＆`【お店の】標準ペンセット`＆`A-08-換気設備`レイヤーセット整備、④新設`A-05 空調換気設備図`(1:30)含む12/1 00:46版全5頁を再検図しデフォルトプリンタ`PX-M6711FT Series(ネットワーク)`へ印刷送信完了（一時編集した共有Excelは編集前バックアップからSHA-256完全一致で原本復元済）。
- 根拠: `00_INBOX\平面図.pdf`（2026/12/01 00:46版・全5頁）、`愛知県安城市_カジカワ_p2600056/チェック/20261130_1614_図面検図/検図レポート_換気計画メモ.md`、スプレッドシート `1E5t0vjtwsbZBD_SkA240jfmSJ7L7Tlx8524PPN8Qvcs` (`シート1!A9:H14`)、`代官山寿司/完成品/20261130_サイン仕様3案比較イメージ_あ.jpg`、同 `20261130_ABS樹脂内部LEDサイン_横視点断面イメージ_あ.jpg`。
- 未確認: 12/1紙チェック後のカジカワ最終修正・Drive同期・提出、代官山ハイチェアの最終選定・14時入金判断、代官山サイン方針の施主決定。
- 次の行動: 12/1（火）①14:00期限の代官山ハイチェア選定連絡＆サイン方針共有、②カジカワ12/1版全5頁の紙チェック・A-05仕上げ・Drive同期・提出、③14:00〜15:00お店の工務店定例MTG参加。
