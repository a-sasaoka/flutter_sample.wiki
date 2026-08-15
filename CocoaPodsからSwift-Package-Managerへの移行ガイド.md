# 📦 iOS: CocoaPodsからSwift Package Manager (SPM) への完全移行ガイド

iOS開発のトレンドである **CocoaPods から Swift Package Manager (SPM)** への移行手順と、チーム開発における運用ルール・注意点のまとめです。

---

## 🍱 1. 概要（なぜ移行するの？）

- **CocoaPods（旧手法）**: Ruby環境に依存した外部ツール。設定（Podfileなど）が複雑になりがち。
- **SPM (Swift Package Manager)**: Apple純正のパッケージ管理ツール。Xcodeに標準統合されており、ビルド時間の短縮やRubyトラブルの解消、保守性の向上が見込めます。

---

## 🚀 2. 移行の全体手順（代表者1名が実施）

チーム内で作業がバッティングしないよう、**代表者1名**が以下のコマンドを順番に実行し、Gitへコミット＆pushします。

### ステップ1：事前準備（Gitバックアップ）
作業前の状態を保存します。
```bash
git add .
git commit -m "chore: SPM移行作業開始"

```

---

### ステップ2：SPMの有効化＆プロジェクト設定の再生成

FlutterでSPMを有効にし、`Runner.xcodeproj`（Xcodeの設計図）をSPM対応の最新構造へアップデート（リフォーム）します。

```bash
# 1. 開発環境のFlutter SDKでSPMを有効化
flutter config --enable-swift-package-manager

# 2. 既存のiosプロジェクト設定ファイルを最新のSPM構造に更新
# ※lib/内のコードは消えません。ios/の基本設定のみ安全にアップデートされます。
flutter create --platforms=ios .

```

---

### ステップ3：CocoaPodsの除去とキャッシュのクリア

古いCocoaPodsの設定と依存ファイルを一括お掃除します。

```bash
# 1. ios フォルダへ移動
cd ios

# 2. Xcode内に埋め込まれたCocoaPodsの配線設定（ダクト）を完全除去
pod deintegrate

# 3. 不要になったキャッシュやロックファイルを削除
rm -rf Pods Podfile.lock .symlinks

# 4. プロジェクトルートに戻る
cd ..

# 5. Flutter全体のビルドキャッシュをリセット
flutter clean

```

> 💡 **保守性のポイント**: `ios/Podfile` は削除せずに残しておきます（SPM非対応パッケージ用）。

---

### ステップ4：SPMでの再構築・テスト・Git共有

SPM経由でパッケージを再取得し、ビルド確認後に共有します。

```bash
# 1. パッケージの再取得（SPM経由でダウンロードされます）
flutter pub get

# 2. 動作確認
flutter run

# 3. テストの実行
flutter test

# 4. 問題なければGitへコミット＆push
git add .
git commit -m "chore: CocoaPodsからSPMへ完全移行"
git push origin main

```

---

## 👥 3. チームメンバー（他の人たち）の対応手順

代表者がpushした後は、他のメンバーが `flutter create` や `pod deintegrate` を**実行する必要はありません**。最新コードを取り込んでキャッシュを消すだけで完了します。

```bash
# 1. SPM対応済みの最新コードを取り込む
git pull origin main

# 2. 手元に残っている古いCocoaPodsキャッシュを削除
cd ios
rm -rf Pods Podfile.lock .symlinks
cd ..

# 3. キャッシュクリアとパッケージ再取得
flutter clean
flutter pub get

```

---

## 🚚 4. SPM未対応ライブラリが存在する場合の挙動（ハイブリッド動作）

プロジェクト内でSPMに未対応の古いパッケージが含まれている場合でも、**問題なく移行して大丈夫です**。

FlutterとXcodeが自動的に以下のように使い分けてくれます。

* **SPM対応パッケージ**: SPM経由で取得・ビルド 📦
* **SPM未対応パッケージ**: `Podfile` を参照し、CocoaPodsが代打として自動取得 🚚

---

## 🕵️ 5. トトラブルシューティング

ビルドエラー等が発生した場合は、以下の **3ステップ** で解決を図ります。

1. **ステップ1：Xcodeのビルドキャッシュ（DerivedData）を消去する**
* Xcodeを開き、`Product` ➔ `Clean Build Folder` (`Cmd + Shift + K`) を実行する。


2. **ステップ2：パッケージのバージョンを最新化する**
* `pubspec.yaml` のパッケージを最新版に上げ、SPM対応バージョンが配布されていないか確認する。


3. **ステップ3：CocoaPodsの再インストールを試す（ハイブリッド時）**
* 代打のCocoaPods側でエラーが出ている場合、`cd ios && pod install` を直接打ってPodfileの整合性を整える。
