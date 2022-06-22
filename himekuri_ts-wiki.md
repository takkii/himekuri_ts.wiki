### 日めくりの TypeScript 版

MITライセンスです。

#### 旧バージョンの環境 (記録用)

```markdown
# nodenv (version manager)
node_version: v16.15.0
typescript: 4.6.4
# wrote the path to v16.15.0 for the text editor.

# rbenv (version manager)
ruby 3.1.2
```

デフォルトの出力

> 時刻を表示 : 2020年11月15日 : 10時28分28秒 : 日曜日

#### 実行 [1.0.2]

最新まで、systemメソッドを使っていました。

```markdown
git clone git@github.com:takkii/himekuri_ts.git

cd himekuri_ts

gem install himekuri_ts

himekuri_ts
```

#### 実行 [1.0.2.1 ~ RubyGems regist_version]

```markdown
gem install himekuri_ts

himekuri_ts
```

#### 実行 [1.0.3 ~ GitHub gem version]

```markdown
git clone git@github.com:takkii/himekuri_ts.git

cd himekuri_ts

gem build himekuri_ts.gemspec

gem install himekuri_ts-1.0.3.gem
```

※ Rubyでシェル化しました。

#### 過去の出力 (1.0.2)

```markdown
時刻を表示 : 2020年11月14日 : 14時55分35秒 : 日曜日
来年の1月1日まであと : 46日です
令和2年11月15日 : R02.11.15
日めくり数え番号 : 1.0.2
```

#### RubyGems (1.0.2.2)

```markdown
時刻を表示 : 2020年11月15日 : 18時35分32秒 : 日曜日
来年の1月1日まであと : 46日です
令和2年11月15日 : R02.11.15
日めくり数え番号 : 1.0.2.2
```

#### RubyGems (1.0.3)

use require call himekurits library.

```markdown
require 'himekurits'

# himekurits, just time now.
HimekuriTsBasic.onedays

# output
時刻を表示 : 2020年11月16日 : 15時58分7秒 : 月曜日
来年の1月1日まであと : 45日です
令和2年11月16日 : R02.11.16

# himekurits version
HimekuriTsClass.version

# output
日めくり数え番号 : 1.0.3
```

#### GitHub HEAD (1.0.3.1 ~ next future version)

```markdown
時刻を表示 : 2020年11月16日 : 19時27分16秒 : 月曜日
来年の1月1日まであと : 45日です
令和2年11月16日 : R02.11.16
日めくり数え番号 : 1.0.3.1
```

#### 日本語でGitHub_Headの説明 (1.0.3.1 ~)

※ Open3ライブラリを使い始めます。

```markdown
require 'himekurits'

# tscを実行します (型推論)
HimekuriTsBasic.before
// 最新ではjsファイルを削除したので１度は実行する必要があります。

# node.jsで結果を出力します
HimekuriTsBasic.after
// before実行2度目から動作します。

# 日めくりTSのバージョン情報
HimekuriTsClass.version
```
　
### GitHub package (1.0.4) ○

```markdown
require 'himekurits'

HimekuriTsBasicWebJustNow.before
HimekuriTsBasicWebJustNow.after
# 時刻を表示 : 2020年11月18日 : 17時59分13秒 : 水曜日

HimekuriTsBasicWebDays.before
HimekuriTsBasicWebDays.after
# 来年の1月1日まであと : 43日です

HimekuriTsBasicWebHimekuri.before
HimekuriTsBasicWebHimekuri.after
# 令和2年11月18日 : R02.11.18
```

### GitHub_HEAD (1.0.4) GitHub package ×

```markdown
require 'himekurits'
# use Web Class and method.

HimekuriTsBasicWeb.new.now_before
HimekuriTsBasicWeb.new.now_after
# 時刻を表示 : 2020年11月18日 : 17時59分13秒 : 水曜日

HimekuriTsBasicWeb.new.day_before
HimekuriTsBasicWeb.new.day_after
# 来年の1月1日まであと : 43日です

HimekuriTsBasicWeb.new.himekuri_before
HimekuriTsBasicWeb.new.himekuri_after
# 令和2年11月18日 : R02.11.18
```

#### <s>次のバージョンからテストを導入します。</s>

```markdown
Travisでrspecを使った自動テストは解除しました。
```

※ 現在、GitHub Actionsは選択肢ですがまだ自動テストを設置する予定はありません。

```markdown
./himekuri_ts/lib

# ファイル削除
ruby delete.rb

# コンパイル後ファイル生成
ruby compile.rb

# or

cd himekuri_ts
ruby ./lib/delete.rb
ruby ./lib/compile.rb
```

※ v1.0.7からフォルダ構成と、対象ファイルを変更しました。

### v1.0.8.1 ~ 

```markdown
・ 和風月に対応しました
```

### v1.0.9

```markdown
時刻を表示 : 2022年5月4日 : 14時11分1秒 : 水曜日
来年の1月1日まであと : 241日です
令和4年5月4日 : R04.5.4 : [和風月] → [皐月]
日めくり数え番号 : 1.0.9
```

### v1.1.0

```markdown
時刻を表示 : 2022年6月22日 : 14時14分27秒 : 水曜日
来年の1月1日まであと : 192日です
令和4年6月22日 : R04.6.22 : [和風月] → [水無月]
日めくり数え番号 : 1.1.0
```

#### Railsで使うには

※ (Rails7で動作確認)

```markdown
# Gemfile
gem 'himekuri_ts'

# controller
require 'himekurits'

def index
# @himekuri = HimekuriTsBasicWeb.new.node_running_web_days
# @himekuri = HimekuriTsBasicWeb.new.node_running_web_now
  @himekuri = HimekuriTsBasicWeb.new.node_running_web_himekuri
end

# views
<%= @himekuri %>

# output example
令和4年5月14日 : R04.5.14
```

[所感]

> TypeScriptで変換したJavaScriptがRubyのインスタンスとしてRails側で呼び出せることがわかりました。

> 応用すれば、RustやC++で拡張しなくてもJSでWebアプリに機能として組み込めるということです。
