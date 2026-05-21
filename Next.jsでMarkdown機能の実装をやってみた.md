# はじめに
Next.jsを用いてQiitaやGitHubで使うようなMarkdownの実装方法をこの記事に書いていこうと思います。

- Next.js 15.5.6
- React 19.1.0

### 注意
要件や作るものによって変わってくるのであくまで1つの参考事例としてご活用ください。

# 導入
以下のライブラリをインストールしました。
```
npm install react-markdown remark-gfm remark-breaks github-markdown-css
```

# ページ
```tsx
'use client';

import { useState } from 'react';
import ReactMarkdown from 'react-markdown';
import remarkGfm from 'remark-gfm';
import remarkBreaks from 'remark-breaks';
import 'github-markdown-css/github-markdown.css';

export default function NewArticlePage() {
  const [body, setBody] = useState('');
  const [activeTab, setActiveTab] = useState<'edit' | 'preview' | 'split'>('edit');

  return (
    <div className="flex flex-col min-h-screen bg-gray-50">
        <main className="flex-grow container mx-auto px-6 py-6 max-w-[1400px]">
            <div className="flex items-center gap-2 mb-2 border-b border-slate-200 pb-2">
            <button
                onClick={() => setActiveTab('split')}
                className={`px-3 py-1.5 rounded-t-md font-medium text-sm ${
                activeTab === 'split'
                    ? 'text-emerald-600 border-b-2 border-emerald-500'
                    : 'text-slate-600 hover:text-slate-800'
                }`}
            >
                2ペイン
            </button>

            <span className="ml-auto text-xs text-slate-400">
                {body.length} 文字
            </span>
            </div>

            {activeTab === 'split' && (
                <div className="grid grid-cols-1 lg:grid-cols-2 gap-4">
                    <textarea
                    value={body}
                    onChange={(e) => setBody(e.target.value)}
                    aria-label="ペイン2"
                    className="min-h-[600px] p-4 border border-slate-200 rounded-md font-mono leading-7 bg-white focus:outline-none focus:ring-2 focus:ring-emerald-400"
                    />
                    <div className="min-h-[600px] p-6 border border-slate-200 rounded-md bg-white overflow-auto
                    [&_ul]:list-disc [&_ul]:pl-6
                    [&_ol]:list-decimal [&_ol]:pl-6
                    ">
                    <div className="markdown-body">
                        <ReactMarkdown
                        remarkPlugins={[remarkGfm, remarkBreaks]}
                        >
                        {body || '_まだ本文が入力されていません_'}
                        </ReactMarkdown>
                    </div>
                    </div>
                </div>
            )}
        </main>
    </div>
  );
}
```
以下のようにMarkdownで記述してみました。

![スクリーンショット 2025-10-24 23.53.42.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/63a5d98c-6148-46d7-8d5e-34f1847f0334.png)

試す時は以下のMarkdown記法で試してください。
```
# 見出し1

これは本文です。
これから試していきます。

***React***
```Next.js```
## 見出し2

- リスト1
- リスト2

### 見出し3
```

# 各パッケージの役割(AIで調べた)
### react-markdown
***MarkdownからHTML***に変換してReactで表示するためのライブラリです。
Markdownテキスト（例：# タイトル や **太字**）を、Reactコンポーネントとして使えます。
Next.js のような環境でも安全にレンダリングできるみたいです。
```tsx
import ReactMarkdown from 'react-markdown';

<ReactMarkdown>
  {`# 見出し\n\n**太字**や*斜体*が使えます。`}
</ReactMarkdown>
```

- 出力
```
<h1>見出し</h1>
<p><strong>太字</strong>や<em>斜体</em>が使えます。</p>
```

### remark-gfm
```GitHub Flavored Markdown(GFM)```の拡張を有効にするプラグインです。
通常のMarkdownに加えて、GitHub形式の構文を使えるようにします。

ex)
チェックリスト	
表（テーブル）	
取り消し線
リンク
```
<ReactMarkdown remarkPlugins={[remarkGfm]}>
  {`- [x] タスク完了\n\n|名前|年齢|\n|--|--|\n|太郎|25|`}
</ReactMarkdown>
```

### remark-breaks
改行として扱うようにするプラグインで、Markdownのデフォルトでは、
1つの改行は無視されます（2つの改行で段落）。
これを入れると、1行の改行でもちゃんと改行されるようになります。
```
<ReactMarkdown remarkPlugins={[remarkBreaks]}>
  {`こんにちは\n改行されます`}
</ReactMarkdown>
```
表示するとこんな感じです。
```
<p>こんにちは<br />改行されます</p>
```
自然な改行にいいと思います。

### github-markdown-css
GitHubのMarkdown表示スタイルをCSSで再現するパッケージです。
```
import 'github-markdown-css/github-markdown.css';

<div className="markdown-body">
  <ReactMarkdown>{body}</ReactMarkdown>
</div>
```
markdown-body クラスをつけることで、GitHub風のデザイン（見出しの余白・フォントサイズ・リストのスタイルなど）が自動適用されます。

### 注意
あくまで***僕の一例ですので、個人で最適なライブラリや構成などは見つけて***ください‼︎


# 使用したAI
Claude Code

# 参考資料

https://qiita.com/Itsuki54/items/6e5d98b4dc1e1f088ea9
