
# 📝 useState と useRef の違いと使い分け

`flutter_hooks` を使用してデータを保存・管理する際、**`useState`** と **`useRef`** の2つの道具が登場します。これらはどちらもデータを保持しますが、**「画面を書き換える（再描画する）かどうか」** という役割が全く異なります。

---

## 🍱 ひとことで言う違い（イメージ解説）

* **`useState` ＝ 「学校の黒板」**
* 文字を書き換えたら、教室の全員（画面）が「あ、変わった！」と気づいて、**画面が新しく作り直され（再描画され）ます。**


* **`useRef` ＝ 「机の中の秘密のメモ帳」**
* こっそり数字を書き換えても、周りの人（画面）にはバレません。**画面は一切作り直されません。**



---

## 🔀 2つの機能比較

| 道具の名前 | 画面の書き換え（再描画） | 主な使い道 |
| --- | --- | --- |
| **`useState`** | **する！** (値が変わると瞬時に反映) | カウンター、入力フォームの文字、スイッチのON/OFFなど、**ユーザーに見えるもの** |
| **`useRef`** | **しない！** (裏で静かにデータだけが変わる) | スクロールの位置、タイマーの管理、ボタンの連打防止など、**ユーザーに見えなくていい裏方のデータ** |

---

## 📖 1. useState（画面に連動させたいデータ）

「ここの値が変わったら、すぐに画面にも新しい値を表示してね！」という時に使います。

### 💻 サンプルコード（カウンター）

```dart
import 'package:flutter/material.dart';
import 'package:flutter_hooks/flutter_hooks.dart';

class CounterScreen extends HookWidget {
  const CounterScreen({super.key});

  @override
  Widget build(BuildContext context) {
    // useStateでカウンターの数字（黒板）を用意する。初期値は 0
    final counter = useState(0);

    return Scaffold(
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            // counter.value が変わるたびに、画面のこの文字が自動で書き換わる！
            Text('ボタンを押した回数: ${counter.value}'),
            ElevatedButton(
              onPressed: () {
                // ボタンを押したら、黒板の数字を +1 する
                // これを実行した瞬間、画面全体が「再描画」される
                counter.value++;
              },
              child: const Text('増やす'),
            ),
          ],
        ),
      ),
    );
  }
}

```

---

## 📖 2. useRef（画面を動かさず、裏で記憶したいデータ）

「データは書き換えたいけれど、画面は作り直さなくていい（むしろ作り直してほしくない）」という時に使います。

### 💻 サンプルコード（ボタンの連打防止・多重送信ブロック）

```dart
import 'package:flutter/material.dart';
import 'package:flutter_hooks/flutter_hooks.dart';

class SubmitScreen extends HookWidget {
  const SubmitScreen({super.key});

  @override
  Widget build(BuildContext context) {
    // useRefで「最後にボタンを押した時間」を記録するメモ帳を作る
    // 画面にこの時間を表示する必要はないので、useRefが最適！
    final lastPressedTime = useRef<DateTime?>(null);

    return Scaffold(
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            final now = DateTime.now();

            // 前に押した時間（メモ帳の中身）があるか確認
            if (lastPressedTime.value != null) {
              // 前回押してから1秒以内の連打だったら、処理を無視する
              if (now.difference(lastPressedTime.value!).inSeconds < 1) {
                // 裏で「連打された！」とログに出すだけ。画面は再描画されないので軽いです
                print('連打されたので無視します！');
                return;
              }
            }

            // 無事に送信できたら、今の時間をメモ帳（useRef）にこっそり上書きする
            // .valueを書き換えても、画面は再描画されません
            lastPressedTime.value = now;
            
            print('サーバーにデータを送信しました！');
          },
          child: const Text('送信する'),
        ),
      ),
    );
  }
}

```

---

## 🧪 【実験】もし連打防止の `useRef` を `useState` に変えたら？

上記の連打防止サンプルで、`useRef` の部分を `useState` に書き換えてもコード上のエラーにはならず、同じように動かすことができます。しかし、裏側ではアプリのパフォーマンスに影響が出る「無駄な再描画」が発生します。

### 🕵️ なぜダメなの？（3つのステップ）

1. **上書きした瞬間にアナウンスが鳴る**
ボタンを押して `lastPressedTime.value = now;` と中身を書き換えた瞬間、`useState` は「データが変わったよ！」と画面全体に大音量のアナウンス（通知）を飛ばします。
2. **画面全体がピキピキと作り直される（再描画）**
アナウンスを聞いたFlutterは、画面（`build` 関数の中身）を最初から最後まで全部描き直します。
3. **ユーザーには見えないのに、スマホは裏で大忙し**
画面には「最後に押した時間」なんてどこにも表示していません。つまり、**「見た目は1ミリも変わっていないのに、ボタンを押すたびにスマホのパワーを無駄遣いして画面を作り直している」** という非常に効率の悪い状態になってしまいます。

---

## 🛡️ 保守性とパフォーマンスのためのプロの判断基準

実務レベルの高い品質・サクサク動くアプリを保つための鉄則です。

> 💡 **「ユーザーの目に見える変化を起こしたい時は `useState`」**
> 💡 **「目に見えなくていい、裏の記憶ルールは `useRef`」**

これを意識して使い分けることで、コードを読む他の開発者も「あ、ここは画面が変わる場所なんだな」と一目で理解できるようになり、アプリも軽くなるためコードの保守性（読みやすさ・運用のしやすさ）が劇的に向上します。