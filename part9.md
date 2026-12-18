## 1. O/Rマッパーとは

O/Rマッパー（Object-Relational Mapper）とは、Javaなどのオブジェクト指向言語で扱うオブジェクトと、データベースのテーブルやレコードを対応付ける仕組みです。

通常、Javaのプログラムからデータベースを操作する場合、SQLを実行して取得したデータをJavaのオブジェクトに変換する必要があります。

O/Rマッパーを利用すると、この対応付けを効率的に行えます。

例えば、データベースに次のようなユーザーテーブルがあるとします。

| id | name | age |
| --- | --- | --- |
| 1 | 山田 | 25 |
| 2 | 佐藤 | 30 |

このデータをJavaでは、次のようなオブジェクトとして扱えます。

```
public class User {
    private Integer id;
    private String name;
    private Integer age;

    // getter・setter
}
```

データベースの1レコードをJavaの1オブジェクトに対応させるイメージです。

## 2. MyBatisとは
MyBatisとは、Javaで利用できるSQLマッピングフレームワークです。

O/Rマッパーの一種であり、SQLとJavaのオブジェクトを対応付けて、データベース操作を行います。

MyBatisの特徴は、SQLを開発者が直接記述できることです。

例えば、検索処理であればSQLを自分で記述し、その実行結果をJavaのオブジェクトに変換できます。
MyBatisの主な特徴
- SQLを自分で記述できる
- JavaのオブジェクトとSQLの実行結果を対応付けられる
- アノテーションまたはMapper XMLファイルでSQLを定義できる
- CRUD処理を実装できる
MyBatisの使用方法
MyBatisでは、主に2つの方法でSQLを定義します。

① アノテーションを使用する方法

MapperインタフェースにSQLを直接記述します。
```
@Mapper
public interface UserMapper {

    @Select("SELECT * FROM users WHERE id = #{id}")
    User findById(Integer id);
}
```

@Selectを使用してSQLを定義しています。

② Mapperファイルを使用する方法

SQLをJavaのインタフェースとは別のXMLファイルに記述します。
```
<select id="findById" resultType="User">
    SELECT *
    FROM users
    WHERE id = #{id}
</select>
```

SQLをXMLファイルに分離できるため、複雑なSQLやSQLの管理が多いシステムで利用しやすい方法です。

## 3. MyBatisを使ってみる
実際にMyBatisを使用する場合、データベースやアプリケーションの設定を行います。

### application.propertiesとは
application.propertiesは、Spring Bootのアプリケーション設定を記述するファイルです。

データベースの接続情報やMyBatisの設定などを記述できます。

例えば、H2データベースを使用する場合は、次のような設定を行います。
```
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

spring.h2.console.enabled=true
```

この設定によって、H2データベースへの接続やH2コンソールの利用を有効にできます。

### schema.sqlとdata.sql

Spring Bootでは、SQLファイルを利用してデータベースの初期化を行えます。

| ファイル | 役割 | 主なSQL |
| --- | --- | --- |
| schema.sql | テーブルなどの構造を作成する | CREATE TABLE |
| data.sql | テーブルに初期データを登録する | INSERT |

例えば、schema.sqlではテーブルを作成します。

```
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    age INT
);
```

data.sqlでは初期データを登録します。

```
INSERT INTO users (id, name, age)
VALUES (1, '山田', 25);
```

このように、テーブルの構造とデータの登録を別々に管理できます。

### H2コンソールとは

H2コンソールとは、H2データベースの内容をブラウザから確認・操作できる管理画面です。

テーブルの構造や登録されているデータを確認したり、SQLを直接実行したりできます。

開発中にデータベースの状態を確認する際に便利です。

## 4. エンティティの作成
エンティティとは、データベースのテーブルやレコードに対応するJavaのクラスです。

例えば、usersテーブルに対応するUserクラスを作成します。
```
public class User {
    private Integer id;
    private String name;
    private Integer age;

    // getter・setter
}
```

MyBatisでは、このようなクラスをSQLの検索結果と対応付けて利用します。

## 5. MyBatis拡張機能とMapperファイル
MyBatisには、SQLとJavaのオブジェクトの対応付けを柔軟に行うための機能があります。

その一つがresultMapです。

### resultMapとは
resultMapとは、SQLの検索結果とJavaのオブジェクトの各フィールドを対応付けるための設定です。

