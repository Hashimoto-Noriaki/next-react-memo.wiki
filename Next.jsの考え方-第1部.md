# 3. Request Memoization ― 重複リクエストを自動でまとめる

コロケーションで「各コンポーネントが自分でデータを取得する」と説明しましたが、「同じAPIを複数のコンポーネントが叩いたら、その分だけHTTP通信が発生するのでは？」と気になりますよね。

そこで登場するのが **Request Memoization** です。

### 仕組み

Next.jsは同一リクエスト内で**同じURL・同じオプション**のfetchが複数回呼ばれた場合、自動的に1回にまとめてくれます。`ArticleHeader`と`ArticleDetail`が同じ`fetchArticle()`を呼んでも、実際のHTTP通信は1回だけです。

### 注意点

ポイントは「**同じURL・同じオプション**」という条件です。オプションが1つでも違えば別リクエストとして扱われます。

```tsx
// これは同一リクエストとみなされる（1回だけ通信）
fetch("https://example.com/api/articles/1")
fetch("https://example.com/api/articles/1")

// これは別リクエスト（2回通信が発生）
fetch("https://example.com/api/articles/1")
fetch("https://example.com/api/articles/1", { headers: { "X-Custom": "value" } })
```

### データフェッチ層として分離する

オプションの指定ミスを防ぐため、複数コンポーネントで使うfetchは**関数としてまとめて分離**しておくのがベストプラクティスです。

```ts
import "server-only"; // クライアントで誤って使われるのを防ぐ

export async function fetchArticle(id: string) {
  const res = await fetch(`https://example.com/api/articles/${id}`);
  return res.json();
}
```

`server-only`を冒頭につけておくと、クライアントコンポーネントから誤ってimportしたときにビルドエラーになります。うっかりミスを防ぐ安全装置です。

### ファイルの置き場所

```
app/
└─ articles/
    ├─ page.tsx
    ├─ fetcher.ts          # ファイルが少ない場合
    └─ _lib/
        └─ fetcher.ts      # ファイルが多い場合
```

チームでルールを決めておけばどちらでもOKです。

# 4. 並行データフェッチ ― データ取得を同時に走らせる

データ間に依存関係がない場合、フェッチを並行化することでパフォーマンスが大きく改善します。
やり方は3つあります。

---

### パターン1: コンポーネントを分割する（一番おすすめ）

兄弟コンポーネントとして並べると、それぞれのデータフェッチが並行で走ります。

```tsx
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;

  return (
    <>
      <ArticleBody articleId={id} />
      <Comments articleId={id} />
    </>
  );
}

async function ArticleBody({ articleId }: { articleId: string }) {
  const res = await fetch(`https://example.com/api/articles/${articleId}`);
  // ...
}

async function Comments({ articleId }: { articleId: string }) {
  const res = await fetch(`https://example.com/api/articles/${articleId}/comments`);
  // ...
}
```

`<ArticleBody>`と`<Comments>`は兄弟コンポーネントなので、データフェッチが並行に実行されます。

---

### パターン2: Promise.all() を使う

コンポーネントを分割できない場合は`Promise.all()`で並行実行できます。

```tsx
async function Page({ id }: { id: string }) {
  const [article, comments] = await Promise.all([
    fetch(`https://example.com/api/articles/${id}`).then((res) => res.json()),
    fetch(`https://example.com/api/articles/${id}/comments`).then((res) => res.json()),
  ]);

  // ...
}
```

---

### パターン3: preloadパターン

親子関係にせざるを得ない構造でウォーターフォールが発生する場合、
Request Memoizationを活用したpreloadパターンで並行化できます。

```ts
// fetcher.ts
import "server-only";

export const preloadCurrentUser = () => {
  void getCurrentUser(); // awaitしないことがポイント
};

export async function getCurrentUser() {
  const res = await fetch("https://example.com/api/user/me");
  return res.json();
}
```

```tsx
// page.tsx
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;

  // 子孫コンポーネントで使うデータを先に取得開始しておく
  preloadCurrentUser();

  return (
    <>
      <ArticleDetail articleId={id} />
      <Comments articleId={id} />
    </>
  );
}
```

親コンポーネントで`preload`しておくことで、子コンポーネントのレンダリングと並行してデータ取得が走ります。

> ⚠️ preloadしたデータが不要になっても関数呼び出しが残ると、無駄なリクエストが発生します。使わなくなったら削除を忘れずに。

---

### 注意点

コンポーネントを細かく分割していくと、N+1問題が発生することがあります。
この点は次の章（N+1とDataLoader）で詳しく扱います。

## 5. N+1とDataLoader ― まとめて取得して解決する

コンポーネントを細かく分割してコロケーションを徹底すると、N+1データフェッチが発生しやすくなります。

---

### N+1とは

例えば記事一覧を表示する際、各記事の著者情報を子コンポーネントで個別に取得すると…

```tsx
export default async function Page() {
  const { articles } = await getArticles(); // 1回

  return (
    <ul>
      {articles.map((article) => (
        <li key={article.id}>
          <ArticleItem article={article} />
        </li>
      ))}
    </ul>
  );
}

async function ArticleItem({ article }: { article: Article }) {
  const user = await getUser(article.userId); // N回発生！

  return (
    <>
      <h3>{article.title}</h3>
      <p>著者: {user?.username}</p>
    </>
  );
}
```

記事が10件あれば、`getArticles()`1回 + `getUser()`10回 = 合計11回のリクエストが発生します。これがN+1問題です。

```
GET /api/articles
GET /api/users/1
GET /api/users/2
GET /api/users/3
...
```

---

### DataLoaderで解決する

DataLoaderはリクエストをバッチ処理してくれるライブラリです。
バックエンドAPIが複数IDをまとめて受け取れる設計になっていることが前提です。

```ts
// fetcher.ts
import DataLoader from "dataloader";
import * as React from "react";

// React.cache()でリクエスト単位のインスタンスを生成
const getUserLoader = React.cache(
  () => new DataLoader((keys: readonly number[]) => batchGetUser(keys))
);

export async function getUser(id: number) {
  return getUserLoader().load(id);
}

async function batchGetUser(keys: readonly number[]) {
  // 複数IDをまとめて1回のリクエストで取得
  const params = keys.map((id) => `id=${id}`).join("&");
  const res = await fetch(`https://example.com/api/users?${params}`);
  const { users } = await res.json();
  return users;
}
```

これで`getUser()`のインターフェースはそのままに、内部では1回のリクエストにまとめられます。

```
GET /api/articles
GET /api/users?id=1&id=2&id=3...  // まとめて1回！
```

> ⚠️ `React.cache()`でインスタンスをリクエスト単位に生成するのがポイントです。インスタンスを共有するとユーザー間でデータが混ざる恐れがあります。

---

### DataLoaderが難しい場合はEager Loadingも検討

バックエンドの制約などでDataLoaderが使えない場合は、最初の1回のリクエストで関連情報を全て取得する**Eager Loading**パターンも選択肢です。ただし詰め込みすぎるとGod APIになるので注意が必要です。


