# ubo-filters

Google 検索の「AI による概要」と、「関連する質問」に出る AI 回答を隠す uBlock Origin 用フィルタリスト。

Google 内部の難読 ID やクラスハッシュは使わず、読める属性と画面のラベルだけで判定する。

## 購読

uBO のダッシュボード → フィルタリスト → インポート にこの URL を貼る:

```
https://raw.githubusercontent.com/takano536/ubo-filters/main/filters.txt
```

## 何を消すか

- AI による概要（検索結果上部のカード）
- 関連する質問のうち、回答が AI 生成の項目（項目単位で消す。サイトの抜粋が答えの項目は残る）

## 構成と壊れやすさ

| 節 | 何で狙っているか | 壊れる条件 |
|---|---|---|
| 1 | `folsrch` への通信 | エンドポイント名の変更（DOM 非依存） |
| 2 | `data-async-type="folsrch"`、インライン style | 機能名・style の変更 |
| 3 | 日本語ラベル `AI による概要` | ラベルの廃止・A/B |
| 4 | 関連する質問の項目（`.related-question-pair`）に付くラベル `AI による概要` | ラベルの変更、回答をクリック後に読み込む方式への変更 |

1 が効けばレンダリング自体が起きないので、2〜4 は保険。1 で関連する質問の通常回答まで消える場合は 1 を外し、2〜4 に任せる。

4 は回答にラベルが出て初めて一致する。回答がクリック後に読み込まれる場合は、開いた時点で項目が消える（事前には消せない）。

## 壊れたとき

1. まず 3 が効いているか確認（ラベル基準なので一番読みやすい）
2. 効いていなければ SERP で F12、AI 概要の見出し要素から祖先をたどって属性を見る:

```js
(()=>{const el=[...document.querySelectorAll('div,span')].find(e=>!e.children.length&&e.textContent.trim()==='AI による概要');let n=el,o=[];for(let i=0;i<8&&n;i++,n=n.parentElement)o.push(i+': '+n.tagName+' '+[...n.attributes].map(a=>a.name+'='+a.value.slice(0,60)).join(' '));console.log(o.join('\n'))})()
```

3. 非難読な属性（`data-*`、`aria-*`）があればそれを採用。無ければ 4 のラベルを直す

## 確認

```js
// 表示されている関連する質問のうち、AI ラベルを含む項目の数
[...document.querySelectorAll('.related-question-pair')].filter(e=>e.offsetParent && e.textContent.includes('AI による概要')).length
```

`0` なら消えている。

## 出典

1〜3 のアンカーは AdGuard Annoyances（Other）と Stevo's GenAI-Blocklist の現行ルールと同型。4 は日本語ラベルを見る `:has-text` で、Stevo の難読 ID 方式（`jsname="YrZdPb"` など）は使っていない。日本語 SERP での動作は未検証。
