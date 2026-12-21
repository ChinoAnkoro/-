## 1. バリデーション機能とは
バリデーションとは、画面から送信された入力値が、あらかじめ定められた条件を満たしているか確認する機能です。

例えば、会員登録画面では次のようなチェックを行います。
- 名前が入力されているか
- メールアドレスの形式が正しいか
- 年齢が指定された範囲内か
- パスワードと確認用パスワードが一致しているか
入力内容に問題がある場合は、エラーメッセージを表示して、正しい値を入力するように促します。

## 2. バリデータとは
バリデータとは、入力値が条件を満たしているか検証する仕組みや処理のことです。

Springでは、主にアノテーションを利用する方法と、Validatorインタフェースを実装する方法があります。

### 単項目チェック
単項目チェックとは、1つの入力項目だけを対象に検証する方法です。

例えば、名前が未入力でないか、年齢が指定範囲内かなどを確認します。

代表的なアノテーションは以下のとおりです。

| アノテーション | 検証内容 |
| --- | --- |
| @NotNull | nullでないこと |
| @NotEmpty | nullまたは空文字でないこと |
| @NotBlank | null、空文字、空白文字だけではないこと |
| @Size | 文字数や要素数が指定範囲内であること |
| @Min | 指定した最小値以上であること |
| @Max | 指定した最大値以下であること |
| @Email | メールアドレスの形式であること |

特に、nullチェックに関するアノテーションには違いがあります。
- @NotNull：nullでなければよい。空文字や空白文字は許可される。
- @NotEmpty：nullと空文字は許可されない。空白文字だけの入力は許可される。
- @NotBlank：null、空文字、空白文字だけの入力を許可しない。

#### nullチェックの違い

| 入力値 | @NotNull | @NotEmpty | @NotBlank |
| --- | --- | --- | --- |
| null | NG | NG | NG |
| """""" | OK | NG | NG |
| """   """ | OK | OK | NG |
| """山田""" | OK | OK | OK |

#### 相関項目チェック

相関項目チェックとは、複数の入力項目を組み合わせて検証する方法です。

例えば、会員登録画面で次のようなチェックを行います。
- パスワードと確認用パスワードが一致しているか
- 開始日が終了日より前になっているか
- 郵便番号と住所の組み合わせが正しいか
単項目チェックでは1つの項目だけを検証しますが、相関項目チェックでは複数の項目間の関係を検証します。

## 3. 単項目チェックを使用したプログラム例
Spring MVCでは、Formクラスにバリデーション用のアノテーションを設定します。

① Formクラス

```
public class UserForm {

    @NotBlank(message = "名前を入力してください")
    private String name;

    @Min(value = 18, message = "18歳以上を入力してください")
    private Integer age;

    // getter・setter
}
```

この例では、名前が未入力でないことと、年齢が18以上であることを検証します。

② コントローラクラス

```
@PostMapping("/register")
public String register(
        @Validated UserForm form,
        BindingResult result) {

    if (result.hasErrors()) {
        return "register";
    }

    return "result";
}
```

- @Validated：Formクラスに設定されたバリデーションを実行する。
- BindingResult：バリデーションの結果やエラー情報を保持する。
- hasErrors()：エラーが存在するか確認する。
バリデーションエラーがある場合は入力画面に戻し、問題がなければ結果画面へ進みます。

③ ビューの作成

Thymeleafでは、th:errorsを使用してエラーメッセージを表示できます。

```
<form th:action="@{/register}"
      th:object="${userForm}"
      method="post">

    <input type="text" th:field="*{name}">
    <p th:errors="*{name}"></p>

    <input type="number" th:field="*{age}">
    <p th:errors="*{age}"></p>

    <button type="submit">登録</button>
</form>
```

## 4. 相関項目チェックを使用したプログラム例

相関項目チェックでは、複数の項目を比較する必要があります。

例えば、パスワードと確認用パスワードが一致しているか確認する場合です。

Formクラスに独自のチェック処理を用意する方法や、独自のバリデーションアノテーションを作成する方法などがあります。

今回の学習内容では、複数項目をまとめて検証するという考え方が重要です。

## 5. Validatorインタフェースを実装する方法
アノテーションだけでは対応しにくい複雑なチェックを行う場合、SpringのValidatorインタフェースを実装する方法があります。

Validatorインタフェースには、主に次の2つのメソッドがあります。

| メソッド | 役割 |
| --- | --- |
| supports() | どのクラスを検証対象にするか判定する |
| validate() | 実際の入力値を検証する |

例えば、パスワードと確認用パスワードの一致を検証する場合は、次のようなイメージです。

```
public class UserValidator implements Validator {

    @Override
    public boolean supports(Class<?> clazz) {
        return UserForm.class.isAssignableFrom(clazz);
    }

    @Override
    public void validate(Object target, Errors errors) {

        UserForm form = (UserForm) target;

        if (!Objects.equals(
                form.getPassword(),
                form.getConfirmPassword())) {

            errors.rejectValue(
                "confirmPassword",
                "password.mismatch",
                "パスワードが一致しません");
        }
    }
}
```

supports()で検証対象のFormクラスを判定し、validate()で実際のチェックを行います。

このように、独自の検証処理を実装することで、アノテーションだけでは表現しにくい条件にも対応できます。
