# edo-toolkit

EDO の実装。

現在は EDO と並行して開発中のため、EDO とは異なる実装をしているものもある。


### [edo-auth]

* [Wiki](https://github.com/realglobe-Inc/edo-auth/wiki)

TA の一部として、ユーザーと TA の受け入れ処理を代行する [nginx] モジュール。


### [edo-access-proxy]

* [Wiki](https://github.com/realglobe-Inc/edo-access-proxy/wiki/)

TA の一部として、TA 間連携処理を代行するサーバー。


### [edo-id-provider]

IdP として、ユーザー認証や TA 間連携の仲介を担うサーバー。


### [edo-idp-selector]

DS として、IdP の選択サービスを提供するサーバー。


### [edo-access-controller]

PDS のアクセス制御を担う [nginx] モジュール。


### [edo-permission-manager]

PDS のアクセス権限を管理するためのサーバー。


### [edo-data-store]

PDS のデータアクセス部分を提供するサーバー。

### [edo-xrs]

xAPI に基づくパーソナルレコード保管システム。

<!-- 参照 -->
[edo-access-controller]: https://github.com/realglobe-Inc/edo-access-controller/
[edo-access-proxy]: https://github.com/realglobe-Inc/edo-access-proxy/
[edo-auth]: https://github.com/realglobe-Inc/edo-auth/
[edo-data-store]: https://github.com/realglobe-Inc/edo-data-store/
[edo-id-provider]: https://github.com/realglobe-Inc/edo-id-provider/
[edo-idp-selector]: https://github.com/realglobe-Inc/edo-idp-selector/
[edo-permission-manager]: https://github.com/realglobe-Inc/edo-permission-manager/
[edo-xrs]: https://github.com/realglobe-Inc/edo-xrs/
[nginx]: http://nginx.org
