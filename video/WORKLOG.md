# 作業記録（WORKLOG）

荒木 TECH note 記事紹介動画の制作記録。プロジェクト置き場: `~/workspace/grok-build-video/`

## 対象（2026-12-09 制作）

- 記事: 「Cursorが『Grok Build』に改名された。何が変わり、何を確認すべきか」
  - https://arakithechnote.com/blog/cursor-grok-build/
- 形式: 縦型 9:16（1080×1920）/ 30fps / 49.0秒（1470フレーム）
- 素材: ロゴ `logo_transparent.png`（1808×560 透過PNG）、BGM `bgm-deephouse-pads-108`（107.8秒 MP3）
- 固定仕様: アウトロは 1秒 dip to black → ロゴが2秒でスライドアップ → 3秒保持。BGM は2秒フェードイン/1秒フェードアウト。最後のナレーションは「続きはブログ荒木テックノートをご覧ください」で固定

## V1 制作（2026-12-09 17:49–18:26）

1. **構成は Antigravity（Gemini 4 Hydrogen (High)）** に作らせた
   - ブリーフ: `BRIEF.md` → 成果物: `PLAN.md`（49.0秒、7シーン、ナレーション257文字）
   - agy の所要時間は約103秒
2. **制作決定（みつさん確定）**: 効果音なし、ナレーションは TTS で作成
3. **TTS**: spoken-audio の TTS でシーン別に生成（`public/narration/scene1.mp3`〜`scene7.mp3`）
   - 英単語は読みを調整（例: カーソル、ティーユーアイ、エージェンツウィンドウ）。画面表記は原表記のまま
   - Scene4 だけ尺が 0.16 秒はみ出したため ffmpeg `atempo=1.04` で調整（6.16秒→5.93秒）
4. **実装の試行錯誤**: FCC（fcc-claude / Nemotron）に実装を任せたが、25分＋15分の2回ともタイムアウトで成果物なし
   - 教訓: FCC は短い単発タスク向き。複数シーンの実装は任せない
5. **直接実装** で完成: `src/GrokBuildVideo.tsx`（プロジェクトは `~/workspace/remotion-test`）
   - ローカル描画: `out/grok-build.mp4`（1080×1920・49.0秒・4,536,052バイト）。静止画と音声を確認済み

## GitHub Actions レンダリングの試行（2026-12-09 18:48–19:27）

- みつさんの発案「構成は Antigravity、レンダリングは GitHub Actions」を検証
- 新規公開リポジトリ **bazock000/remotion-gha-render**（https://github.com/bazock000/remotion-gha-render）
  - `render.yml`: workflow_dispatch、composition 入力、日本語フォント対策に fonts-noto-cjk を導入、成果物は artifact `rendered-video`
- run #1（GrokBuildVideo）: **成功**。全体1分43秒、Render ステップ1分4秒。成果物 3.72MB
  - ダウンロードした mp4 はローカル描画とバイト数まで完全一致（4,536,052バイト）→ 描画の再現性を確認
- ローカル（約2分）より速く、以後はこの分担を標準にする

## V2 リメイク（2026-12-09 20:22–20:45）

- みつさんの指摘: 「内容はまとまっているしアウトロも指示通りだが、シーン切り替えが多く、文字情報が多すぎて伝わりきらない。少ない文字数・大きい表示で伝える映像表現に」
- ブリーフ `BRIEF2.md` を書き、Antigravity に PLAN とコードを一括で作らせた（約3分）
  - 成果物: `PLAN2.md`、`src/GrokBuildV2.tsx`（コミット 231a6c6）
  - 変更点は映像表現のみ。内容・ナレーション・BGM・アウトロは V1 のまま
  - デザイン: 画面文字はキーワードだけ（見出し80〜108px、最小36px）、深いネイビー＋グリッドの共通空間、ライン/図解の描画アニメーション、チャプターごとのズーム/パン、まとめは結論を画面いっぱいに大きく
- Actions run #2: 成功（全体2分8秒）。成果物 `gha-v2/GrokBuildV2.mp4`（12,023,620バイト）。フック/まとめ/アウトロの静止画を確認
- みつさんの評価: 「すごく良くなった」。最後の修正指示は1点のみ
  - **画面上部のタイムバー（プログレスライン）を消す** → `GrokBuildV2.tsx` の PersistentBackdrop から該当ブロックを削除（コミット 9b6f439）
- Actions run #3: 成功（全体1分48秒）
- **完成版**: `~/workspace/grok-build-video/final/GrokBuildV2.mp4`（1080×1920・49.003秒・12,083,120バイト）
  - バーが消えたことを、みつさんのスクリーンショットと同じ場面の静止画で確認済み

## 公開について

- 公開手順と記録は `~/workspace/video-publishing/docs/`（PUBLISHING_WORKFLOW.md / PUBLISHING_WORKLOG.md）
- 順番は YouTube Shorts → TikTok → Instagram Reels → X。1媒体ずつ、初回は投稿文の承認を得てから
- **2026-12-09 20:45 時点: 動画は完成。公開はみつさんの指示待ち**（勝手に進めない）

