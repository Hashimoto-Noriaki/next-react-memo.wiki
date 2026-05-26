<html><head></head><body><h2>第2部 コンポーネント設計</h2>
<h3>Chapter 11. クライアントとサーバーのバンドル境界</h3>
<hr>
<h3>要約</h3>
<ul>
<li><code>"use client"</code>や<code>"use server"</code>は<strong>実行環境を示すものではなく、バンドル境界を宣言するもの</strong></li>
<li>Server Bundleでのみ使うモジュールは<code>server-only</code>で保護する</li>
</ul>
<hr>
<h3>"use client" と "use server" の本当の役割</h3>
<p>RSCではバンドルが2つに分かれています。</p>
<ul>
<li><strong>Server Bundle</strong>：Server Components、Server Functions</li>
<li><strong>Client Bundle</strong>：Client Components</li>
</ul>
<p>これら2つの世界をつなぐ「ドア」が<code>"use client"</code>と<code>"use server"</code>です。</p>

ディレクティブ | 役割 | 方向
-- | -- | --
"use client" | Client Boundary（サーバー→クライアント） | Server ComponentsからClient Componentsを公開
"use server" | Server Boundary（クライアント→サーバー） | Client ComponentsからServer Functionsを公開


<hr>
<h3>よくある誤解</h3>
<p><strong>Q. Server Componentsには<code>"use server"</code>を付ける？</strong>
→ <strong>No</strong>。<code>"use server"</code>はServer Functionsのためのもの。Server Componentsはデフォルトなので何も書かなくていい。</p>
<p><strong>Q. Client Componentsの中にServer Componentsを含めるには？</strong>
→ <code>import</code>はできない。ただし<code>children</code>として渡すことは可能（Compositionパターン）。</p>
<hr>
<h3>モジュールの依存関係とバンドル境界</h3>
<pre><code>page.tsx                          # Server Bundle
├── user-fetcher.ts               # Server Bundle
└── user-profile-form.tsx         # "use client" → Client Boundary
    ├── submit-button.tsx         # "use client"なしでもClient Bundleに含まれる
    └── update-profile-action.ts  # "use server" → Server Boundary
</code></pre>
<p><code>"use client"</code>を含むファイルからimportされたモジュールは、<code>"use client"</code>を持っていなくてもClient Bundleに含まれます。</p>
<hr>
<h3>注意点</h3>
<p><strong><code>"use server"</code>のファイル単位宣言に注意</strong>
ファイル先頭に<code>"use server"</code>を書くと、そのファイルの<code>export</code>された関数がすべてServer Functionsとして公開されます。意図せずエンドポイントが増えないよう注意しましょう。</p>
<p><strong><code>server-only</code>で保護する</strong>
Server Bundleでのみ使うモジュールには<code>server-only</code>を付けておくと、Client Bundle内でimportされた際にビルドエラーになります。</p>
<pre><code class="language-ts">import "server-only";

export async function fetchArticle(id: string) {
  // ...
}
</code></pre>
<p>逆にClient Bundleでのみ使うモジュールは<code>client-only</code>で保護できます。</p></body></html>

## Chapter 12. Client Componentsのユースケース

---

### 要約

Client Componentsを使うべき場面は主に3つです。

1. クライアントサイド処理
2. サードパーティコンポーネント
3. RSC Payload転送量の削減

---

### 1. クライアントサイド処理

イベントハンドラ・hooks・ブラウザAPIを使う場合は素直にClient Componentsにします。

```tsx
"use client";

import { useState } from "react";

export default function LikeButton() {
  const [liked, setLiked] = useState(false);

  return (
    <button onClick={() => setLiked(!liked)}>
      {liked ? "❤️ いいね済み" : "🤍 いいね"}
    </button>
  );
}
```

---

### 2. サードパーティコンポーネント

RSC未対応のライブラリは、ラッパーを作って`"use client"`を明示します。

```tsx
// app/_components/accordion.tsx
"use client";

import { Accordion } from "third-party-library";

export default Accordion;
```

---

### 3. RSC Payload転送量の削減

Server ComponentsはレンダリングのたびにRSC Payloadが転送されます。Tailwindクラスが大量についたコンポーネントなど、出力するReactElementが大きい場合は転送コストが高くなります。

その場合、**データ取得はServer Components・表示はClient Components**に分離することで転送量を削減できます。

```tsx
// Server Component（データ取得のみ）
export async function Article() {
  const article = await fetchArticle();
  return <ArticlePresentation article={article} />;
}

// Client Component（表示のみ）
"use client";

export function ArticlePresentation({ article }: { article: Article }) {
  return (
    <div className="... /* 大量のtailwindクラス */">
      <h1>{article.title}</h1>
      <p>{article.body}</p>
    </div>
  );
}
```

Client ComponentsのJavaScriptは初回1回しかロードされませんが、Server Componentsはページ遷移のたびにRSC Payloadが転送されます。繰り返しレンダリングされるコンポーネントほど効果が大きいです。

