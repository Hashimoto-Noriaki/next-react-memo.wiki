2023年2月26日
# memoとuseCallbackとは
レンダリングのパフォーマンス最適化するためのコードです。

# レンダリングとは
現在のPropsとStateを元に、Reactがコンポーネントに対して、
それらがどのように見えるべきなのかを尋ねるプロセスです。

# レンダリングクを小学生にもわかるように解説
***コンピュータが絵を描いたり、文字を表示したりすること***です。

ex)
ゲームを遊んでいるときにキャラクターが動いたり、風景が変わったりしますよね？ これは、コンピュータが一生画面にその映像を描いているからです。この***画面に映像や文字を描く作業***を***レンダリング***と言います。

同じように、ホームページやアプリでも、***ボタンや文章、画像が表示***されますが、それも***コンピュータがレンダリング***をしているから見えるんです。

レンダリングは「目に見えるものをコンピュータが画面に描くこと」だと思えば分かりやすいです！

# どういう時使うか
処理の重たい子コンポーネントによって、
コンポーネントのレンダリングパフォーマンスに影響が出ているとき使うみたいです。

# 再レンダリングが起きる条件
stateやpropsが更新された時です。
再レンダリングされたコンポーネント配下の子要素は再レンダリングされます。

# Reactの「メモ化」
Reactでは、ページが表示されるたびに、同じものを何回も確認することがありますが、
これは毎回生徒に同じ質問をする先生みたいな感じになってしまいます。
メモ化を使うと、Reactは「前と同じだったらもう確認しないよ」と覚えてくれるので、処理が速くなるんです。

ここからはChatGPTの回答を引用します。

- 例え話：先生と生徒のやり取り
先生（React）は毎日クラス（コンポーネント）にいる生徒に質問をします。「今日は元気？」と聞くたびに、全員が同じ答えでも毎回聞き直してしまいます。

でも、もし前の日に「元気！」って言った生徒が、次の日も同じ「元気！」だったら、もう1回聞くのはちょっと無駄ですよね。

- メモ化は「前の答えを覚えておくこと」
メモ化というのは、先生が前の日の答えを覚えておいて、「同じ答えなら、もう一度聞かなくてもいいや」と判断することです。そうすると、先生は無駄な質問を減らして、他のことに集中できるようになります。

例えば、Aくんが「元気！」って言ったのを覚えておいて、次の日も同じ「元気！」だったら、先生はAくんにもう質問しなくてもいいんです。これが「メモ化」です！


# memoの使い方
簡単な使い方を紹介しておきます。memoはどう言う時に使うかというと
***コンポーネント(ここではChildArea)は、propsが変更されない限り、再レンダリングしない***という意味です。

```child.jsx
import { memo } from "react";

const style = {
  width: "100%",
  height: "200px",
  backgroundColor: "khaki"
};

export const ChildArea = memo((props) => {
  const { open } = props;
  console.log("ChildAreaレンダリング");

  return (
    <>
      {open ? (
        <div style={style}>
          <p>子コンポーネント</p>
        </div>
      ) : null}
    </>
  );
});
```

# useCallback
コンポーネントが更新されると、中にある関数も毎回作り直されます。
***useCallbackを使うと、その関数を「前に作った関数を覚えておいて、再利用する」ようにでき***、
無駄な再作成を防げます。これによってアプリが速く動くようになります。

```App.js
import { useState, useCallback } from "react";
import { ChildArea } from "./ChildArea";
import "./styles.css";

export default function App() {
  # 省略
  const onClickClose = useCallback(() => setOpen(false), [setOpen]);

  return (
    <div className="App">
      <input value={text} onChange={onChangeText} />
      <br />
      <br />
      <button onClick={onClickOpen}>表示</button>
      <ChildArea open={open} onClickClose={onClickClose} />
    </div>
  );
}
```
都合上詳しいアプリの詳細は記載できません。


# 資料

https://www.udemy.com/course/react_stepup/?utm_source=aff-campaign&LSNPUBID=fEh2HjeBHSU&utm_medium=udemyads&ranMID=47984&ranSiteID=fEh2HjeBHSU-_Tz.rbn4Xc7tzVKYhkFVfw

https://qiita.com/70ki8suda/items/be0af031bc32df8f6335

https://qiita.com/hellokenta/items/6b795501a0a8921bb6b5
