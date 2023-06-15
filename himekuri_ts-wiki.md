### 日めくりの TypeScript 版

```markdown
# HEAD版

Node.js : 18.12.1
```

※ MITライセンスです。

#### デフォルトの出力

> 時刻を表示 : 2020年11月15日 : 10時28分28秒 : 日曜日

#### 実行

```markdown
git clone git@github.com:takkii/himekuri_ts.git

cd himekuri_ts

gem build himekuri_ts.gemspec

gem install himekuri_ts

himekuri_ts
```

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

※ RubyGemsから削除します。