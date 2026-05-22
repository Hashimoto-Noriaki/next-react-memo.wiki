## 3. Request Memoization ― 重複リクエストを自動でまとめる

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

