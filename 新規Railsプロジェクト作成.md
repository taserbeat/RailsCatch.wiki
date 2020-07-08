# 新規Railsプロジェクト作成手順

## 概要
作成するRailsプロジェクトの主な環境は以下の通り

* Ruby 2.7.1  
* Rails 5.2.x.x  
* MySQL 5.7 (Dockerで動作)  
* 新規Railsプロジェクト名: RailsBenchmark  
* .envで環境変数を定数化できるようにする  
<br>
<br>

## 手順
### 1. 新規Railsプロジェクトフォルダを作成する

    cd path/to/parent-dir
    mkdir RailsBenchmark
    cd RailsBenchmark
<br>
<br>


### 2. 使用するRubyのバージョンを決めて、Gemfileを作成する  

Railsで使用するRubyのバージョンを決める。参考文献[1]を参考にrbenvでシステムのRubyバージョンを切り替えると良い。  
<br>

    rbenv install 2.7.1  # プロジェクトで使用するRubyバージョンをインストール(インストール済であればスキップ)

    rbenv versions  # 使用するバージョンが存在するか確認しておく

    rbenv global 2.7.1  # 一旦システム全体のバージョンを2.7.1にしておく

    rbenv local 2.7.1  # プロジェクト内のみの固有のgem環境を作る

    bundle init
<br><br>


### 3. Gemの格納先を変更し、railsをインストールする

下記変更前後を参考に、生成されたGemfile末尾のgem "rails"のコメントアウトを取り消し、railsのバージョン指定を行う  
<br>

---変更前---  
\# gem "rails"  
<br>

---変更後---  
gem "rails", '5.2.1'  
<br>

下記コマンドで、vendor/bundleにgemを格納するための設定を行う。  
この設定を行うと、以後bundle installしたときに毎回vendor/bundleにGemが格納される。  

    bundle config set path 'vendor/bundle'
<br>

下記コマンドで、Gemfileからrailsをインストールする  

    bundle install
<br><br>


### 4. Railsプロジェクトを作成する

下記コマンドで、Railsプロジェクトを作成する。  
dオプションで使用するデータベースを指定する。  
skip-bundleオプションでRailsプロジェクト作成時にbundle installを行わないようにする。  

    bundle exec rails new . -d mysql --skip-bundle

**※ Gemfileを上書きするか聞かれたらすべて上書きする。(すべてYを入力)**  
<br><br>


### 5. 必要なGemをインストールしてデータベースの作成を行う

インストールしたいgemをGemfileに追記する。  
ここでは、dotenv-railsという環境変数の定数化を行うことができるGemをインストールするのでGemfileの末尾に以下を追記する。  

    gem 'dotenv-rails'
<br>

さらに、Rubyのコーディングサポートを行うGemも必要であればGemfileに追記する。  

    gem 'solargraph'
    gem 'rubocop'
<br><br>

下記コマンドでGemfileにリストアップしたgemをインストールする。  

    bundle install
<br>

**※ 依存関係の解決中にエラーが出た場合**  
エラーログの通りに、下記コマンドで各gemの更新を行う  

    bundle update
<br>

**※ mysql2のインストールでエラーが出た場合は参考文献[4]を参考に以下の対処を行う。**  

    brew info openssl  # このコマンドの出力に次に入力する設定値が表示される
<br>

以下の出力箇所を参考に①と②の設定を行う。  

brew info opensslの出力例:
>> For compilers to find openssl@1.1 you may need to set:  
>>   export LDFLAGS="-L/usr/local/opt/openssl@1.1/lib"  
>>   export CPPFLAGS="-I/usr/local/opt/openssl@1.1/include"


<br>
①出力されたexport CPPFLAGS=のダブルクォーテーション内の値を、以下コマンドの--with-cppflahs=に続くように入力する  

    bundle config --local build.mysql2 "--with-cppflags=-I/usr/local/opt/openssl@1.1/include"

<br>
②出力されたexport LDFLAGS=のダブルクォーテーション内の値を、以下コマンドの--with-ldflags=に続くように入力する  

    bundle config --local build.mysql2 "--with-ldflags=-L/usr/local/opt/openssl@1.1/lib"

<br>
①、②の順で設定を終えたら、bundle install、またはbundle updateが通る。  
<br><br>

**依存関係の解決でbundle updateを行った場合は、念のためbundle installも行っておく。**  

    bundle install

<br><br>
mysql2のインストールが成功したら環境変数の定義ファイルを作成する(dotenv-railsを利用する)  

    touch .env

<br>
.envに環境変数の定義を記述する  

.env例:  

    DATABASE_USER = 'root'
    DATABASE_PASSWORD = 'mysql'
    DATABASE_HOST = '127.0.0.1'
    DATABASE_PORT = 13306

<br>
config/database.ymlに.envで定義した環境変数を読み込むように変更する

config/database.ymlの変更例:

    default: &default
      adapter: mysql2
      encoding: utf8mb4
      pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>
      username: <%= ENV['DATABASE_USER'] %>
      password: <%= ENV['DATABASE_PASSWORD'] %>
      host: <%= ENV['DATABASE_HOST'] %>
      port: <%= ENV['DATABASE_PORT'] %>

    (〜中略〜)
    
    production:
      <<: *default
      database: RailsBenchmark_production
      username: RailsBenchmark
      password: <%= ENV['DATABASE_PASSWORD'] %>

<br>
以下コマンドでデータベース(開発用とテスト用)を作成する  

    bin/rails db:create
<br><br>

### 6. サーバーを起動できるか確認する  
下記コマンドでサーバーを起動する。  

    bin/rails server

<br>
ブラウザでサーバーにアクセスする。デフォルト設定の場合は以下のURLでアクセスできる。  <br>
アクセスすると初期ページが表示され、 RailsやRubyのバージョン情報も書かれているので確認しておく。  

<br>

http://localhost:3000
<br><br>

サーバーの起動が確認できたら、ctrl + cでサーバーを終了する。  

<br><br>

### 7. .gitignoreを編集してVCSにcommit、またはpush  

.gitignoreを編集する。  
**.envファイルにはパスワード等を記載してあるので巻き込まないように注意すること。**  

(参考)  
このベンチマークでは以下のURLで生成されるRails向け.gitignoreを使用する。

https://www.gitignore.io/api/rails

<br>
.gitignoreが用意できたら、VCSにcommitやpushをする。  

    git add .
    git commit -m "initial commit"
<br>

次は[開発準備(1)](https://github.com/taserbeat/RailsCatch/wiki/%E9%96%8B%E7%99%BA%E6%BA%96%E5%82%99(1))

<br>

# 参考文献

[1]
http://carumisu.hatenablog.jp/entry/2017/03/03/234615

[2]
https://qiita.com/yuitnnn/items/b45bba658d86eabdbb26

[3]
https://qiita.com/devzooiiooz/items/8babd82f780f01812f9d

[4]
https://qiita.com/fukuda_fu/items/463a39406ce713396403