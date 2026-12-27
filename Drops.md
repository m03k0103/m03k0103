# m03k0103 (GitHub Profile) — Drops & Roadmap

本ドキュメントは `m03k0103/m03k0103`（GitHub プロフィールリポジトリ）における改善構想・コンプライアンス監査指摘・実施履歴を一元管理するドキュメントです。

> [!NOTE]
> 2026-12-19 実施のコンプライアンスおよび OSS ライセンス監査（対象: `main` / `c7fac6a`）では、**修正コードの自動適用は行わず、検出された課題と一次情報確認項目を本ファイルに記録**しています。

---

## 1. 今後の改善・開発構想（Tracks ロードマップ）

| Track ID | 構想テーマ | 主な対象・内容 | 到達目標・期待価値 | ステータス |
|:---:|:---|:---|:---|:---:|
| **Track [Compliance-Audit]** | **コンプライアンス・OSSライセンス監査指摘対応** | **2026-12-19 監査で検出された 5 課題（高:1 / 中:2 / 低:2）の是正および一次情報確認 9 項目の精査**<br>- `LICENSE` 設置、`README.md` ライセンス表記整備<br>- 外部データ・画像再配布時のクレジット／利用規約確認と整備<br>- `.gitignore` 設置、スクリーンショット最新化運用ルール策定 | ライセンス・権利関係・情報管理方針の明確化と再配布コンプライアンスの担保 | **未着手（監査記録完了）** |

---

## 2. 各Trackの詳細

### 【Track: Compliance-Audit】コンプライアンス・OSSライセンス監査指摘対応

**監査実施日**: 2026-12-19  
**監査対象**: `m03k0103/m03k0103`（公開リポジトリ、`main` @ `c7fac6a`、構成ファイル: `README.md`, `assets/giin.png`, `assets/pmhub.png`, `assets/world-blocs.png` の計 4 ファイル）

| CR ID | 重大度 | 観点カテゴリ | 対象ファイル・要素 | 根拠（確認した事実） | 具体的な是正アクション | 状態 |
|:---:|:---:|:---|:---|:---|:---|:---:|
| **CR-CA-01** | **高** | 5. リポジトリ自身のライセンスとドキュメント | リポジトリルート（`LICENSE` 未設置） | GitHub API にて `license: null`、ファイルツリー確認にてルートに `LICENSE` ファイルが存在しない。著作権表示（年・権利者名）および利用許諾条件が未定義（原則 All Rights Reserved 扱い）。 | リポジトリの利用方針（例: MIT / CC BY 4.0 / 明示的な All Rights Reserved）を決定し、著作権年・権利者名（例: `Copyright (c) 2026 Kozzy (m03k0103)`）を含む `LICENSE` ファイルをルートディレクトリに配置する。 | 未着手 |
| **CR-CA-02** | **中** | 5. リポジトリ自身のライセンスとドキュメント | `README.md` | `README.md`（全 76 行）内に本リポジトリのライセンス表記および著作権表示が存在しない。 | `LICENSE` ファイル設置後、`README.md` 末尾等に控えめなライセンス・著作権表記を追加し、`LICENSE` ファイルの内容と一致させる。 | 未着手 |
| **CR-CA-03** | **中** | 2. 外部データ・API・アセットの権利と利用規約 | `assets/giin.png`<br>`assets/pmhub.png`<br>`assets/world-blocs.png`<br>`README.md`（L22, L36, L50） | `README.md` に外部データ名（衆議院・参議院公式、総務省、国立社会保障・人口問題研究所、Wikipedia・Wikidata、各省庁公式、Natural Earth、世界銀行・IMF・国連・WEF）の記載はあるが、各データソースの具体的なライセンス種別・出典 URL・二次利用条件が本リポジトリ内に明示されていない。また、スクリーンショット 3 枚が本リポジトリから直接再配布されており、`assets/giin.png` には国立社会保障・人口問題研究所の統計値および「Wikipedia / Wikidata 補完」注記付き集計値、`assets/world-blocs.png` には Natural Earth 由来地図とマルタ国旗アイコン、`assets/pmhub.png` には各省庁会議情報・UIフォント/アイコンが描画されている。 | 画像内に描画された外部データ（特に Wikipedia の CC BY-SA 4.0、公的機関の PDL 1.0 / 独自利用規約、国旗アイコン・地図・フォント）の一次利用規約を確認し、再配布時に帰属表記が必要な項目について `ATTRIBUTIONS.md` / `NOTICE`（または `README.md` 注記）へ出典 URL・ライセンス表記を整備する。 | 未着手 |
| **CR-CA-04** | **低** | 3. 機密情報・認証情報の混入 | リポジトリルート（`.gitignore` 未設置） | 現時点で機密情報・認証情報の混入は確認されなかったが、ルートディレクトリに `.gitignore` が存在しない。 | 今後の一時ファイル・認証情報の誤コミット防止のため、`.env`, `.env.*`, `.DS_Store`, `Thumbs.db`, ローカル DB / キャッシュ・一時スクリプト等を除外する `.gitignore` を設置する。 | 未着手 |
| **CR-CA-05** | **低** | 2. 外部データ・API・アセットの権利と利用規約 | `assets/giin.png`<br>`assets/pmhub.png`<br>`assets/world-blocs.png` | 3 枚のスクリーンショットは 2026-12-05〜12-06 の旧 GitHub Pages 公開時に撮影された静的 PNG（`giin.png` は年齢基準日 2026年12月6日時点、`pmhub.png` は最終更新 2026/12/05 22:48）であり、リンク先 `*.sibw.dev` 側でクレジット表記・免責表示・UI を更新しても本リポジトリの画像には自動追従しない。 | リンク先サイト側で出典・免責表記を更新した際や大規模 UI 変更時に、本番 `*.sibw.dev` からスクリーンショットを再撮影する運用ルールを定める。 | 未着手 |

