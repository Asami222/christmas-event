<div id="top"></div>

# Christmas Event
### プロジェクトについて
<!-- プロジェクトについて -->
百貨店のクリスマスイベント告知用のシングルページのWebサイトを制作しました。このページを制作した理由は、自身がクリスマスやハロウィンなどのファンタジーなイベントが好きなことと、1ページでのインパクトと勧誘を重視したシングルページを制作してみたかったからです。常時のサイトとは違う期間限定のサイトなので特別感を出すためにオリジナルのイラストレーションを多用し、雪を降らせる演出も加えクリスマスの雰囲気を目一杯演出しました。Next.jsで制作した理由は、元々Html、CSS、Javascriptでこのサイトは存在していましたが、ホスティングを変更したことと、Next.js/Reactの書き方に慣れるため作り直しています。

## URL
アプリ:  https://central-christmas.vercel.app

## 使用技術一覧

<!-- シールド一覧 -->
<!-- 該当するプロジェクトの中から任意のものを選ぶ-->
<p style="display: inline">
  <!-- フロントエンドの言語一覧 -->
  <img src="https://img.shields.io/badge/-javascript-000000?style=for-the-badge&logo=javascript&logoColor=F7DF1E">
  <!-- フロントエンドのフレームワーク一覧 -->
  <img src="https://img.shields.io/badge/-react-000000?style=for-the-badge&logo=react&logoColor=61DAFB">
  <img src="https://img.shields.io/badge/-Next.js-000000.svg?logo=next.js&style=for-the-badge">
  
  <!-- バックエンドの言語一覧 -->
  <!-- ミドルウェア一覧 -->
  <!-- インフラ一覧 -->
</p>

## 機能一覧
- 雪が降る演出 ( tsParticles )

<!-- 
- ユーザー登録、ログイン機能(devise)
- 投稿機能
  - 画像投稿(refile)
  - 位置情報検索機能(geocoder)
- いいね機能(Ajax)
  - ランキング機能
- コメント機能(Ajax)
- フォロー機能(Ajax)
- ページネーション機能(kaminari)
  - 無限スクロール(Ajax)
- 検索機能(ransack)
-->

## 環境

<!-- 言語、フレームワーク、ミドルウェア、インフラの一覧とバージョンを記載 -->

| 言語・フレームワーク他 | バージョン |
| --------------------- | ---------- |
| Node.js               | v24.5.0    |
| React                 | ^18.3.1    |
| Next.js               | 15.0.7     |

その他のパッケージのバージョンは package.json を参照してください. 


## プロジェクト詳細

<h3 align="center">レスポンシブ時の調整</h3>
<p>
画像や文章量が多いので文字の大きさや画像のレスポンシブにとても苦労しました。CSSのclumpやmin関数などを使用し、サイズを色々工夫しながら調整して仕上げました。
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/Asami222/christmas-event/main/public/git/1.webp" width="328" style="max-width: 100%;" />
</p>
<br />
<h3 align="center">雪の降る演出</h3>
<p>
静的なページに動きを取り入れ、見る人の関心を引く効果を出すため雪をページ全体に降らせるライブラリを取り入れました。<br/>
JavaScriptで制作時は、ライブラリのparticle.jsを使用し、ページ全体に雪を降らせていましたが、Next.jsではバージョンの関係で表示されず、代わりにtsParticlesを使用しています。
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/Asami222/christmas-event/main/public/git/2.webp" width="500" style="max-width: 100%;" />
</p>
<br />
<h3 align="center">イラスト制作</h3>
<p>
百貨店のイベント用のサイトのため、見た目にインパクトとクリスマスらしさを充分に出したいと考え、手書き感のあるデジタルイラストをProcreateで描きました。ページ全体に渡り、クリスマスの雰囲気作りを心掛けました。Photoshopで色味やサイズなどを調整してからwebサイト用へ出力しています。
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/Asami222/christmas-event/main/public/git/3.webp" width="500" style="max-width: 100%;" />
</p>

<p align="right">(<a href="#top">トップへ</a>)</p>
