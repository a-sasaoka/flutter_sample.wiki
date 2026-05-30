# 🧪 package:checks テスト検証（アサーション）ガイド

このページでは、これまで使っていたテストの検証機能（`expect`）と、新しく導入する `package:checks` の違いやメリットを、サンプルコードを交えて分かりやすく解説します。

---

### 1. なにが変わるの？（一目でわかる違い）

テストで「実際の結果」と「期待する結果」が合っているかをチェックする書き方が変わります。

| 項目 | これまでの書き方 (`expect`) | 新しい書き方 (`checks`) |
| :--- | :--- | :--- |
| **書き方の流れ** | `expect(実際のもの, 期待するもの);` | `check(actual).検証ルール();` |
| **読みやすさ** | 右から左に視線が戻る | 左から右に英語の文章として流れる |
| **失敗時のメッセージ** | シンプル（不合格であることだけが分かる） | 超親切（どこがどう違ったのか詳細に表示） |

---

### 2. 違いその①：英語の文章のように読める（可読性）

これまでは、検証したいもの（主語）と期待する結果（述語）が離れており、右から左に戻って読む必要がありました。
`checks` を使うと、英語の文章（主語 ➔ 動詞 ➔ 目的語）のように左から右へスムーズに読めます。

#### 💻 具体的なコード比較

```dart
// --- ① 基本的なイコールのテスト ---
// 【これまで】
expect(userName, 'たろう'); // 「userNameが『たろう』であることを期待する」
// 【これから】
check(userName).equals('たろう'); // 「userNameをチェックする。それは『たろう』と等しい」

// --- ② リストの長さのテスト ---
// 【これまで】
expect(memos.length, 1);
// 【これから】
check(memos).length.equals(1); // memosの（.）長さを（length）チェックして1と等しい（.equals）

// --- ③ 型のテスト ---
// 【これまで】
expect(exception, isA<NetworkException>());
// 【これから】
check(exception).isA<NetworkException>(); // exceptionはNetworkException型である
```

---

### 3. 違いその②：失敗した時のメッセージが「超親切」（デバッグ効率）

テストが失敗（不合格）になったとき、何が原因で落ちたのかを教えてくれるメッセージが、格段に分かりやすくなります。

#### ❌ テストが落ちた時のメッセージの比較

「メモ一覧のリストの長さが **2** であること」を期待していたのに、実際には **3** だった場合：

##### 【これまで（expect）】
> Expected: <2>
>   Actual: <3>
（※「2を期待したけど実際は3だった」という事実だけが表示されます）

##### 【これから（checks）】
> Expected: a value that:
>   has length that:
>     equals <2>
> Actual: a List with 3 elements
>   Which: has length of <3>
（※「**リストの長さが2であることを期待していましたが、実際のリストは3つの要素を持っており、長さは3でした**」のように、どの部分の検証でズレが生じたかを細かく教えてくれます）

---

### 4. 違いその③：複数のチェックをすっきりまとめられる（カスケード）

これまでは、1つの変数に対していくつも項目をチェックしたい場合、`expect` を何行も書く必要がありました。
`checks` では、Dartの `..` (カスケード演算子) を使うことで、1つの変数に対するチェックをスマートにまとめられます。

#### 💻 具体的なコード比較

```dart
// 新しく作ったユーザー情報をチェックするテスト
final newUser = UserModel(name: '花子', age: 20);

// 【これまで】
expect(newUser.name, '花子');
expect(newUser.age, 20);

// 【これから】
check(newUser)
  ..has((u) => u.name, 'name').equals('花子') // nameプロパティが「花子」と等しいこと
  ..has((u) => u.age, 'age').equals(20);    // ageプロパティが「20」と等しいこと
```

---

### 5. 違いその④：非同期処理（Future / Stream）が書きやすい

非同期処理（時間のかかる処理や、データの流れ）のテストも、直感的で安全に書けるようになります。

#### 💻 具体的なコード比較

##### ⏳ Future（非同期で値が返ってくる処理）のテスト
```dart
// 【これまで】
expect(fetchData(), completion(equals('データ')));

// 【これから】
// awaitを使って、結果が返ってくる（completesする）のを待ってからチェックします
await check(fetchData()).completes((data) => data.equals('データ'));
```

##### 🌊 Stream（何回もデータが流れてくる処理）のテスト
`StreamQueue` という道具と組み合わせて、流れてくるデータを順番にチェックできます。
```dart
// テスト用のデータの流れ（Stream）を作成
final numbers = StreamQueue(Stream.fromIterable([10, 20, 30]));

// 【これまで】
await expectLater(numbers, emitsThrough(20));

// 【これから】
// 20が流れてくるまで待機し、届いた値が20と等しいか検証します
await check(numbers).emitsThrough((value) => value.equals(20));
```

---

### 💡 移行クイックチートシート（逆引き）

書き換えに迷ったときは、この表を参考にしてください！

| これまでの書き方 (`expect`) | 新しい書き方 (`checks`) |
| :--- | :--- |
| `expect(x, true);` / `isTrue` | `check(x).isTrue();` |
| `expect(x, false);` / `isFalse` | `check(x).isFalse();` |
| `expect(x, null);` / `isNull` | `check(x).isNull();` |
| `expect(x, isNotNull);` | `check(x).isNotNull();` |
| `expect(str, startsWith('a'));` | `check(str).startsWith('a');` |
| `expect(list, contains('a'));` | `check(list).contains('a');` |
| `expect(list, isEmpty);` | `check(list).isEmpty();` |
