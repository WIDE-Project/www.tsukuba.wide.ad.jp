+++
title = "Zigコミュニティミラーサービス（実験中）"
+++

WIDE つくばNOCでは、[Zig](https://ziglang.org/) の配布ファイルと署名を `zig.tsukuba.wide.ad.jp` で実験的に提供しています。

## 掲載状況

一部のファイルでダウンロードが途中で失敗したため、2026年3月12日に[Zigのコミュニティミラー一覧](https://ziglang.org/download/community-mirrors.txt)から[削除されました](https://github.com/ziglang/www.ziglang.org/pull/590#issuecomment-4046712047)。2026年12月18日現在、一覧には掲載されていませんが、直接ダウンロードできます。

## 利用方法

[Zigのダウンロードページ](https://ziglang.org/download/)でファイル名を確認し、`https://zig.tsukuba.wide.ad.jp/` の末尾に付けてください。署名ファイルは同じURLの末尾に `.minisig` を付けて取得できます。

例（Zig 0.17.1、Linux x86_64）

- `https://zig.tsukuba.wide.ad.jp/zig-x86_64-linux-0.17.1.tar.xz`
- `https://zig.tsukuba.wide.ad.jp/zig-x86_64-linux-0.17.1.tar.xz.minisig`

**使用前に必ず、Zig公式のダウンロードページにある公開鍵でminisign署名を検証してください。** 署名の検証結果にある `file:` のファイル名が、取得しようとしたものと一致することも確認してください。詳しくは[Zigのミラー利用手順](https://ziglang.org/download/community-mirrors/)をご覧ください。

キャッシュにないファイルは、最初の応答までに時間がかかることがあります。取得に失敗した場合は、一覧にある別のミラーをお試しください。

## 使用ソフトウェア

サービス開始時に [go-mirror-zig](https://github.com/SavaLione/go-mirror-zig) を採用しました。開発者の Savelii Pototskii 氏に感謝します。
