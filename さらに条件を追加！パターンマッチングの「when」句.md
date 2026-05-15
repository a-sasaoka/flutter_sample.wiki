# 🛡️ 見張り番を追加する！パターンマッチングの「when」句

このプロジェクトでは、`if-case` や `switch` で箱の中身（型）を確認する際に、さらに細かい条件を指定できる「`when`（ウェン）句」を活用しています。

これも初心者の方にわかりやすいように、「お弁当の宅配ボックス」に例えて解説します！

## 👮‍♂️ 「when」句とは？（厳しい見張り番）

前回の `if-case` では、「箱の中身がお弁当だったら取り出す」という安全な開封方法を学びました。
しかし、実際のアプリ開発では「お弁当が入っていて、かつ、賞味期限が切れていない時だけ取り出したい」というように、追加の条件が必要になることがよくあります。

この「かつ、〇〇の時だけ」という追加の条件（見張り番）をつける魔法の言葉が `when` です。

### ❌ 今までの書き方（箱を開けた後に、もう一度確認する）

箱を開けたあとに `if` を入れ子（マトリョーシカ状態）にして確認しています。
コードが右にどんどんズレていき、読みづらくなります。（ネストが深くなると言います）

```dart
// もし状態が AsyncData(成功) なら取り出す
if (state case AsyncData(:final value)) {
  // 取り出した後に、中身が空っぽじゃないかチェックする
  if (value.isNotEmpty) {
    print('データが入っています！: $value');
  }
}

```

### ✅ 推奨する書き方：when句（開ける前に見張り番が確認する）

`case` の後ろに `when 追加の条件` を書くことで、「型が合っていて、しかも条件を満たした時だけ」という処理を1行でスッキリ書くことができます！

```dart
// ✨安全＆スッキリ！
// 「もし状態が成功で、"かつ(when)" 中身が空っぽじゃないなら取り出すよ」
if (state case AsyncData(:final value) when value.isNotEmpty) {
  print('データが入っています！: $value');
}

```

---

## 🔀 switch文での大活躍！（条件による分岐）

`when` 句が最も輝くのは、`switch` 文と組み合わせた時です。
例えば、「データが空っぽの時」と「データが入っている時」で、画面の表示を分けたい場合、劇的にコードが綺麗になります。

```dart
// 状態（state）に応じて表示する画面（Widget）を切り替える
Widget buildScreen(AsyncValue<List<String>> state) {
  return switch (state) {
    // ① 成功した、"かつ" 中身が空っぽの場合
    AsyncData(:final value) when value.isEmpty => const Text('データがありません'),
    
    // ② 成功した（①の条件に当てはまらなかった通常の場合）
    AsyncData(:final value) => ListView(...), 
    
    // ③ エラーの場合
    AsyncError(:final error) => Text('エラー: $error'),
    
    // ④ ロード中などの場合
    _ => const CircularProgressIndicator(),
  };
}

```

※ `switch` は上から順番に確認していくため、特殊な条件（`when value.isEmpty`）を先に書くのがポイントです！

---

## 🗺️ 図解：when 句の仕組み

「箱の種類（型）」の確認と、「中身のチェック（条件）」の2つの関門を突破した時だけ、処理が実行されるイメージです。

```mermaid
graph TD
    Box["📦 <b>届いた箱（state）</b>"]
    TypeCheck{"🤔 <b>型は合ってる？</b><br><code>case AsyncData</code>"}
    WhenCheck{"👮‍♂️ <b>条件を満たしてる？</b><br><code>when value.isEmpty</code>"}
    Action["✅ <b>実行する！</b><br>空っぽ専用の画面を表示"]
    Skip["⏭️ <b>次の case へ</b>"]

    Box --> TypeCheck
    TypeCheck -->|Yes| WhenCheck
    TypeCheck -->|No| Skip
    WhenCheck -->|Yes| Action
    WhenCheck -->|No| Skip

    style Box fill:#fce4ec,stroke:#e91e63,stroke-width:2px,color:#000
    style TypeCheck fill:#fff3e0,stroke:#ff9800,stroke-width:2px,color:#000
    style WhenCheck fill:#e3f2fd,stroke:#2196f3,stroke-width:2px,color:#000
    style Action fill:#e8f5e9,stroke:#4caf50,stroke-width:2px,color:#000
    style Skip fill:#eceff1,stroke:#607d8b,stroke-width:2px,color:#000

```

---

## 🎯 プロジェクトのルール（まとめ）

このプロジェクトで、「型を取り出した後にすぐ `if` で判定している」処理を見つけたら、**`when` 句を使って1つにまとめられないか検討**しましょう！

**【メリット】**

1. **コードが平らになる（ネストが浅くなる）**: `if` のマトリョーシカを防ぎ、コードがスッキリと読みやすくなります。
2. **直感的に読める**: 英語の文法のように「〇〇のケースで、条件が××の時 (case 〇〇 when ××)」と自然に読むことができます。
3. **`switch` を強力に使える**: リストの空判定や、特定のIDの時だけの特別処理などを、`switch` だけで綺麗に振り分けることができます。

Dart 3の力をフル活用して、美しくてバグのないコードを目指しましょう✨