#### 一次情報の確認が必要な項目（本リポジトリ内だけでは確定不可）

1. **衆議院公式サイト・参議院公式サイト**（`README.md` L22, `assets/giin.png`）の利用規約・再配布条件
2. **総務省「政治資金収支報告書」**（`README.md` L22）の公共データ利用規約（PDL 1.0）準拠要件・加工表示要否
3. **国立社会保障・人口問題研究所「人口統計資料集(2024)」**（`README.md` L22, `assets/giin.png`）の転載・出典記載条件
4. **Wikipedia / Wikidata**（`README.md` L22, `assets/giin.png`）のライセンス（CC BY-SA 4.0 / CC0 1.0）および集計値・スクリーンショット再配布時の適用条件
5. **日本政府 各省庁公式サイト・全 21 省庁**（`README.md` L36, `assets/pmhub.png` 内の原子力規制委員会・厚生労働省等）の個別利用規約・クロール／再配布条件
6. **Natural Earth (TopoJSON)**（`README.md` L50, `assets/world-blocs.png`）のライセンスおよび利用元 TopoJSON パッケージのライセンス
7. **各国際機関・条約公式情報、世界銀行 / IMF / 国連 / WEF**（`README.md` L50, `assets/world-blocs.png`）の各データライセンス・商用利用可否・帰属表記義務
8. **`assets/*.png` 内に描画されている Web フォント・UI アイコン・国旗アイコン**（`assets/world-blocs.png` のマルタ国旗アイコン等）の原著作権・ライセンス
9. **`README.md`（L61-68）から参照している外部プロダクト・API・OSS・公開サイト群**（`Giin`, `sibw-dev/PMHub`, `sibw-dev/world-blocs`, `FundMesh`, `PodGraph`, `SummarizePodcast`, Spotify Web API, Gemini API, Whisper, React / D3.js / Chart.js / Sigma.js / SQLite / OWASP ZAP、`sibw.dev` 配下および `m03k0103.github.io/PodGraph/` のアクセス解析・Cookie・プライバシーポリシー）— 本リポジトリにはソースコード・ロックファイルが含まれないため、各リポジトリ・公開サイト側での一次確認が必要

