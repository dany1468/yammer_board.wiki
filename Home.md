Welcome to the yammer_board wiki!

- [yammer/yam](https://github.com/yammer/yam)
- [le0pard/omniauth-yammer](https://github.com/le0pard/omniauth-yammer)
- [OAuth 2: Server & Client-Side Flow - yammer](https://developer.yammer.com/docs/oauth-2)

簡易な User モデル作るのと、token の保存先をどうするか。

## React

- [planningcenter/react-patterns](https://github.com/planningcenter/react-patterns)

## React on Rails

- [reactjs/react-rails](https://github.com/reactjs/react-rails)
- [shakacode/react_on_rails](https://github.com/shakacode/react_on_rails)
  - [shakacode/react-webpack-rails-tutorial](https://github.com/shakacode/react-webpack-rails-tutorial)
- [netguru/react_webpack_rails](https://github.com/netguru/react_webpack_rails)

## Lib

- https://github.com/mzabriskie/axios
- https://lodash.com/

## API to Model

- [whichdigital/active-rest-client](https://github.com/whichdigital/active-rest-client)
- [wegowise/remotely](https://github.com/wegowise/remotely)
- [carwow/restful_resource](https://github.com/carwow/restful_resource)

# node / webpack

## webpack Loaders

- [webpack/expose-loader](https://github.com/webpack/expose-loader)
  - 指定したプロパティを global のコンテキストで利用できるようにする
- [webpack/imports-loader](https://github.com/webpack/imports-loader)
  - ファイル内で imports を各代わりに、webpack で指定できるぽい。bootstrap とか暗黙で jquery に依存してるモジュールとかに使ったり。
- [SHIMMING MODULES - webpack](https://webpack.github.io/docs/shimming-modules.html)

## webpack plugins

- [CommonsChunkPlugin](https://github.com/webpack/docs/wiki/optimization#multi-page-app)
  - 複数ページで別々のスクリプトファイルを利用している場合に、共通部分を１つのファイルにまとめたいようなケースで利用する。上手く import を解析して共通モジュールをまとめてくれるのかな。
  - これを利用すると当然ながら、共通を切り出したファイルとエントリポイント用のファイルの２つをロードするようになる。
- [DefinePlugin](https://webpack.github.io/docs/list-of-plugins.html#defineplugin)
  - dependency Injection の plugin として紹介されている
  - `process.env.NODE_ENV` を webpack 内に流す用途で使われていることが多い
    - http://qiita.com/okmttdhr/items/03f0e1744dcc396c9401
  - `.env` ファイル（ `node-env-file` ）との組み合わせに使われることも
    - http://qiita.com/mikakane/items/5ab96c4c7e187ab6c9f1
- [ProvidePlugin](https://webpack.github.io/docs/list-of-plugins.html#provideplugin)
  - exports loader っぽい。

## Hot Reloading

- [gaearon/react-hot-loader](https://github.com/gaearon/react-hot-loader)
  - ここを読む！ https://gaearon.github.io/react-hot-loader/getstarted/
- [gaearon/react-transform-hmr](https://github.com/gaearon/react-transform-hmr)
  - Hot Reloading に必要な plugin
  - [Using React with Webpack Tutorial](https://blog.risingstack.com/using-react-with-webpack-tutorial/)
  - [Webpack Hot Reloading and React](http://ctheu.com/2015/12/29/webpack-hot-reloading-and-react-how/)
- [HotModuleReplacementPlugin](https://webpack.github.io/docs/list-of-plugins.html#hotmodulereplacementplugin)
- [NoErrorsPlugin](https://webpack.github.io/docs/list-of-plugins.html#noerrorsplugin)