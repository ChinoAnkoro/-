## 1. リクエストパラメータとは
リクエストパラメータとは、ブラウザからWebアプリケーションに送信される値のことです。

例えば、検索画面でユーザーがキーワードを入力して検索ボタンを押すと、入力されたキーワードがリクエストに含まれてサーバーへ送信されます。

Webアプリケーション側では、コントローラがリクエストパラメータを受け取り、その値を使って検索などの処理を実行します。

## 2. GETとPOSTの違い
リクエストパラメータの格納方法は、HTTPメソッドによって異なります。

| 項目 | GET | POST |
| --- | --- | --- |
| 格納場所 | URL（リクエストライン） | リクエストボディ |
| 特徴 | URLにパラメータが表示される | URLには通常表示されない |
| 主な用途 | 検索、データ取得 | 登録、更新など |
| 注意点 | URLの長さに制限がある | POSTでも暗号化されるわけではない |

HTTPリクエストは、主に以下の要素で構成されています。
- リクエストライン：HTTPメソッド、URL、HTTPバージョンなどを含む部分
- リクエストヘッダ：ブラウザや送信データに関する情報を含む部分
- リクエストボディ：POSTなどで送信するデータを格納する部分
GETでは、例えば ```?name=山田``` のようにURLにパラメータが付与されます。一方、POSTではリクエストボディにデータを格納して送信します。

## 3. @RequestParamによる値の受け取り
Spring MVCでは、@RequestParamを使用することで、リクエストパラメータをコントローラのメソッドで受け取れます。

例えば、検索画面から送信された名前を受け取る場合は、次のようになります。

```
@GetMapping("/search")
public String search(@RequestParam String name, Model model) {
    model.addAttribute("name", name);
    return "result";
}
```

```@RequestParam```を付けることで、URLなどに含まれる ```name``` というパラメータの値を受け取れます。

複数のパラメータを受け取る場合も、同じように指定できます。

```
@GetMapping("/search")
public String search(
    @RequestParam String name,
    @RequestParam int age,
    Model model) {

    model.addAttribute("name", name);
    model.addAttribute("age", age);
    return "result";
}
```

このように、複数の値を個別に受け取ることができます。

## 4. Formクラスとは
Formクラスとは、画面から送信された入力値をまとめて管理するためのクラスです。

複数の入力項目がある場合、すべての値をコントローラの引数に個別に指定すると、コードが長くなります。

そこでFormクラスを利用すると、複数の入力値を1つのオブジェクトとして扱えます。

例えば、名前と年齢を管理する場合は、次のようなクラスを作成します。
```
public class UserForm {
    private String name;
    private int age;

    // getter・setter
}
```

コントローラでは、Formクラスを引数として受け取ります。
```
@PostMapping("/register")
public String register(UserForm form, Model model) {
    model.addAttribute("name", form.getName());
    model.addAttribute("age", form.getAge());
    return "result";
}
```

Formクラスを使用することで、入力項目が増えた場合も値をまとめて管理できます。

## 5. URLに埋め込まれた値を受け取る
URLの一部に埋め込まれた値を受け取る場合は、@PathVariableを使用します。

例えば、次のようなURLがあるとします。
```
/user/100
```

この場合、100の部分をユーザーIDとして受け取れます。
```
@GetMapping("/user/{id}")
public String user(@PathVariable int id, Model model) {
    model.addAttribute("id", id);
    return "user";
}
```

@RequestParamと@PathVariableの違いは、値が埋め込まれている場所です。

| アノテーション | 受け取る値 | URLの例 |
| --- | --- | --- |
| @RequestParam | クエリパラメータ | /search?name=taro |
@PathVariable	URLのパス部分	/user/100
