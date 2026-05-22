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

## 4. 並行データフェッチ ― データ取得を同時に走らせる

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




