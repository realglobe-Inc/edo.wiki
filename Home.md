# EDO

EDOは、HTTPSベースで構成されたプラットフォーム構築のための仕様セットです。
様々な主体によって運営されるアプリケーションが混在するプラットフォーム上で、安全性を担保しつつ、本人同意に基づいてユーザーのデータを相互に活用できるような枠組みを規定します。


[株式会社リアルグローブ](http://realglobe.jp)が開発し、その実装である「[edo-toolkit](edo-toolkit)」と共に公開している、日本発のオープンソースプロジェクトです。


## 1. 目的

あらゆるパーソナルレコード（PxR;Personal x Record）を安全に相互活用できるコンパクトなプラットフォームを実現するスケーラブルなフレームワークを提供することを目的としています。

EDOは、以下のことを目標としています。

+ パーソナルデータの安全な相互活用のために必要な規定を提供する。
+ HTTPSベースのAPIを持つコンポーネントとして全てが部品化される。
+ [Shibboleth]や[OpenID Connect]などの従来技術と柔軟に組み合わせて拡張できる。

EDOに基づいて構築したプラットフォームは、以下のようなデータの相互活用に適しています。

+ 学習記録データ（PLR;Personal Learning Record）
+ 健康/医療データ（PHR;Personal Healthcare Record）
+ 飲食記録データ（PDR;Personal Diet Record）
+ 購買記録データ（PSR;Personal Shopping Record）
+ 就業履歴データ（PWR;Personal Work Record）


## 2. コンポーネント

![EDOのコンポーネント](https://cloud.githubusercontent.com/assets/358623/6572139/12d97c1e-c753-11e4-8fc9-b4fea23ce008.jpg)

EDOの上で構築されたプラットフォームは、以下のようなコンポーネントに分けられます。

<dl>
  <dt>IdP (ID Providor)</dt>
  <dd>
    ユーザー認証を行い、そのID・属性値をSP/TAに提供する。
    SP/TAからSP/TAへの処理の受け渡しを仲介する。
    プラットフォーム内に複数存在し得る。
  </dd>
  <dt>SP/TA (Service Providor / Trusted Agent)</dt>
  <dd>
    IdPから通知されたID・属性値に基づきサービスを提供するアプリケーション。
    他のSP/TAを利用することもできる。
  </dd>
  <dt>PDS (Personal Data Store)</dt>
  <dd>
    SP/TAの一種であり、ユーザー・SP/TAに対する柔軟なアクセス制御機能を備えたデータ置き場を提供する。
  </dd>
  <dt>DS（Discovery Service）</dt>
  <dd>
    IdPやSP/TAの登録情報を提供する。
  </dd>
</dl>


## 3. 構成要素

現在、EDOは以下の規定によって構成されます。尚、開発中のため、全ての仕様は今後変更される可能性があります。

+ [IdPの機能]
+ [ユーザー認証プロトコル]
+ [TA間連携プロトコル]
+ [PDSの機能]
+ [アクセス制御]
+ [PDS権限変更プロトコル]
+ [PDSデータアクセスAPI]


## 4. ライセンス

EDOは、Apache License, Version 2.0の下、提供しております。
詳しくは、[LISENCE](https://github.com/realglobe-Inc/edo/blob/master/LICENSE)をご覧ください。

## 5. 実績

* 2014年度
    * [先導的教育システム実証事業](http://www.soumu.go.jp/main_sosiki/joho_tsusin/kyouiku_joho-ka/sendou.html)にて、プラットフォーム機能の一部としてEDOが採用されました。
* 2015年度
    * [株式会社ジンジャーアップ様](http://www.gingerapp.co.jp)の[xAPI/LRSソリューション](http://xapi.co.jp)の学習履歴ポータビリティ実現のための基盤としてEDOが採用されました。([参照](http://www.gingerapp.co.jp/?p=5556))

<!-- 参照 -->
[IdPの機能]: https://github.com/realglobe-Inc/edo/blob/master/idp.md
[OpenID Connect]: http://openid.net/
[PDSの機能]: https://github.com/realglobe-Inc/edo/blob/master/pds.md
[PDSデータアクセスAPI]: https://github.com/realglobe-Inc/edo/blob/master/pds_data.md
[PDS権限変更プロトコル]: https://github.com/realglobe-Inc/edo/blob/master/pds_change_permission.md
[Shibboleth]: http://shibboleth.net/
[TA間連携プロトコル]: https://github.com/realglobe-Inc/edo/blob/master/ta_cooperation.md
[アクセス制御]: https://github.com/realglobe-Inc/edo/blob/master/access_control.md
[ユーザー認証プロトコル]: https://github.com/realglobe-Inc/edo/blob/master/user_authentication.md
