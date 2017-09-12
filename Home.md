# keycloak-documentation 翻訳プロジェクト

本プロジェクトは、[keycloak-documentation](https://github.com/keycloak/keycloak-documentation)の翻訳プロジェクトです。

## 翻訳手順について

翻訳対象のテキストは、リポジトリ内の[i18n/poディレクトリ](https://github.com/openstandia/keycloak-documentation/tree/translation/i18n/po)配下で`po`ファイルとして管理しています。
`po`ファイルは、ソフトウェアの国際化ライブラリである[gettext](https://www.gnu.org/software/gettext/)で利用されている翻訳リソースファイルです。
この`po`ファイル内に、翻訳対象の英語原文と対応する訳文を書いていきます。

最初にツールにより、訳文は空である`po`ファイルをまとめて生成していますので、翻訳者は対応する訳文を追記していくのが主なタスクになります。以下、詳細な翻訳手順になります。

## 翻訳手順(gitを使える方用)

1. 作業用のブランチを`translation`ブランチより作成します。

```
git checkout translation
git checkout -b getting_started
```

2. 翻訳対象の`po`ファイルに、訳文を追記していきます。
3. 翻訳完了後、`po`ファイルをcommit、pushして`translation`ブランチにプルリクエストを出します。
4. レビュアーにより修正依頼がある場合は、修正して再度commit、pushします。
5. レビュアーによりマージされれば完了です！


## 翻訳手順(ブラウザのみの利用の方)

WIP

## 技術的な仕組みについて

[keycloak-documentation](https://github.com/keycloak/keycloak-documentation)は、2017/09/12時点では[AsciiDoc](https://github.com/asciidoc/asciidoc)で書かれています。
本家の更新に翻訳が追随しやすいように、[po4a](po4a.alioth.debian.org)を使って[AsciiDoc](https://github.com/asciidoc/asciidoc)から翻訳対象のテキスト(`po`ファイル)を抽出し、管理しています。




