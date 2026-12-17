## 1. Thymeleafとは
Thymeleaf（タイムリーフ）とは、JavaのSpring MVCなどと連携して使用されるテンプレートエンジンです。

HTMLをベースとして、Java側から受け取ったデータを埋め込んだり、条件分岐や繰り返し処理を行ったりすることで、動的なWebページを作成できます。
Thymeleafの主な特徴

| 特徴 | 内容 |
| --- | --- |
| HTMLベース | HTMLの属性を利用して記述するため、HTMLの知識を活用できる |
| 動的なページ作成 | Java側から受け取ったデータを画面に表示できる |
| ナチュラルテンプレート | Thymeleafを使用しない状態でも、HTMLとしてブラウザで表示できる |
| 分業のしやすさ | デザイナーがHTMLの見た目を確認しながら作業でき、開発者との分業がしやすい |

### ナチュラルテンプレートとは
ナチュラルテンプレートとは、Thymeleafの処理を行わなくても、HTMLファイル単体で画面の見た目を確認できる仕組みです。

例えば、通常のHTMLとして表示するための初期値を設定しておき、Thymeleafによる処理が実行された場合には、Java側から渡された値に置き換えることができます。

これにより、デザイナーはJavaの実行環境を用意しなくても、HTMLのデザインを確認できます。

## 2. ModelインターフェースとaddAttribute
Spring MVCでは、ControllerからViewにデータを渡すためにModelインターフェースを使用します。

### Modelとは
Modelとは、ControllerからViewに渡すデータを保持するための仕組みです。

例えば、Controllerでユーザーの名前を取得し、その名前を画面に表示したい場合に使用します。

### addAttributeとは
addAttribute は、Modelにデータを登録するためのメソッドです。

基本的な記述方法は以下のとおりです。

```
model.addAttribute("nickname", "アンコロ");
```

この場合、以下の2つの情報を結びつけています。
- nickname：データを識別するための名前（キー）
- アンコロ：実際に渡すデータ（値）
現実世界で例えると、「ニックネーム」という名前札と「アンコロ」という人物の情報を結びつけるようなものです。

View側では、このキーを指定することで対応する値を取得できます。

```
<p th:text="${nickname}">初期表示</p>
```

この場合、画面には「アンコロ」と表示されます。
## 3. ControllerとViewの作成

### HelloViewControllerの作成

Controllerは、ユーザーからのリクエストを受け取り、Viewに表示するデータを準備する役割を持ちます。

例えば、以下のようなControllerを作成します。

```
@Controller
public class HelloViewController {

    @GetMapping("/hello")
    public String hello(Model model) {

        model.addAttribute("nickname", "アンコロ");

        return "hello";
    }
}
```

このプログラムでは、以下の処理を行っています。
1. /hello へのGETリクエストを受け取る。
2. Modelにニックネームを登録する。
3. hello という名前のViewを返す。

### Viewの作成
Thymeleafでは、通常 templates フォルダ内にHTMLファイルを作成します。

例えば、hello.html を作成します。

```
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Hello</title>
</head>
<body>
    <h1 th:text="${nickname}">名前</h1>
</body>
</html>
```

Controllerから渡された nickname の値が、HTMLの表示内容に反映されます。

### リクエストハンドラメソッドとは

リクエストハンドラメソッドとは、Webブラウザなどから送信されたリクエストを処理するメソッドです。

Spring MVCでは、@GetMapping や @PostMapping などのアノテーションを付けて、どのURLやHTTPメソッドに対応するかを指定します。

## 4. ModelAndViewの使用方法
ModelAndViewとは、Model（画面に渡すデータ）とView（表示する画面）をまとめて扱うためのクラスです。

ModelとViewを別々に設定する代わりに、一つのオブジェクトで管理できます。

```
@GetMapping("/hello")
public ModelAndView hello() {

    ModelAndView mav = new ModelAndView();

    mav.addObject("nickname", "アンコロ");
    mav.setViewName("hello");

    return mav;
}
```

主なメソッドは以下のとおりです。

| メソッド | 役割 |
| --- | --- |
| addObject() | Viewに渡すデータを登録する |
| setViewName() | 表示するViewの名前を設定する |

Modelを引数に受け取る方法とModelAndViewを返す方法は、どちらもSpring MVCで利用できます。

## 5. Thymeleafの主な機能
Thymeleafでは、 `th:` から始まる属性などを使用して、HTMLに動的な処理を組み込めます。

