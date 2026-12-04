# 第4回 配列・文字列・DOM操作／総合演習

<!-- TOC -->

## 目次

- [今回のゴール](#今回のゴール)
- [1. 配列の基本操作とメソッド](#1-配列の基本操作とメソッド)
  - [1.1 生成・アクセス・変更](#11-生成アクセス変更)
  - [1.2 スプレッド演算子・分割代入（第1回の復習）](#12-スプレッド演算子分割代入第1回の復習)
  - [1.3 `forEach` / `map` / `filter` / `reduce`（重要・頻出）](#13-foreach--map--filter--reduce重要頻出)
  - [1.4 その他のES6配列メソッド](#14-その他のes6配列メソッド)
- [2. 文字列操作／JSONの基本](#2-文字列操作jsonの基本)
  - [2.1 文字列の連結・部分取得・検索](#21-文字列の連結部分取得検索)
  - [2.2 split / join / replace](#22-split--join--replace)
  - [2.3 JSONの基本（parse / stringify）](#23-jsonの基本parse--stringify)
- [3. DOM操作の基本](#3-dom操作の基本)
  - [3.1 要素の取得](#31-要素の取得)
  - [3.2 要素の作成と追加](#32-要素の作成と追加)
  - [3.3 イベント処理](#33-イベント処理)
- [4. 総合演習：簡易メモアプリ（Vanilla JS版）](#4-総合演習簡易メモアプリvanilla-js版)
  - [4.1 要件](#41-要件)
  - [4.2 ひな形（`memo.js` リポジトリの構成）](#42-ひな形memojs-リポジトリの構成)
  - [4.3 手順（`memo.js` リポジトリの提出フロー）](#43-手順memojs-リポジトリの提出フロー)
  - [発展課題（時間が余ったら／持ち帰り課題）](#発展課題時間が余ったら持ち帰り課題)
- [モジュールB総復習（第1〜4回）](#モジュールb総復習第14回)
- [参考リンク](#参考リンク)

<!-- /TOC -->

## 今回のゴール

- 配列の基本操作と、`forEach` / `map` / `filter` / `reduce` を使い分けられるようになる
- 文字列の基本操作（連結・部分取得・検索・置換）ができるようになる
- DOM操作（要素の取得・作成・追加、イベント処理）の基本を理解する
- 総合演習として「簡易メモアプリ（Vanilla JS版）」を完成させ、GitHubに提出する（**このモジュールの最終課題**）

---

## 1. 配列の基本操作とメソッド

### 1.1 生成・アクセス・変更

```js
const fruits = ["apple", "banana", "cherry"];
console.log(fruits[0]); // apple
fruits[1] = "blueberry"; // 要素の変更
console.log(fruits.length); // 3

fruits.push("orange"); // 末尾に追加
fruits.pop(); // 末尾を削除
fruits.unshift("mango"); // 先頭に追加
fruits.shift(); // 先頭を削除
```

### 1.2 スプレッド演算子・分割代入（第1回の復習）

```js
const fruits1 = ["apple", "banana"];
const fruits2 = ["date", "elderberry"];
const combined = [...fruits1, ...fruits2];

console.log(combined); // ["apple", "banana", "date", "elderberry"]

const [first, second, ...restFruits] = combined;
console.log(first, second, restFruits); // apple banana ["date", "elderberry"]
```

### 1.3 `forEach` / `map` / `filter` / `reduce`（重要・頻出）

Reactでリスト表示をするときに必ず使うメソッド群です。ここでしっかり手を動かしておきましょう。

```js
const numbers = [1, 2, 3, 4, 5];

// forEach：配列を「1つずつ処理する」だけ。戻り値は使わない
numbers.forEach((number, index) => {
  console.log(`Index: ${index}, Number: ${number}`);
});

// map：各要素を「変換」して、新しい配列を作る
const doubled = numbers.map((num) => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// filter：条件に合う要素だけを残して、新しい配列を作る
const evenNumbers = numbers.filter((num) => num % 2 === 0);
console.log(evenNumbers); // [2, 4]

// reduce：配列全体を「1つの値」にまとめる
const sum = numbers.reduce((accumulator, currentValue) => {
  return accumulator + currentValue;
}, 0);
console.log(sum); // 15
```

**ポイント**：「元の配列は変更されない（`numbers` はそのまま）」ことを必ず確認しておきましょう。`map` / `filter` は新しい配列を返す、という性質がReactのstate更新の基本ルールにそのままつながります。

#### 共通の仕組み：コールバック関数

`forEach` / `map` / `filter` は、どれも「**配列の要素1つごとに、渡した関数（コールバック関数）を呼び出す**」メソッドです。コールバック関数には、次の3つの引数が順番に渡されます（使わない引数は省略してかまいません）。

| 引数    | 中身                       | 例（`[10, 20, 30]` の2回目の呼び出し） |
| ------- | -------------------------- | -------------------------------------- |
| 第1引数 | 現在の要素                 | `20`                                   |
| 第2引数 | 現在の要素のインデックス   | `1`                                    |
| 第3引数 | 元の配列そのもの           | `[10, 20, 30]`                         |

```js
const scores = [10, 20, 30];

scores.forEach((score, index, array) => {
  console.log(score, index, array);
});
// 10 0 [10, 20, 30]
// 20 1 [10, 20, 30]
// 30 2 [10, 20, 30]
```

3つのメソッドの違いは、「**コールバック関数の戻り値をどう使うか**」と「**メソッド自体が何を返すか**」だけです。

| メソッド  | コールバックの戻り値の意味     | メソッドの戻り値                     | 主な用途                     |
| --------- | ------------------------------ | ------------------------------------ | ---------------------------- |
| `forEach` | 使われない（無視される）       | `undefined`                          | 表示・ログ出力などの「処理」 |
| `map`     | 新しい配列の要素になる         | 元と**同じ長さ**の新しい配列         | 各要素の「変換」             |
| `filter`  | `true` なら残す／`false` なら捨てる | 元と**同じか短い**新しい配列    | 条件による「絞り込み」       |

#### `forEach`：各要素に対して処理を「実行する」

`for` 文の代わりに使える、もっとも素朴なメソッドです。新しい配列は作らず、`console.log` やDOMへの追加など「何かをする」ために使います。

```js
const fruits = ["apple", "banana", "cherry"];

// for文で書いた場合
for (let i = 0; i < fruits.length; i++) {
  console.log(`${i + 1}番目: ${fruits[i]}`);
}

// forEachで書いた場合（インデックスの管理が不要になる）
fruits.forEach((fruit, index) => {
  console.log(`${index + 1}番目: ${fruit}`);
});
// 1番目: apple
// 2番目: banana
// 3番目: cherry

// 戻り値は常に undefined なので、変数に入れても意味がない
const result = fruits.forEach((fruit) => fruit.toUpperCase());
console.log(result); // undefined
```

注意点：`forEach` は途中で `break` できません（コールバック内の `return` は「その回の処理を終える」だけで、`for` 文の `continue` に相当します）。途中で止めたい場合は `for...of` 文や、1.4 の `find` / `some` などを使いましょう。

```js
[1, 2, 3, 4].forEach((n) => {
  if (n === 2) return; // 2 だけスキップ（ループ自体は続く）
  console.log(n);
});
// 1
// 3
// 4
```

#### `map`：各要素を「変換」して新しい配列を作る

「すべての要素に同じ変換をかけた、新しい配列がほしい」ときに使います。コールバック関数が `return` した値が、そのまま新しい配列の要素になります。**元の配列と同じ長さ**の配列が必ず返ってきます。

```js
const prices = [100, 250, 400];

// 税込価格（10%）の配列を作る
const taxIncluded = prices.map((price) => Math.floor(price * 1.1));
console.log(taxIncluded); // [110, 275, 440]
console.log(prices); // [100, 250, 400]（元の配列はそのまま）

// 型を変えることもできる（数値 → 文字列）
const labels = prices.map((price, index) => `商品${index + 1}: ${price}円`);
console.log(labels); // ["商品1: 100円", "商品2: 250円", "商品3: 400円"]
```

実務では「オブジェクトの配列から、必要な情報だけを取り出す」用途でよく使います。

```js
const users = [
  { id: 1, name: "田中", age: 25 },
  { id: 2, name: "佐藤", age: 17 },
  { id: 3, name: "鈴木", age: 32 },
];

// 名前だけの配列を作る
const names = users.map((user) => user.name);
console.log(names); // ["田中", "佐藤", "鈴木"]

// オブジェクトを変換する（元のオブジェクトは書き換えず、スプレッド構文で新しいオブジェクトを作る）
const usersWithAdult = users.map((user) => ({ ...user, isAdult: user.age >= 18 }));
console.log(usersWithAdult[1]); // { id: 2, name: "佐藤", age: 17, isAdult: false }
```

アロー関数でオブジェクトを直接返すときは、`({ ... })` のように**丸括弧で囲む**必要があります（囲まないと `{` が関数本体の始まりと解釈されてしまいます）。

Reactでは、この `map` を使って「データの配列」を「画面要素の配列」に変換し、リストを表示します（Reactの回で詳しく扱います）。

```jsx
// 参考：Reactでのリスト表示（イメージ）
<ul>
  {users.map((user) => (
    <li key={user.id}>{user.name}</li>
  ))}
</ul>
```

#### `filter`：条件に合う要素だけを「絞り込む」

コールバック関数が `true`（または truthy な値）を返した要素だけを集めた、新しい配列を作ります。要素の値そのものは変わらず、**数が減る（または同じ）**だけです。

```js
const users = [
  { id: 1, name: "田中", age: 25 },
  { id: 2, name: "佐藤", age: 17 },
  { id: 3, name: "鈴木", age: 32 },
];

// 18歳以上のユーザーだけを残す
const adults = users.filter((user) => user.age >= 18);
console.log(adults); // [{ id: 1, name: "田中", age: 25 }, { id: 3, name: "鈴木", age: 32 }]

// 条件に合う要素が1つもなければ、空配列が返る（null や undefined にはならない）
const seniors = users.filter((user) => user.age >= 65);
console.log(seniors); // []
```

`filter` は「**特定の要素を削除した新しい配列を作る**」ときにもよく使います。今回の総合演習（メモアプリ）や、Reactでの削除処理でも定番の書き方です。

```js
const memos = ["本を読む", "買い物に行く", "掃除をする"];

// インデックス 1 のメモを「削除」した新しい配列を作る
const deleteIndex = 1;
const newMemos = memos.filter((memo, index) => index !== deleteIndex);
console.log(newMemos); // ["本を読む", "掃除をする"]
console.log(memos); // ["本を読む", "買い物に行く", "掃除をする"]（元の配列はそのまま）

// id で削除する場合（Reactではこちらの形がよく出てくる）
const remainingUsers = users.filter((user) => user.id !== 2);
console.log(remainingUsers.map((user) => user.name)); // ["田中", "鈴木"]
```

#### 組み合わせて使う（メソッドチェーン）

`map` と `filter` はどちらも新しい配列を返すので、`.` でつなげて続けて呼び出せます。上から順に「絞り込む → 変換する」と読めるので、処理の流れが分かりやすくなります。

```js
const users = [
  { id: 1, name: "田中", age: 25 },
  { id: 2, name: "佐藤", age: 17 },
  { id: 3, name: "鈴木", age: 32 },
];

// 18歳以上のユーザーの名前を「〜さん」付きで取り出す
const adultNames = users
  .filter((user) => user.age >= 18) // ① 絞り込む
  .map((user) => `${user.name}さん`); // ② 変換する

console.log(adultNames); // ["田中さん", "鈴木さん"]
```

参考：Pythonのリスト内包表記と比べると、次のような対応関係になります。

```python
# Python
adult_names = [f"{u['name']}さん" for u in users if u["age"] >= 18]
```

```js
// JavaScript
const adultNames = users.filter((u) => u.age >= 18).map((u) => `${u.name}さん`);
```

#### よくある間違い

**① `map` で `{}` を使ったのに `return` を書き忘れる**

アロー関数で `{}` を使うと、`return` を書かない限り戻り値は `undefined` になります。

```js
const numbers = [1, 2, 3];

const wrong = numbers.map((n) => {
  n * 2; // return がない！
});
console.log(wrong); // [undefined, undefined, undefined]

const correct1 = numbers.map((n) => {
  return n * 2;
});
const correct2 = numbers.map((n) => n * 2); // 1行なら {} と return を省略できる
console.log(correct1, correct2); // [2, 4, 6] [2, 4, 6]
```

**② `forEach` の戻り値を使おうとする**

新しい配列がほしいときは `forEach` ではなく `map` / `filter` を使います。

```js
const numbers = [1, 2, 3];

// NG：forEach は常に undefined を返す
const doubledNG = numbers.forEach((n) => n * 2);
console.log(doubledNG); // undefined

// OK
const doubledOK = numbers.map((n) => n * 2);
console.log(doubledOK); // [2, 4, 6]
```

**③ `map` / `filter` の中で元の配列やオブジェクトを書き換える**

`map` / `filter` 自体は元の配列を変更しませんが、コールバックの中で要素（オブジェクト）を直接書き換えると、元のデータも変わってしまいます。Reactでは画面が正しく更新されない原因になるので、新しいオブジェクトを作って返す習慣をつけましょう。

```js
const items = [{ name: "りんご", price: 100 }];

// NG：元のオブジェクトを直接書き換えている
const ngItems = items.map((item) => {
  item.price = item.price * 2;
  return item;
});
console.log(items[0].price); // 200（元のデータまで変わってしまった！）

// OK：スプレッド構文で新しいオブジェクトを作る
const original = [{ name: "りんご", price: 100 }];
const okItems = original.map((item) => ({ ...item, price: item.price * 2 }));
console.log(original[0].price); // 100（元のデータはそのまま）
console.log(okItems[0].price); // 200
```

**④ `filter` のコールバックで条件を `return` し忘れる**

`{}` を使って `return` を忘れると、すべて `undefined`（falsy）扱いになり、結果が空配列になります。

```js
const numbers = [1, 2, 3, 4];
const evens = numbers.filter((n) => {
  n % 2 === 0; // return がない！
});
console.log(evens); // []
```

#### 練習問題

`practice_array.js` というファイルを作成し、次の配列を使って各問題のコードを書いてみましょう。書けたら `node practice_array.js` で実行して、結果を確認します。

`practice_array.js`：

```js
const products = [
  { id: 1, name: "ノート", price: 150, stock: 10 },
  { id: 2, name: "ボールペン", price: 100, stock: 0 },
  { id: 3, name: "消しゴム", price: 80, stock: 5 },
  { id: 4, name: "ファイル", price: 300, stock: 2 },
];
```

1. `forEach` を使って、`"ノート: 150円"` のように全商品を1行ずつ表示する
2. `map` を使って、商品名だけの配列 `["ノート", "ボールペン", "消しゴム", "ファイル"]` を作る
3. `filter` を使って、在庫（`stock`）がある商品だけの配列を作る
4. `filter` と `map` を組み合わせて、「100円以上で在庫がある商品」の名前の配列 `["ノート", "ファイル"]` を作る
5. `filter` を使って、`id` が `3` の商品を取り除いた新しい配列を作る（`products` は変更しないこと）

解答例は [04_練習問題.解答例.md](04_練習問題.解答例.md) にあります。

### 1.4 その他のES6配列メソッド

```js
const numbers = [1, 2, 3, 4, 5];
console.log(numbers.find((n) => n > 3)); // 4（最初に条件に合う要素）
console.log(numbers.findIndex((n) => n > 3)); // 3（そのインデックス）
console.log(numbers.includes(3)); // true
```

---

## 2. 文字列操作／JSONの基本

### 2.1 文字列の連結・部分取得・検索

```js
const firstName = "John";
const lastName = "Doe";

// テンプレート文字列を使った連結（推奨）
const fullName = `${firstName} ${lastName}`;

const str = "Hello, World!";
console.log(str.slice(0, 5)); // "Hello"
console.log(str.slice(-6)); // "World!"
console.log(str.indexOf("World")); // 7
```

### 2.2 split / join / replace

```js
const csv = "apple,banana,cherry";
const fruitsArray = csv.split(","); // ["apple", "banana", "cherry"]
console.log(fruitsArray); // ["apple", "banana", "cherry"]
console.log(fruitsArray.join(" / ")); // "apple / banana / cherry"

const str = "Hello, world! Hello again!";
console.log(str.replace("Hello", "Hi")); // 最初の1つだけ置換
console.log(str.replace(/Hello/g, "Hi")); // gフラグで全て置換
```

`split` と `join` は、**文字列と配列を行き来する**ための、対になるメソッドです。

| メソッド            | 呼び出す対象 | 変換の向き     | イメージ                                           |
| ------------------- | ------------ | -------------- | -------------------------------------------------- |
| `文字列.split(区切り)` | 文字列       | 文字列 → 配列 | `"a,b,c"` を `,` で切り分けて `["a", "b", "c"]` に |
| `配列.join(区切り)`    | 配列         | 配列 → 文字列 | `["a", "b", "c"]` を `,` でつないで `"a,b,c"` に   |

`split` は**文字列のメソッド**、`join` は**配列のメソッド**である点に注意しましょう（`"abc".join()` や `["a"].split()` はエラーになります）。

#### `split`：文字列を区切って配列にする

引数に渡した「区切り文字」の位置で文字列を切り分け、切り分けた部分を要素とする配列を返します。区切り文字そのものは結果に含まれません。元の文字列は変更されません。

```js
const csv = "apple,banana,cherry";
console.log(csv.split(",")); // ["apple", "banana", "cherry"]

const email = "taro@example.com";
const [user, domain] = email.split("@"); // 分割代入と組み合わせると便利
console.log(user, domain); // taro example.com

const date = "2026-12-03";
const [year, month, day] = date.split("-");
console.log(year, month, day); // 2026 12 03（すべて「文字列」なので注意）
```

区切り文字の指定によって、結果が次のように変わります。

```js
// 区切り文字が見つからない → 元の文字列が1つだけ入った配列
console.log("apple".split(",")); // ["apple"]

// 空文字 "" を指定 → 1文字ずつに分割
console.log("abc".split("")); // ["a", "b", "c"]

// 引数を省略 → 分割されず、文字列全体が1つだけ入った配列
console.log("abc".split()); // ["abc"]

// 区切り文字が連続・末尾にある → その部分は空文字 "" になる
console.log("a,,b,".split(",")); // ["a", "", "b", ""]

// 空文字列を分割 → 空配列ではなく [""] になる
console.log("".split(",")); // [""]

// 第2引数で、取り出す要素数の上限を指定できる
console.log("a,b,c,d".split(",", 2)); // ["a", "b"]
```

実際のデータでは、区切り文字の前後に余分なスペースが入っていることがよくあります。その場合は 1.3 の `map` と `trim`（前後の空白を取り除く）を組み合わせます。

```js
const input = "apple, banana , cherry";
console.log(input.split(",")); // ["apple", " banana ", " cherry"]（空白が残る）
console.log(input.split(",").map((s) => s.trim())); // ["apple", "banana", "cherry"]
```

区切り文字には**正規表現**も使えます。たとえば `/\s+/` は「1個以上の連続する空白（スペース・タブ・改行）」を表すので、空白の数がバラバラな文章を単語に分けられます。

```js
const sentence = "  hello   world  js ";
console.log(sentence.trim().split(/\s+/)); // ["hello", "world", "js"]
```

#### `join`：配列の要素をつないで文字列にする

配列の各要素を、引数に渡した「区切り文字」をはさみながらつなげて、1つの文字列を返します。元の配列は変更されません。

```js
const fruits = ["apple", "banana", "cherry"];

console.log(fruits.join(" / ")); // "apple / banana / cherry"
console.log(fruits.join("-")); // "apple-banana-cherry"
console.log(fruits.join("")); // "applebananacherry"（区切りなしで連結）
console.log(fruits.join()); // "apple,banana,cherry"（省略するとカンマ区切り）
```

要素が文字列でなくても、自動的に文字列に変換されてつながります。ただし `null` と `undefined` は空文字として扱われます。

```js
console.log([2026, 12, 3].join("/")); // "2026/12/3"
console.log([1, null, undefined, 2].join("-")); // "1---2"
```

`map` で各要素を文字列に整形してから `join` でまとめる、という組み合わせもよく使います。

```js
const memos = ["本を読む", "買い物に行く"];
const text = memos.map((memo, index) => `${index + 1}. ${memo}`).join("\n");
console.log(text);
// 1. 本を読む
// 2. 買い物に行く
```

#### `split` と `join` を組み合わせる

「`split` で配列にする → 配列として加工する → `join` で文字列に戻す」という流れは、文字列処理の定番パターンです。

```js
// 区切り文字を置き換える（"-" を "/" に）
console.log("2026-12-03".split("-").join("/")); // "2026/12/03"

// 文字列を反転する（文字列には reverse がないので、一度配列にする）
console.log("hello".split("").reverse().join("")); // "olleh"

// 単語の数を数える
console.log("JavaScript is fun".split(" ").length); // 3
```

参考：`split(A).join(B)` は「`A` をすべて `B` に置き換える」のと同じ結果になるため、`replaceAll` がなかった頃は全置換の書き方としてよく使われていました。現在は `str.replaceAll("A", "B")` で書けます。

```js
const text2 = "I love JS and JS loves me";
console.log(text2.split("JS").join("TS")); // "I love TS and TS loves me"
console.log(text2.replaceAll("JS", "TS")); // 同じ結果
```

#### Pythonとの比較

Pythonにも同じ機能がありますが、`join` の書き方が逆になっている点に注意しましょう。

| 処理             | Python                      | JavaScript                  |
| ---------------- | --------------------------- | --------------------------- |
| 文字列 → リスト  | `"a,b,c".split(",")`        | `"a,b,c".split(",")`        |
| リスト → 文字列  | `",".join(["a", "b", "c"])` | `["a", "b", "c"].join(",")` |
| 空白で分割       | `" a  b ".split()`          | `" a  b ".trim().split(/\s+/)` |
| 1文字ずつ分割    | `list("abc")`               | `"abc".split("")`           |

Pythonの `split()`（引数なし）は空白でうまく分割してくれますが、JavaScriptの `split()`（引数なし）は**分割しない**ので、同じ感覚で使うと間違えます。

#### 補足：絵文字を1文字ずつ分割するとき

`split("")` は文字列を内部的な単位（UTF-16）で分割するため、絵文字などの一部の文字が壊れてしまいます。絵文字を含む可能性がある場合は、スプレッド構文 `[...str]` を使うと正しく1文字ずつに分けられます。

```js
console.log("😀あ".split("")); // ["\ud83d", "\ude00", "あ"]（絵文字が2つに割れてしまう）
console.log([..."😀あ"]); // ["😀", "あ"]
```

### 2.3 JSONの基本（parse / stringify）

メモアプリでデータを保存する際に使う、非常に重要な仕組みです。

```js
const person = {
  name: "田中太郎",
  age: 30,
  skills: ["HTML", "CSS", "JavaScript"],
};

const jsonString = JSON.stringify(person); // オブジェクト→JSON文字列
console.log(jsonString);

const parsedPerson = JSON.parse(jsonString); // JSON文字列→オブジェクト
console.log(parsedPerson.name); // "田中太郎"

// localStorageへの保存例（ブラウザを閉じてもデータが残る）
function saveTask(task) {
  const tasks = JSON.parse(localStorage.getItem("tasks") || "[]");
  tasks.push(task);
  localStorage.setItem("tasks", JSON.stringify(tasks));
}

saveTask("買い物に行く");
console.log(localStorage.getItem("tasks")); // ["買い物に行く"]（実行するたびに増える）
```

※ `localStorage` はブラウザの機能なので、ブラウザの開発者ツールのコンソールで実行してください（Node.jsでは動きません）。

---

## 3. DOM操作の基本

DOM操作は対象となるHTML要素が必要なので、以下はHTMLファイルとして保存し、ブラウザで開いて試してください（結果は開発者ツールのコンソールに表示されます）。

### 3.1 要素の取得

```html
<!doctype html>
<html lang="ja">
  <head>
    <meta charset="UTF-8" />
    <title>要素の取得</title>
  </head>
  <body>
    <p id="myElement">idで取得する要素</p>
    <p class="myClass">classで取得する要素1</p>
    <p class="myClass">classで取得する要素2</p>
    <div class="container">
      <div>.container直下のdiv</div>
    </div>
    <ul>
      <li>項目1</li>
      <li>項目2</li>
      <li>項目3</li>
    </ul>

    <script>
      const element = document.getElementById("myElement");
      const elements = document.getElementsByClassName("myClass");
      const element2 = document.querySelector(".container > div");
      const elements2 = document.querySelectorAll("ul li");

      console.log(element.textContent); // idで取得する要素
      console.log(elements.length); // 2
      console.log(element2.textContent); // .container直下のdiv
      console.log(elements2.length); // 3
    </script>
  </body>
</html>
```

### 3.2 要素の作成と追加

```html
<!doctype html>
<html lang="ja">
  <head>
    <meta charset="UTF-8" />
    <title>要素の作成と追加</title>
  </head>
  <body>
    <h1>要素の作成と追加</h1>

    <script>
      const newDiv = document.createElement("div");
      newDiv.textContent = "新しい要素";
      document.body.appendChild(newDiv);
    </script>
  </body>
</html>
```

### 3.3 イベント処理

```html
<!doctype html>
<html lang="ja">
  <head>
    <meta charset="UTF-8" />
    <title>イベント処理</title>
  </head>
  <body>
    <form>
      <input id="myInput" placeholder="何か入力してください" />
      <button id="myButton">送信</button>
    </form>

    <script>
      document.getElementById("myButton").addEventListener("click", (event) => {
        console.log("クリックされました！");
        event.preventDefault(); // デフォルトの動作（フォーム送信によるページ再読み込み）を防ぐ

        const inputValue = document.getElementById("myInput").value;
        console.log(`入力値: ${inputValue}`);
      });
    </script>
  </body>
</html>
```

---

## 4. 総合演習：簡易メモアプリ（Vanilla JS版）

**これがモジュールBの最終課題です。** ここまでの配列操作・DOM操作・イベント処理をすべて使って、メモアプリを完成させます。

### 4.1 要件

- テキストフィールドにメモを入力できる
- 「追加」ボタンでメモ一覧に追加される（追加されたメモには「削除」ボタンを表示）
- 「削除」ボタンでそのメモが一覧から削除される

### 4.2 ひな形（`memo.js` リポジトリの構成）

リポジトリの主なファイル構成：

```text
memo.js/
├── README.md
├── index.html
├── css/
│   └── styles.css
└── js/
    └── index.js
```

`index.html`（配布済みのひな形）：

```html
<!doctype html>
<html lang="ja">
  <head>
    <title>簡単メモアプリ</title>
    <meta charset="UTF-8" />
    <link rel="stylesheet" href="css/styles.css" />
  </head>

  <body>
    <h1 id="title">簡単メモアプリ</h1>
    <input id="add-text" />
    <button id="add-button">追加</button>
    <div class="container">
      <p>メモ一覧</p>
      <ul id="memo-list">
        <li>
          <div>
            <p>本を読む</p>
            <button>削除</button>
          </div>
        </li>
      </ul>
    </div>
    <script src="js/index.js"></script>
  </body>
</html>
```

`<ul id="memo-list">` の中の `<li>` は、メモ1件分の表示イメージです。JavaScriptでメモを追加するときは、この `<li><div><p>…</p><button>削除</button></div></li>` と同じ構造の要素を作ると、`css/styles.css` のスタイルがそのまま適用されます。

`css/styles.css`（配布済み）：

```css
.container {
  border: solid 1px #ccc;
  padding: 16px;
  margin: 8px;
}

li > div {
  display: flex;
  align-items: center;
}

button {
  margin-left: 16px;
}
```

`js/index.js`（配布済み。ここに処理を書いていく）：

```js
// ここに処理を記述する
```

`js/index.js` の実装イメージ（配列＋DOM操作の組み合わせ）は [05_総合演習.実装例.md](05_総合演習.実装例.md) にあります。

### 4.3 手順（`memo.js` リポジトリの提出フロー）

1. **リポジトリをクローンする**（`memo.js` リポジトリ）
2. **ブランチを作成して切り替える**（自分の学生番号を使用）

   ```bash
   git switch -c <学生番号>
   # 例： git switch -c t26001
   ```

3. 上記の要件（入力・追加・削除）を実装する
4. **GitHubにpushする**

   ```bash
   git push origin <学生番号>
   # 例： git push origin t26001
   ```

### 発展課題（時間が余ったら／持ち帰り課題）

- 追加日時を各メモに表示する
- メモを `localStorage` に保存し、ページを再読み込みしても消えないようにする（2.3の `JSON.stringify` / `JSON.parse` を活用）
- 空メモ追加時に入力欄を赤く光らせるなど、簡単なバリデーション演出を加える

---

## モジュールB総復習（第1〜4回）

| 回    | テーマ                     | 一言でいうと                               |
| ----- | -------------------------- | ------------------------------------------ |
| 第1回 | 基本文法                   | 値を入れる箱と、条件分岐・繰り返しのルール |
| 第2回 | 関数・スコープ・非同期処理 | 処理の部品化と、「待ってから実行する」処理 |
| 第3回 | オブジェクト指向とクラス   | データと処理をひとまとめにした設計図と実体 |
| 第4回 | 配列・文字列・DOM操作      | データの集合を操作し、画面に反映する       |

次回からはReactに入ります。今日の `forEach` / `map` によるリスト表示や、`useState` の元になる「状態が変わったら画面を書き換える」という考え方は、そのままReactのstateにつながっていきます。

## 参考リンク

- 現代のJavaScriptチュートリアル：https://ja.javascript.info/array-methods
- 同：https://ja.javascript.info/document
- 同：https://ja.javascript.info/events
