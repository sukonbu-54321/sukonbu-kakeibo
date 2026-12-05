# 💰 家計簿 & 目標管理 (sukonbu-kakeibo)

日々の収支管理から目標金額の達成進捗、将来の資産運用シミュレーションまでを1つの画面で完結できる、シンプルで使いやすいWeb家計簿アプリです。

> [!TIP]
> **🚀 拡張版「AI Life-OS」のご案内**  
> 本アプリの家計・目標管理や学習管理をさらに発展させ、**ライフログ・習慣・タスク・家計全体をAIと統合管理できる拡張版として「AI Life-OS」** を開発・提供しています。  
> 単体の管理だけでなく、日々の生活全体をAIとともに最適化したい方は、ぜひ上位版のAI Life-OSもあわせてご覧ください！
> - 🌐 **Webアプリ**: https://d1ypxbw5rwfpjl.cloudfront.net/
> - 💻 **GitHubリポジトリ**: https://github.com/sukonbu-54321/AI-Life-os

---

## ✨ 主な機能

- **🎯 目標設定 & 進捗管理**
  - 目標名・目標金額・期間を設定し、現在の残高に対する達成率をプログレスバーでリアルタイムに可視化します。
- **📝 収支入力 & ジャンル管理**
  - 収入・支出の記録、ジャンルの自由な追加・編集・削除に対応。誤って削除した際の取り消し（Undo）機能付き。
- **📈 積立投資シミュレーション**
  - 「積立総額」「目標金額に必要な毎月投資額」「達成までの積立期間」の3モードで、想定年利・リスクを考慮したグラフ付きシミュレーションが可能です。
- **⚖️ 比較・差額シミュレーション**
  - 生活費・副業・ポイ活・投資などのA/Bプランを比較し、長期的な差額を算出します。
- **🧮 履歴付き電卓ツール**
  - 入力中にすぐ使える計算履歴付きの電卓を内蔵しています。
- **☁️ クラウド同期 & オフライン対応**
  - Firebase Authentication と Cloud Firestore により、ユーザーごとのデータを安全にクラウド保存（オフライン永続化対応）。

---

## 🛠️ 使用技術

- **フロントエンド**: HTML5 / CSS3 / Vanilla JavaScript (ES Modules)
- **グラフ描画**: Chart.js
- **バックエンド / インフラ**: Firebase (Authentication, Cloud Firestore, Hosting)

---

## 🚀 セットアップ・起動方法

1. リポジトリをクローンします：
   ```bash
   git clone https://github.com/sukonbu-54321/sukonbu-kakeibo.git
   cd sukonbu-kakeibo
   ```
2. ローカルで動作確認する場合は、`public/firebase-config.example.json` をコピーして `public/firebase-config.json` を作成し、ご自身の Firebase プロジェクトの設定値を入力してください。
   （※ Firebase Hosting 環境では `/__/firebase/init.json` から自動取得されるため設定ファイルは不要です）
3. `public` ディレクトリを任意のローカルサーバー（または `firebase serve`）で起動してアクセスします。

