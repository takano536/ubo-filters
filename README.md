# ubo-filters

Google 検索の「AI による概要」と、「関連する質問」に出る AI 回答を隠す uBlock Origin 用フィルタリスト。

## 購読

uBO のダッシュボード → フィルタリスト → インポート にこの URL を貼る:

```
https://raw.githubusercontent.com/takano536/ubo-filters/main/filters.txt
```

## 何を消すか

- AI による概要（検索結果上部のカード）
- 関連する質問のうち、回答が AI 生成の項目（項目単位で消す。他は残る）

## 構成と壊れやすさ

| 節 | 何で狙っているか | 壊れる条件 |
|---|---|---|
| 1 | `folsrch` への通信 | エンドポイント名の変更（DOM 非依存） |
| 2 | `data-async-type="folsrch"`、インライン style | 機能名・style の変更 |
| 3 | 日本語ラベル `AI による概要` | ラベルの廃止・A/B |
| 4 | `jsname="YrZdPb"`, `data-evn` | 改版ごと（最も弱い） |

1 が効けばレンダリング自体が起きないので、2〜4 は保険。1 で関連する質問の通常回答まで消える場合は 1 を外し、2〜4 に任せる。

## 壊れたとき

1. まず 3 が効いているか確認（ラベル基準なので一番読みやすい）
2. 効いていなければ SERP で F12、AI 概要の見出し要素から祖先をたどって属性を見る:

```js
(()=>{const el=[...document.querySelectorAll('div,span')].find(e=>!e.children.length&&e.textContent.trim()==='AI による概要');let n=el,o=[];for(let i=0;i<8&&n;i++,n=n.parentElement)o.push(i+': '+n.tagName+' '+[...n.attributes].map(a=>a.name+'='+a.value.slice(0,60)).join(' '));console.log(o.join('\n'))})()
```

3. 非難読な属性（`data-*`、`aria-*`）があればそれを採用。無ければ 4 のブロックだけ差し替える

## 確認

```js
document.querySelectorAll('[data-async-type="folsrch"],[jsname="YrZdPb"][data-evn]').length
```

`0` なら消えている。

## 出典

アンカーの選定は AdGuard Annoyances（Other）と Stevo's GenAI-Blocklist の現行ルールと同型。日本語 SERP での動作は未検証の項目あり（節 3・4）。