---

### 注意点

**Client Boundaryは必要最小限に**
上位のコンポーネントに`"use client"`を書くと、その下のコンポーネントが全部Client Bundleに入ってしまいます。Server Componentsのメリットを活かすために、Client Boundaryはできるだけ末端に置きましょう。→ 次章のCompositionパターンで詳しく解説。

**Server→ClientのPropsはserialize可能なものだけ**
Server ComponentsからClient ComponentsへはReactがserialize可能な値しか渡せません。関数やクラスインスタンスなどは渡せないので注意。


## Chapter 13. Compositionパターン

---

### 要約

Client Componentsは末端に置くか、Compositionパターンで分離する。
Server Components中心の設計を崩さないようにする。

---

### 2つの制約を押さえる

**① Client BundleはServer Componentsをimportできない**

```tsx
"use client";
import { UserInfo } from "./user-info"; // ❌ Server ComponentsをimportできないServer Components
```

**② "use client"より下は全部Client Bundle**

`"use client"`を書いたファイルからimportされるモジュールは、すべて暗黙的にClient Bundleに入ります。

---

### 解決策1: Client Componentsをツリーの末端に置く

一番シンプルな方法。`"use client"`をできるだけ下層に限定する。

```tsx
// header.tsx（Server Components）
import { SearchBar } from "./search-bar"; // SearchBarだけClient Components

export function Header() {
  return (
    <header>
      <h1>My Blog</h1>
      <SearchBar /> {/* ここだけClient */}
    </header>
  );
}
```

---

### 解決策2: Compositionパターン

どうしても上位をClient Componentsにしたい場合は、`children`としてServer Componentsを渡す。

```tsx
// side-menu.tsx（Client Components）
"use client";

export function SideMenu({ children }: { children: React.ReactNode }) {
  const [open, setOpen] = useState(false);

  return (
    <>
      {children} {/* ここにServer Componentsを渡せる */}
      <button onClick={() => setOpen(!open)}>メニュー</button>
    </>
  );
}
```

```tsx
// page.tsx（Server Components）
import { UserInfo } from "./user-info";   // Server Components
import { SideMenu } from "./side-menu";   // Client Components

export function Page() {
  return (
    <SideMenu>
      <UserInfo /> {/* Server ComponentsをClient Componentsのchildrenに渡す */}
    </SideMenu>
  );
}
```

モジュールツリーではimportできないが、コンポーネントツリーとしては`children`経由で渡せる。これがCompositionパターンの核心です。

---

### 注意点

後から「やっぱりCompositionパターンにしよう」とすると、設計の大幅な変更が必要になります。最初からServer Components中心で設計しておくことが重要です。→ 次章でUIをツリーに分解する設計手順を解説。

## Chapter 14. UIをツリーに分解する

---

### 要約

ページの実装はトップダウンで。UIをツリーに分解してからコンポーネントを実装することで、コロケーションとCompositionパターンを最初から適用できる。

---

### 実装の流れ

1. **設計**: UIをツリーに分解する
2. **仮実装**: コンポーネントのツリーを仮実装
3. **実装**: 各コンポーネントの詳細実装
   - a. Server Componentsを実装
   - b. Client Componentsを実装

ボトムアップ（細かいコンポーネントから積み上げる）だと手戻りが多くなりやすいので、トップダウンで進めるのがポイントです。

---

### 実装例：ブログ記事ページ

**画面の構成要素**
- ブログ記事情報（PostAPI）
- 著者情報（UserAPI）
- コメント一覧（CommentsAPI）

**Step 1: UIをツリーに分解する**

どのコンポーネントがどのAPIに依存するかを整理する。

```
Page
├── PostContainer（PostAPI）
│   └── UserProfileContainer（UserAPI）
└── CommentsContainer（CommentsAPI）
```

**Step 2: コンポーネントのツリーを仮実装**

データフェッチするコンポーネントは`{Name}Container`という命名で仮実装する。

```tsx
// /posts/[postId]/page.tsx
export default async function Page(props: {
  params: Promise<{ postId: string }>;
}) {
  const { postId } = await props.params;

  return (
    <div>
      <PostContainer postId={postId}>
        <UserProfileContainer postId={postId} />
      </PostContainer>
      <CommentsContainer postId={postId} />
    </div>
  );
}
```

**Step 3: 各コンポーネントの詳細実装**

仮実装したContainerを順番に実装していく。

---

### 注意点

- 最初のツリー構造に固執しなくていい。実装しながら見直すのも重要。
- 末端でデータフェッチを行うほどN+1リスクが上がる。Request MemoizationやDataLoaderを活用する。

## Chapter 14. UIをツリーに分解する

---

### 要約

ページの実装はトップダウンで。UIをツリーに分解してからコンポーネントを実装することで、コロケーションとCompositionパターンを最初から適用できる。

---

### 実装の流れ