例えば、データベースのカラム名とJavaのフィールド名が異なる場合にも、明示的に対応関係を指定できます。
```
<resultMap id="userResultMap" type="User">
    <id property="id" column="user_id"/>
    <result property="name" column="user_name"/>
    <result property="age" column="user_age"/>
</resultMap>
```

- id：主キーに対応する項目
- property：Java側のフィールド名
- column：データベース側のカラム名
この設定を利用すると、SQLの検索結果をUserオブジェクトに変換できます。

### Mapperファイルの作成
Mapperファイルは、SQLを定義するXMLファイルです。

例えば、UserMapper.xmlを作成し、検索処理を記述します。
```
<mapper namespace="com.example.mapper.UserMapper">

    <select id="findAll" resultType="User">
        SELECT * FROM users
    </select>

    <select id="findById" resultType="User">
        SELECT * FROM users WHERE id = #{id}
    </select>

</mapper>
```

namespaceには対応するMapperインタフェースの完全修飾クラス名を指定します。

idには、Mapperインタフェース側のメソッド名を指定します。

## 6. CRUDとは
CRUDとは、データベース操作の基本となる4つの処理の頭文字を取った言葉です。

|  |  |
| --- | --- |
| CREATE | 登録 |
| INSERT | データを追加する |
| READ | 検索・参照 |
| SELECT | データを取得する |
| UPDATE | 登録済みのデータを更新する |
| DELETE | データを削除する |

MyBatisでは、これらのSQLをMapperファイルなどに定義して実行します。

例えば、次のようなSQLを使用します。
```
<insert id="insert">
    INSERT INTO users (id, name, age)
    VALUES (#{id}, #{name}, #{age})
</insert>

<select id="findAll" resultType="User">
    SELECT * FROM users
</select>

<update id="update">
    UPDATE users
    SET name = #{name}, age = #{age}
    WHERE id = #{id}
</update>

<delete id="delete">
    DELETE FROM users
    WHERE id = #{id}
</delete>
```

## 7. コントローラとビューの作成
MyBatisを使ったWebアプリケーションでは、コントローラからMapperを呼び出し、データベースの情報を取得してビューに渡します。

基本的な処理の流れは以下のとおりです。
```
ビュー（Thymeleaf）
⬇
ユーザーが画面を操作する
⬇
コントローラ
⬇
リクエストを受け取りMapperを呼び出す
⬇
Mapper
⬇
SQLを実行する
⬇
データベース
⬇
データを検索・登録・更新・削除する
```

取得したデータはMapper → コントローラ → ビューの順に渡されます。

### コントローラの作成
コントローラではMapperを呼び出し、取得したデータをModelに格納します。
```
@Controller
public class UserController {

    @Autowired
    private UserMapper userMapper;

    @GetMapping("/users")
    public String users(Model model) {

        List<User> users = userMapper.findAll();

        model.addAttribute("users", users);

        return "users";
    }
}
```

### ビューの作成
Thymeleafでは、`th:each`を使用して取得したユーザー情報を繰り返し表示できます。
```
<table>
    <tr>
        <th>ID</th>
        <th>名前</th>
        <th>年齢</th>
    </tr>

    <tr th:each="user : ${users}">
        <td th:text="${user.id}"></td>
        <td th:text="${user.name}"></td>
        <td th:text="${user.age}"></td>
    </tr>
</table>
```

このように、Mapperで取得したデータをコントローラ経由でビューに渡すことで、データベースの内容を画面に表示できます。

## 8. テーブル構成の変更とエンティティの追加
今回の学習では、テーブル構成の変更に合わせて、エンティティ・Mapperファイル・SQL・ビューを修正する内容も含まれています。

例えば、usersテーブルにメールアドレスのカラムを追加する場合、関連する複数の箇所を変更する必要があります。

| 対象 | 修正内容 |
| --- | --- |
| テーブル構成 | emailカラムを追加 |
| エンティティ | emailフィールドを追加 |
| Mapperファイル | 検索結果や登録・更新SQLを修正 |
| SQL | SELECT、INSERT、UPDATEなどを修正 |
| ビュー | メールアドレスの表示欄を追加 |

このように、データベースの構造を変更した場合は、Java側のクラスやSQL、画面表示にも変更が必要になることを理解しておくことが重要です。