| 機能 | 内容 | 主な記述 |
| --- | --- | --- |
| 直接文字を埋め込む | HTMLに固定の文字を設定する | `th:text` |
| インライン処理 | HTMLの本文内で変数などを参照する | `[[${name}]]` |
| 値結合 | 複数の文字列や値を結合する | `th:text、+` |
| ローカル変数 | HTMLの特定の範囲で使用する変数を定義する | `th:text` |
| 比較と等価 | 値の大小や一致を判定する | `==、!=、>` |
| 条件演算子 | 条件によって表示する値を切り替える | `条件 ? A : B` |
| 条件分岐 | 条件に応じて表示・非表示を切り替える | `th:if` 、 `th:unless` |
| switch | 複数の条件に応じて表示を切り替える | `th:switch` 、 `th:case` |
| 参照 | URLやCSSなどのリソースを参照する | `th:href` 、 `th:src` |
| 繰り返し | リストなどのデータを繰り返し表示する | `th:each` |
| ユーティリティオブジェクト | 日付や文字列などを便利に操作する | `#dates`、`#strings` |

### 主な機能の具体例
① 直接文字を埋め込む

```
<p th:text="'こんにちは'">初期表示</p>
```

指定した文字列を画面に表示します。

② インライン処理

```
<p>こんにちは、[[${nickname}]]さん</p>
```

HTMLの文章内にModelから受け取った値を埋め込めます。

③ 値結合

```
<p th:text="'こんにちは、' + ${nickname} + 'さん'"></p>
```

文字列と変数の値を結合して表示します。

④ ローカル変数

```
<div th:with="userName=${nickname}">
    <p th:text="${userName}"></p>
</div>
```

`th:with` を使用して、指定した範囲で利用できる変数を定義します。

⑤ 比較と等価・条件演算子

```
<p th:text="${age >= 20}"></p>

<p th:text="${age >= 20 ? '成人' : '未成年'}"></p>
```

値の比較や条件による表示内容の切り替えができます。

⑥ 条件分岐

```
<p th:if="${age >= 20}">成人です</p>
<p th:unless="${age >= 20}">未成年です</p>
```

条件に応じてHTML要素の表示を制御します。

⑦ switch

```
<div th:switch="${role}">
    <p th:case="'admin'">管理者</p>
    <p th:case="'user'">一般ユーザー</p>
    <p th:case="*">その他</p>
</div>
```

複数の条件に応じて表示内容を切り替えます。

⑧ 参照

```
<a th:href="@{/hello}">Helloページへ</a>
```

URLなどをThymeleafの式で指定できます。

⑨ 繰り返し

```
<ul>
    <li th:each="item : ${items}"
        th:text="${item}">
    </li>
</ul>
```

Modelから受け取ったリストの内容を繰り返し表示できます。

⑩ ユーティリティオブジェクト

```
<p th:text="${#strings.toUpperCase(nickname)}"></p>
```

文字列を大文字に変換する例です。

ユーティリティオブジェクトを利用すると、日付の書式変更や文字列操作などをHTML側で簡潔に記述できます。

## 6. HTMLファイルの部品化・ベースレイアウト

Thymeleafでは、複数のHTMLファイルで共通して使用する部分を部品化できます。

例えば、Webサイトのヘッダーやフッター、ナビゲーションなどです。
HTMLファイルの部品化
`th:fragment` を使用すると、HTMLの一部分を部品として定義できます。

```
<header th:fragment="header">
    <h1>サンプルサイト</h1>
</header>
```

別のHTMLファイルからは、th:replace などを使用して読み込めます。

```
<div th:replace="~{common :: header}"></div>
```

これにより、同じヘッダーを複数の画面で再利用できます。

### ベースレイアウト
ベースレイアウトとは、複数のページで共通する基本的な画面構成を用意し、各ページで共通部分を再利用する考え方です。

例えば、以下のような構成です。
- ヘッダー
- ナビゲーションメニュー
- メインコンテンツ
- フッター
各画面で共通部分を毎回作成する必要がなくなり、デザイン変更時も共通部分を修正するだけで対応できます。

## 7. ControllerとViewの連携
今回の学習内容をまとめると、Spring MVCとThymeleafは以下のように連携します。

`
Spring MVC × Thymeleaf
`

① ブラウザ

URLにアクセス

② Controller

リクエスト受付・Modelへのデータ登録

③ Model

addAttributeでデータを保持

④ View（Thymeleaf）

Modelの値をHTMLに反映

⑤ ブラウザ

生成されたHTMLを画面に表示


このように、Controllerがデータを準備し、Modelを通じてViewに渡すことで、Thymeleafが動的なHTMLを生成します。
