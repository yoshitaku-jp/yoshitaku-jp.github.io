# AGENTS.md

`yoshitaku-jp.github.io`（Astro 製のポートフォリオサイト）を触るときの規約。
セットアップ手順は [README.md](README.md)、見た目の決まり（配色・書体・余白・CSS の書き方・レイアウト・見た目の検証方法）は [DESIGN.md](DESIGN.md) を見る。

---

## 1. 多言語（JA / EN）

Astro 組み込みの i18n ルーティングは**使っていない**。素朴な別ページ方式。

```
src/data/content.ts        ← ja / en の文言をすべてここに集約
src/components/Portfolio.astro  ← lang を受け取って描画する共通コンポーネント
src/pages/index.astro      ← <Portfolio lang="ja" />
src/pages/en/index.astro   ← <Portfolio lang="en" />
src/pages/privacy.astro / src/pages/en/privacy.astro  ← <PrivacyPolicy lang=… />（GA4 の利用開示）
```

- **文言をコンポーネントに直接書かない。** 必ず `content.ts` に足して両言語を埋める。
- `BaseLayout` に `lang` を渡すと `<html lang>` と `og:locale` が切り替わる。渡し忘れると日本語扱いになる。
- 英語版は直訳しない。職務経歴書の内容を要約して自然な英語にする。

### 固有名詞は翻訳せず、一次情報で裏を取る

社名・人名・製品名を**定型変換で英訳しない**。「株式会社◯◯ → ◯◯ Co., Ltd.」は高確率で誤る。

- 必ず**公式サイトの会社概要 / Company Profile / フッターの著作権表記**を確認する。
- 実例：`株式会社ジール` を `ZEAL Co., Ltd.` と書いていたが、公式表記は **`ZEAL Corporation`**（公式サイトのフッターが `©ZEAL Corporation.`、親会社 Avant Group の英語版グループ一覧も同表記）。`ZEAL Co., Ltd.` は公式のどこにも存在しない綴りだった。
- 確認できない場合は勝手に英訳せず、日本語表記のまま残すか、確認できていないことを明示する。

確定した表記そのものは `src/data/content.ts` にだけ置く。**このファイルに一覧を転記しない**（二重管理になり、転職や社名変更のたびに片方が古くなる）。

---

## 2. 変更後に必ず通すもの

```bash
npm run build   # astro check（型）＋ astro build（/・/en/・/privacy/・/en/privacy/ の4ページ生成）
```

- 型エラー 0、ページ 4枚が生成されることを確認する。
- そのうえで 1366×768 と 500px 幅のスクリーンショットを撮り（撮り方は [DESIGN.md](DESIGN.md)「見た目の検証方法」）、**目で見て**崩れがないことを確認してから完了とする。

---

## 文書

| いつ読むか | 文書 |
|---|---|
| 画面を変える前 | [DESIGN.md](DESIGN.md)：見た目の決まり（配色・書体・余白・部品） |
