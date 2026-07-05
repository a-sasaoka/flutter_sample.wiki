# GoRouterにおける `go` と `push` の使い分けガイド

本プロジェクトでは、画面遷移（ルーティング）に **GoRouter** を採用しています。
開発の際、画面遷移を `go` で行うべきか `push` で行うべきかの基準をここにまとめます。

---

## 1. 直感的な違い（たとえ話）

| 遷移方法 | イメージ | 特徴 |
| :--- | :--- | :--- |
| **`go`** | **ワープ（瞬間移動）** | 指定したURLへジャンプし、そのURLに必要な「戻り道（履歴スタック）」をルーターが自動的に作り直します。 |
| **`push`** | **重ね貼り** | 今見ている画面の上に、新しい画面をペタッと重ねて貼ります。戻ると「直前に見ていた画面」に戻ります。 |

---

## 2. `go` を使うべきケース

基本的には **「アプリの標準的なルート（親子関係）に沿って進むとき」** や **「履歴をリセットしたいとき」** に使用します。

### ① タブ内の親子関係に沿った通常の遷移
アプリの基本構造（タブなど）に沿って遷移する場合です。
*   **理由**: URLが `/settings/profile` のように正しく変化し、Webブラウザで直接そのURLを開いたり（ディープリンク）、リロードした際にも、ルーターが自動的に「親画面（設定画面）」を後ろに用意してくれます。
*   **プロジェクト内の例**:
    *   [chart_input_screen.dart:L68](file:///Users/a.sasaoka/develop/flutter/flutter_sample/lib/src/features/chart/presentation/chart_input_screen.dart#L68) (`ChartDisplayRoute().go(context)`)
    *   [settings_screen.dart:L40](file:///Users/a.sasaoka/develop/flutter/flutter_sample/lib/src/features/settings/presentation/settings_screen.dart#L40) (`ProfileEditRoute().go(context)`)

### ② エラー画面からホームなどへ戻る「やり直し」の遷移
存在しないパスなどから、安全な初期画面に復帰する場合です。
*   **理由**: エラー画面に至るまでに積まれた「不正なURLの履歴スタック」をすべて破棄（リセット）し、きれいな状態でホームから再スタートさせるためです。
*   **プロジェクト内の例**:
    *   [not_found_screen.dart:L69](file:///Users/a.sasaoka/develop/flutter/flutter_sample/lib/src/core/widgets/not_found_screen.dart#L69) (`context.go('/')`)

---

## 3. `push` を使うべきケース

基本的には **「一時的に別の画面を重ねて見せたいとき」** や **「元の画面に戻る必要があるとき」** に使用します。

### ① どこからでも開く一時的な「割り込み画面」
特定の親子関係に縛られず、今いる場所の上に重ねて表示したい画面（例：詳細画面、設定編集画面、開発者ログ画面など）です。
*   **理由**: 戻るボタンを押した際に、ユーザーが「直前に見ていた画面」へ確実に帰れるようにするためです。
*   **プロジェクト内の例**:
    *   [home_screen.dart:L142](file:///Users/a.sasaoka/develop/flutter/flutter_sample/lib/src/features/home/presentation/home_screen.dart#L142) (`Navigator.of(context).push` による `TalkerScreen` への遷移)

### ② 遷移先から「データ（値）」を受け取りたい場合
画面を開いて、閉じられた時にデータを受け取るような処理を行う場合です。
*   **理由**: `push` は `Future` を返すため、`await` で遷移先が閉じられた時の結果を受け取ることができます。
*   **実装イメージ**:
    ```dart
    // 日本語コメント付きのサンプルコード
    final result = await context.push<String>('/select-item');
    if (result != null) {
      // 選択されたデータを使って処理を行う
      updateSelectedItem(result);
    }
    ```

---

## 4. クイック判断フロー

遷移方法に迷った際は、以下の順番で考えてみてください。

```mermaid
graph TD
    A[画面遷移を実装したい] --> B{遷移先からデータを受け取るか？}
    B -- Yes --> C["push() を使う"]
    B -- No --> D{エラー画面からの復帰などスタックを全リセットしたいか？}
    D -- Yes --> E["go() を使う"]
    D -- No --> F{その遷移はURLの親子関係（階層）に沿っているか？}
    F -- Yes --> E
    F -- No --> C
```