---

## 3. 実装済 Drop一覧

| Drop | 完了日 (UTC) | 概要 | 参照コミット / PR |
|:---:|:---:|:---|:---|
| **Drop 1** | 2026-12-06 | GitHub プロフィール向け `README.md` 作成およびスクリーンショット 3 枚（`giin.png`, `pmhub.png`, `world-blocs.png`）追加 | PR #1 / `ee7c40a` |
| **Drop 2** | 2026-12-06 | `Other Projects` セクションを追加し、`PodGraph`（ライブデモ URL 含む）・`SummarizePodcast` を追記 | PR #2 / `36cf5e9` |
| **Drop 3** | 2026-12-10 | `README.md` 見出しを `# Kozzy \| sibw.dev @m03k0103` へ改訂 | `84d04c6` |
| **Drop 4** | 2026-12-13 | ライブデモ URL を `sibw.dev` ドメインへ更新、`PMHub`/`world-blocs` のリポジトリ URL を `sibw-dev` へ更新、ポータルリンク `https://sibw.dev/` 追加 | PR #3 / `c7fac6a` |
| **Drop 5** | 2026-12-19 | コンプライアンスおよび OSS ライセンス監査を実施し、検出課題 5 件（高:1 / 中:2 / 低:2）と一次情報確認 9 項目を `Drops.md` に記録 | 本 PR |

---

## 4. アーカイブ：実装済み一覧（詳細）

### Drop 1〜4（プロフィール README 整備・ドメイン移行）
- 過度の装飾・アニメーション GIF・バッジ群を避けたシンプルなポートフォリオ構成として `README.md` と `assets/*.png`（各 `1280×800`）を整備。
- `PodGraph` / `SummarizePodcast` の追記後、`Giin` / `PMHub` / `World Blocs` / `FundMesh` のライブデモ URL を `sibw.dev` サブドメインへ移行し、移行済みリポジトリ（`sibw-dev/PMHub`, `sibw-dev/world-blocs`）の正規 URL とポータル `https://sibw.dev/` を反映。

### Drop 5（2026-12-19 コンプライアンス・OSS ライセンス監査）
- **監査対象範囲**: `m03k0103/m03k0103`（`origin/main` @ `c7fac6a`）全 4 ファイルおよび全 8 コミット履歴（`b1b7c9f`..`c7fac6a`）。
- **観点別確認結果**:
  - **観点 1（依存関係ライセンス）**: `package.json`, `package-lock.json`, `pyproject.toml`, `requirements.txt`, ソースコード・ビルド成果物は本リポジトリに存在せず、直接／間接依存ライブラリは 0 件。
  - **観点 2（外部データ・アセット権利）**: `CR-CA-03`（中）、`CR-CA-05`（低）を検出し、一次確認が必要な 9 項目を整理。
  - **観点 3（機密情報・認証情報）**: 全 8 コミット・ファイル内容に API キー・トークン・パスワード・秘密鍵・`.env` の混入なし。予防策として `.gitignore` 未設置を `CR-CA-04`（低）として記録。
  - **観点 4（個人情報・プライバシー）**: 意図的な公開プロフィールハンドル（`Kozzy | sibw.dev @m03k0103`）以外の氏名・住所・実メールアドレス・IP アドレス・ログ・解析ツール/Cookie コードは存在せず。Git コミットのメールアドレスはすべて GitHub noreply（`112066369+m03k0103@users.noreply.github.com` / `noreply@github.com`）。PNG 3 枚も `IHDR` / `IDAT` / `IEND` チャンクのみで `EXIF`/`tEXt`/`iTXt`/`zTXt` メタデータなし。
  - **観点 5（リポジトリ自身のライセンス）**: `LICENSE` ファイル未設置を `CR-CA-01`（高）、`README.md` ライセンス表記未記載を `CR-CA-02`（中）として記録。
