---
layout: ../../../layouts/DigestLayout.astro
title: 2026年まとめ
---
2026年（2026/1/1～2026/12/31）に[リスキリング（プログラミング）](https://tatsukiyoshi.github.io/)として取り組んだことを、各期のダイジェストからまとめました。

# 1年を振り返って

- 年の前半は、AIエージェントを使った開発を学ぶ期間でした。1月にMCPの開発本と「Claude CodeによるAI駆動開発入門」に取り組み、2月から営業日報システムを題材に実践して、3月に残課題の対応を終えました
- 2月に開発を始めた近況確認アプリは、年末にはv15.0.1になりました。対象はモーニング娘。から、姉妹グループを含む複数の音楽グループに広がりました
- OS・開発ツール・言語の更新を、Windows・macOS・ChromeOS Flex・Ubuntu（WSL2）で1年間続けました

## 主な更新

| 対象 | 年初ごろ | 年末時点 |
|---|---|---|
| macOS | Tahoe 26.3 | Golden Gate 27.3.1 |
| Windows Insider | Build 26300.7760 | Build 29728.1002 |
| Visual Studio Code | 1.109.2 | 1.151.1 |
| Zed | 0.225.10 | 1.33.0 |
| Xcode | 26.3 | 27.3 |
| Tauri | 2.10.2 | 2.13.1 |

## 新しく導入したもの

- 2月: Vercel CLI
- 3月: Exa-js
- 6月: React Flow、Figma Desktop
- 7月: Blume（設計書サイトの構築）
- 9月: TanStack Query、Panda CSS
- 10月: Delta
- 12月: Prettier

# リスキリング

- **OS**: macOSはTahoeからGolden Gateへメジャーアップグレードし（9月）、Windows 11は26H2、Ubuntu Desktopは26.10になりました。Windows Insiderは9月にビルドの系統が26000番台から29000番台に切り替わりました
- **開発ツール**: Zedは1.0に到達し（5月）、最もよく更新したツールの一つになりました。Claude Code、Codex、Cursor、AntiGravityなどのAI開発ツールも継続して更新しました
- **Web**: GitHub PagesをAstro 7に移行しました（6月）
- **Rust**: TauriアプリをmacOS・iOSなどで動作確認し、年末にはiPhone Duoのシミュレータでも確認しました
- **Kotlin**: Android StudioはPandaからQuail、Rabbit、Stingrayへと進み、Android 17のFoldableエミュレータでも動作を確認しました

# 営業日報システム

- 2月: 開発環境とサーバを構築
- 3月: Neon PostgreSQLへのDB移行、管理者ロールなどの機能追加、テストの拡充、Prisma 7への更新
- 4月: PlaywrightのE2Eテストを整備・安定化
- 10月: 本番DBをAWS Singaporeリージョンへ移行

# 近況確認アプリ

| 時期 | バージョン | 主な内容 |
|---|---|---|
| 3月 | 〜v1.4.0 | 公式SNSの近況収集、ディスコグラフィー、プレイリスト、曲検索・曲対比 |
| 4月 | 〜v3.6.1 | ユニット、ライブ一覧と地図、デスクトップアプリ、Instagram投稿 |
| 5月 | 〜v5.4.3 | セットリスト、TikTok・YouTube Shorts、ラジオ、歴史タイムライン |
| 6月 | 〜v8.5.1 | 「過去のこの日」、活動期間チャート、メンバー関係性マップ |
| 7〜8月 | 〜v9.27.0 | 関係性スコアとレーダーチャート、イベントの手動登録、新着投稿の改善 |
| 9月 | 〜v11.0.1 | 平均年齢の推移、データ取得の刷新、Panda CSSへの完全移行 |
| 10月 | 〜v11.10.0 | ソロ活動、ユニットの拡充、トップページの再構成、比較ビュー |
| 11月 | 〜v13.3.3 | ダーク／ライトモード、姉妹グループへの対応 |
| 12月 | 〜v15.0.1 | SNS収集・ライブ・ラジオの全グループ対応、テレビ番組、新着サマリー |

各期の詳細は、[ダイジェスト一覧](/digest/list)を参照ください
