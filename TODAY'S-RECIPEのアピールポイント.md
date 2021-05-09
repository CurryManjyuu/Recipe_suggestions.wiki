# TODAY'S RECIPE 

## 製品概要
![アプリのイメージ画像](https://github.com/CurryManjyuu/Recipe_suggestions/wiki/images/recipeimage.png)
### テーマ
**COOKING x TECH**
### 背景(製品開発のきっかけ、課題等)
大学の授業終了後、夕食何食べるか考える気力体力がない方は少なくないと思います。そんな方に、いくつかの選択を選んでもらえば最適なレシピを提案できるアプリを開発しました。

### 製品説明(具体的な製品の説明)
### 特長
1. シンプルなデザインで誰でも使いこなせる！
2. 楽天レシピのカテゴリランキングでベスト4に並ぶレシピを紹介

### 解決出来ること
夕食何にするか悩むという課題を、ユーザーのいくつかの嗜好選択を元にレシピ提案することで、解決します。
### 今後の展望
- データベース機能を実装することで、流れを組んだレシピ提案をする
- 費用、料理時間でレシピを並び替えられるようにする
### 注力したこと(こだわり等)
- シンプルなデザイン
- 楽天APIの応答時間を考慮した設計

## 開発技術
### 活用した技術
#### API・データ
- [楽天レシピカテゴリ一覧API](https://webservice.rakuten.co.jp/api/recipecategorylist/)
- [楽天レシピカテゴリ別ランキングAPI](https://webservice.rakuten.co.jp/api/recipecategoryranking/)
#### フレームワーク・ライブラリ・モジュール
- Docker

- Backend
  - Flask
  - Docker 
 
- Front
  - Vue.js
  - Vuetify
  - Next.js