1. **設計**: UIをツリーに分解する
2. **仮実装**: コンポーネントのツリーを仮実装
3. **実装**: 各コンポーネントの詳細実装
   - a. Server Componentsを実装
   - b. Client Componentsを実装

ボトムアップ（細かいコンポーネントから積み上げる）だと手戻りが多くなりやすいので、トップダウンで進めるのがポイントです。

---

### 実装例：ブログ記事ページ

**画面の構成要素**
- ブログ記事情報（PostAPI）
- 著者情報（UserAPI）
- コメント一覧（CommentsAPI）

**Step 1: UIをツリーに分解する**

どのコンポーネントがどのAPIに依存するかを整理する。

```
Page
├── PostContainer（PostAPI）
│   └── UserProfileContainer（UserAPI）
└── CommentsContainer（CommentsAPI）
```

**Step 2: コンポーネントのツリーを仮実装**

データフェッチするコンポーネントは`{Name}Container`という命名で仮実装する。

```tsx
// /posts/[postId]/page.tsx
export default async function Page(props: {
  params: Promise<{ postId: string }>;
}) {
  const { postId } = await props.params;

  return (
    <div>
      <PostContainer postId={postId}>
        <UserProfileContainer postId={postId} />
      </PostContainer>
      <CommentsContainer postId={postId} />
    </div>
  );
}
```

**Step 3: 各コンポーネントの詳細実装**

仮実装したContainerを順番に実装していく。

---

### 注意点

- 最初のツリー構造に固執しなくていい。実装しながら見直すのも重要。
- 末端でデータフェッチを行うほどN+1リスクが上がる。Request MemoizationやDataLoaderを活用する。

<html><head></head><body><h2>Chapter 15. Container/Presentationalパターン</h2>
<hr>
<h3>要約</h3>
<p>データ取得（Container）と表示（Presentational）を分離することで、テストしやすい設計にする。</p>
<hr>
<h3>なぜ分離するのか</h3>
<p>現状、RTL（React Testing Library）はServer Componentsに未対応で、非同期コンポーネントを<code>render()</code>できません。StorybookもRSCに対応しているが大量のmockが必要で実用性に疑問があります。</p>
<p>そこで「テストしにくいデータフェッチ部分」と「テストしやすい表示部分」を分離するのがContainer/Presentationalパターンです。</p>
<hr>
<h3>RSCにおける役割の整理</h3>

コンポーネント | 役割 | テスト方法
-- | -- | --
Container | Server Componentsでのデータフェッチ | 関数として直接実行
Presentational | データを受け取って表示するだけ | RTL / Storybook


<hr>
<h3>実装例</h3>
<p><strong>Container（データ取得）</strong></p>
<pre><code class="language-tsx">// _containers/post/container.tsx
export async function PostContainer({
  postId,
  children,
}: {
  postId: string;
  children: React.ReactNode;
}) {
  const post = await getPost(postId);
  return &lt;PostPresentation post={post}&gt;{children}&lt;/PostPresentation&gt;;
}
</code></pre>
<p><strong>Presentational（表示のみ）</strong></p>
<pre><code class="language-tsx">// _containers/post/presentational.tsx
export function PostPresentation({ post }: { post: Post }) {
  return (
    &lt;&gt;
      &lt;h1&gt;{post.title}&lt;/h1&gt;
      &lt;p&gt;{post.body}&lt;/p&gt;
    &lt;/&gt;
  );
}
</code></pre>
<hr>
<h3>テスト方法</h3>
<p><strong>Container：関数として実行してpropsを検証</strong></p>
<pre><code class="language-tsx">test("PostPresentationに正しいデータが渡される", async () =&gt; {
  const { type, props } = await PostContainer({ postId: "1" });
  expect(type).toBe(PostPresentation);
  expect(props.post).toEqual(post);
});
</code></pre>
<p><strong>Presentational：RTLで通常通りテスト</strong></p>
<pre><code class="language-tsx">test("タイトルが表示される", () =&gt; {
  render(&lt;PostPresentation post={{ title: "テスト記事", body: "..." }} /&gt;);
  expect(screen.getByRole("heading", { name: "テスト記事" })).toBeInTheDocument();
});
</code></pre>
<hr>
<h3>ディレクトリ構成</h3>
<pre><code>/posts/[postId]/
├── page.tsx
├── layout.tsx
└── _containers/
    ├── post/
    │   ├── index.tsx          # Container Componentsをre-export
    │   ├── container.tsx
    │   └── presentational.tsx
    └── user-profile/
        ├── index.tsx
        ├── container.tsx
        └── presentational.tsx
</code></pre>
<p>外部から参照するのは<code>index.tsx</code>のみを想定。<code>presentational.tsx</code>は実質プライベート扱い。<code>eslint-plugin-import-access</code>などで外部からのimportを制限するとより安全。</p>
<hr>
<h3>注意点</h3>
<p>今後RTLやStorybookがRSCに本格対応すれば、このパターンが不要になる可能性もあります。エコシステムの動向を追いながら柔軟に対応しましょう。</p></body></html>