## ファイル一覧

| ファイル | 内容 |
|---|---|
| `BRIEF.md` / `PLAN.md` | V1 のブリーフと Gemini の構成案 |
| `BRIEF2.md` / `PLAN2.md` | V2 のブリーフと構成案（次回のブリーフの雛形は BRIEF2 がよい） |
| `docs/WORKLOG.md` | 本ファイル |
| `docs/AGY_PROCEDURE.md` | Antigravity への作業手順書（次回用） |
| `final/GrokBuildV2.mp4` | 完成版 |
| `gha/GrokBuildVideo.mp4` | V1 の Actions 描画版 |
| `gha-v2/GrokBuildV2.mp4` | V2 初版（タイムバーあり） |

## Google他社AI Workspace接続制限 縦型動画（2026-12-18制作・完成承認）

- 対象記事: 「Googleが他社AIのWorkspace接続を制限へ。2027年から何が変わるのか」（未公開）
- 形式: 縦型 1080×1920 / 30fps / 全6シーン（本編5＋アウトロ）/ 総尺80.533秒。段階確認制（サムネ→全体構成→残りのシーン）
- 段階1サムネ: 上半分「Googleが／他社AIの接続を／制限へ」（「制限へ」はアンバーで少し大きく強調）、下半分は公式窓口ゲートに集約される光のラインとAIロボット、脇道は遮断。agy実装、2026-12-18 15:34にみつさん承認。Scene 1は以降変更禁止
- 段階2全体構成: クラウドブラウザでChatGPTに構成案を作成させ、銀次が記事の事実と照合（日付・公式MCP/gwscli・承認ルール一致。Scene 1の動き演出は削除、アウトロは固定ロゴ仕様に修正）。Notionに出力し、みつさん編集版（Scene 1「2027年2月から」、Scene 2「公式CLI」）を正本とした
- 段階3残りのシーン: agy実装（Remotion Best PracticesとDESIGN_RULES.mdを読ませた。週間枠87%→68%、リセット2026-12-23 17:50 JST）。ナレーションは男性Helio固定（--voice avocado_v2:MAI_03 --language ja、全シーン生成結果voice確認済み）。実測が目安55秒を超えたため速度で詰めず総尺80.533秒に延長。BGMフェード・ダッキング、アウトロ固定6秒、上部タイムバーなし、frame=0は承認済みサムネと一致、still目視確認済み
- 完成承認: 2026-12-18 16:00、みつさんが完成承認。完成版 `~/workspace/grok-build-video/google-workspace-ai-access-vertical/final/GoogleWorkspaceAiAccessVertical.mp4`（12,047,279バイト）。個別記録は同フォルダのWORKLOG.md
- 記事は未公開。SNS投稿は記事公開後、みつさんの文選択・投稿指示待ち

## PC価格ウォッチ 縦型動画（2026-12-20制作・完成承認）

- 対象記事: 「メモリもSSDも高い今、PCは買い時か待ち時か？2026年12月の価格動向」（公開は2026-12-21朝予定）
- 形式: 縦型 1080×1920 / 30fps / 全6シーン（本編5＋アウトロ）/ 総尺79.637秒。段階確認制（サムネ→全体構成→残りのシーン）
- 段階1サムネ: 上半分「メモリもSSDも／高い今／PCは買い時か？」（「買い時か？」はアンバーで少し大きく強調）、下半分はメモリとSSD（上昇矢印＋価格タグ）とノートPC。agy実装、2026-12-20 18:13にみつさん承認。Scene 1は以降変更禁止
- 段階2全体構成: クラウドブラウザでChatGPTに構成案を作成させ、銀次が記事の事実と照合（数字・原因・見通し・BTO比較一致。Scene 1の動き演出は削除、アウトロは固定ロゴ仕様に修正）。Notionに出力し、みつさん編集版V2＋Scene 5追加指示（個人ブログでは購入タイミングによってはパーツごとに買って組み立てるよりBTOで買った方が安くなる場合がある旨）を正本とした
- 段階3残りのシーン: agy実装（Remotion Best PracticesとDESIGN_RULES.mdを読ませた。週間枠58%→40%、リセット2026-12-23 17:50 JST）。ナレーションは男性Helio固定（--voice avocado_v2:MAI_03 --language ja、全シーン生成結果voice確認済み）。実測が目安48秒を超えたため速度で詰めず総尺79.637秒に延長。BGMフェード・ダッキング、アウトロ固定6秒、上部タイムバーなし、frame=0は承認済みサムネと一致、still目視確認済み
- 完成承認: 2026-12-20 18:42、みつさんが完成承認。完成版 `~/workspace/grok-build-video/pc-price-watch-vertical/final/PcPriceWatchVertical.mp4`（15,066,810バイト）。個別記録は同フォルダのWORKLOG.md
- 記事公開は2026-12-21朝予定。SNS投稿は記事公開後、みつさんの文選択・投稿指示待ち
