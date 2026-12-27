# Kozzy | sibw.dev @m03k0103

公的データやオープンデータを構造化・可視化するシビックテック／データ可視化ツールを個人開発しています。<br />
*Independently building civic-tech and data visualization tools that structure public and open data for intuitive exploration.*

---

## Featured Projects

<table>
  <tr>
    <td width="46%" valign="top">
      <a href="https://giin.sibw.dev/"><img src="./assets/giin.png" alt="Giin — 国会議員 属性データ可視化ダッシュボード" width="100%" /></a>
    </td>
    <td width="54%" valign="top">
      <p><a href="https://giin.sibw.dev/"><strong>Giin</strong></a> — 国会議員 属性データ可視化ダッシュボード</p>
      <p>日本の全国会議員（衆・参）の年齢分布・会派構成・出身地・政治資金収支を動的に集計・横断検索できるダッシュボード。</p>
      <p>
        <a href="https://giin.sibw.dev/">Live Demo</a> &middot;
        <a href="https://github.com/sibw-dev/Giin">GitHub</a>
      </p>
      <p><strong>Data:</strong> 衆議院・参議院公式サイト / 総務省（政治資金収支報告書） / 国立社会保障・人口問題研究所 / Wikipedia・Wikidata</p>
    </td>
  </tr>
  <tr>
    <td width="46%" valign="top">
      <a href="https://pmhub.sibw.dev/"><img src="./assets/pmhub.png" alt="PMHub — 政策会議ウォッチ" width="100%" /></a>
    </td>
    <td width="54%" valign="top">
      <p><a href="https://pmhub.sibw.dev/"><strong>PMHub（政策会議ウォッチ）</strong></a> — 政府審議会・有識者会議ポータル</p>
      <p>全21省庁の有識者会議・審議会の開催状況や配布資料・議題を横断検索し、会議体別・時系列で可視化する情報集約ポータル。</p>
      <p>
        <a href="https://pmhub.sibw.dev/">Live Demo</a> &middot;
        <a href="https://github.com/sibw-dev/PMHub">GitHub</a>
      </p>
      <p><strong>Data:</strong> 日本政府 各省庁公式サイト（全21省庁の審議会・有識者会議 公開資料）</p>
    </td>
  </tr>
  <tr>
    <td width="46%" valign="top">
      <a href="https://blocs.sibw.dev/"><img src="./assets/world-blocs.png" alt="World Blocs — 国際枠組み・条約・同盟の可視化比較プラットフォーム" width="100%" /></a>
    </td>
    <td width="54%" valign="top">
      <p><a href="https://blocs.sibw.dev/"><strong>World Blocs</strong></a> — 国際枠組み・条約・同盟の可視化比較プラットフォーム</p>
      <p>G7・NATO・EU・CPTPP・RCEP・パリ協定などの多国間枠組みを、世界地図・歴史タイムライン・掛け合わせ比較で探索する可視化ツール。</p>
      <p>
        <a href="https://blocs.sibw.dev/">Live Demo</a> &middot;
        <a href="https://github.com/sibw-dev/world-blocs">GitHub</a>
      </p>
      <p><strong>Data:</strong> 各国際機関・条約公式情報 / Natural Earth (TopoJSON) / 世界銀行・IMF・国連・WEF</p>
    </td>
  </tr>
  <tr>
    <td width="46%" valign="top">
      <a href="https://mekuru.sibw.dev/"><img src="./assets/mekuru.png" alt="Mekuru（メクル） — 政治資金フロー可視化" width="100%" /></a>
    </td>
    <td width="54%" valign="top">
      <p><a href="https://mekuru.sibw.dev/"><strong>Mekuru（メクル）</strong></a> — 政治資金フロー可視化</p>
      <p>政治資金収支報告書をもとに、政党・政治団体・法人間の収入・支出フローや寄附者動向をネットワークグラフで可視化する Web アプリケーション。</p>
      <p>
        <a href="https://mekuru.sibw.dev/">Live Demo</a> &middot;
        <a href="https://github.com/sibw-dev/Giin/tree/main/fundmesh">GitHub</a>
      </p>
      <p><strong>Data:</strong> 総務省・都道府県選挙管理委員会公表「政治資金収支報告書」</p>
    </td>
  </tr>
</table>

## Other Projects

- **[PodGraph](https://github.com/m03k0103/PodGraph)** ([Live Demo](https://m03k0103.github.io/PodGraph/)) — ポッドキャスター同士・番組間のレギュラー／ゲスト共演関係をネットワークグラフで可視化する Web アプリケーション（React / TypeScript / Spotify Web API）
- **[SummarizePodcast](https://github.com/m03k0103/SummarizePodcast)** — ポッドキャスト音源の取得から Gemini / Whisper による話者分離文字起こし・日英要約までを一貫処理するローカルツール（Python / Streamlit）

## Tech Stack & Operations

- **Data & Backend**: Python（スクレイピング・PDF/OCR解析・自動クローラー）, SQLite / Cloudflare D1
- **Frontend & Visualization**: TypeScript, React, Vanilla JS, D3.js, Chart.js, Sigma.js
- **Automation & Hosting**: GitHub Actions（定時クロール・OWASP ZAP スキャン・自動デプロイ）, GitHub Pages, Cloudflare Pages / Workers

公的データの収集・構造化からフロントエンド可視化、静的／サーバーレス配信・セキュリティ検査までを低コストで自動運用しています。

## Links

- Portal: [https://sibw.dev/](https://sibw.dev/)
- X (Twitter): [https://x.com/m03k0103](https://x.com/m03k0103)
