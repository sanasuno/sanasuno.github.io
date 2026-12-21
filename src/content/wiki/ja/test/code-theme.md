---
title: コードテーマ確認
description: コードブロックのライト／ダークテーマ切替確認用です。
order: 1
tags: [テスト]
date: 2026-12-20
updated: 2026-12-20
stableId: 26943ae1-5dce-4cce-ae2c-f54336615bd5
---
## コードブロック

テーマを切り替えて、背景と文字色が両方変わることを確認してください。
ライトでは白背景、ダークでは暗い背景になるのが正解です。

```ts
// テーマ切替確認用コード
export function greet(name: string): string {
    const message = `こんにちは、${name}さん`;
    return message.toUpperCase();
}

const values = [1, 2, 3].map((n) => n * 2);
console.log(greet('世界'), values);
```

```sh
npm run build
# コメント行の色も切り替わるか確認
```

インラインの `code` 表示と、[[テスト用トップ記事]] への戻りリンクです。
