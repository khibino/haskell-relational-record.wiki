Tutorial
========


What is haskell-relational-record?
------------------------------

haskell-relational-record is a set of packages for accessing databases from Haskell.  It has the following features.

- ability to create type-safe SQL from pure Haskell
- automatic creation of Haskell record types by Template Haskell

It consists of the following seven packages.

- names-th
- sql-words
- persistable-record
- relational-query
- relational-schemas
- HDBC-session
- relational-query-HDBC


Install
-------

Like other Haskell packages, haskell-relational-record is [available on hackage](http://hackage.haskell.org/package/relational-record) and can be installed with `cabal`.

However, the package name is different from the repository name.

```sh
$ cabal install relational-record
```

A sandboxed environment can be installed like the following.

```sh
$ cabal sandbox init
$ cabal install relational-record
```


Simple Example
--------------

haskell-relational-record can be used to access a database like the following.

In order to follow along this tutorial, you will need to install all the packages provided by haskell-relational-record, along with [HDBC-postgresql](http://hackage.haskell.org/package/HDBC-postgresql).  This tutorial will use PostgreSQL.

### Define `TUTORIAL` Table

The SQL to define the `TUTORIAL` table and insert sample data is below.

```sql
/* create.sql */

create schema TUTORIAL;

create table TUTORIAL.item (
  item_id integer not null,
  item_name varchar(255) not null,
  price integer not null,
  primary key (item_id)
);

insert into TUTORIAL.item (item_id, item_name, price) values (1, 'orange', 80);
insert into TUTORIAL.item (item_id, item_name, price) values (2, 'apple', 120);
```

The following command is used to create the `testdb` database and run the above SQL.

```sh
$ createdb testdb
$ psql -f create.sql testdb
```

### データベースと接続し、テーブルの型情報を取得する

あるモジュール(ここでは DataSource モジュール)に、データベースとのコネクション(`connect`)を作ります。

```haskell
module DataSource
  ( connect
  ) where

import Database.HDBC.PostgreSQL (connectPostgreSQL, Connection)

connect :: IO Connection
connect = connectPostgreSQL "dbname=testdb"
```

次に、item テーブルの情報を先程作ったコネクションと Template Haskell を使って取得するモジュールを作ります。
Template Haskell のエラーや名前の衝突を避けるため、1テーブル1モジュールにするのが普通です。

```haskell
{-# LANGUAGE TemplateHaskell, MultiParamTypeClasses, FlexibleInstances #-}

module Item where

import Database.HDBC.Query.TH (defineTableFromDB)
import Database.HDBC.Schema.PostgreSQL (driverPostgreSQL)
import Database.Record.TH (derivingShow)

import DataSource (connect)

$(defineTableFromDB connect driverPostgreSQL "TUTORIAL" "item" [derivingShow])
```

以上によって、 item テーブルのレコードの型に対応した Haskell の型が自動生成されます。

この場合は、下の Item という型が作られます。

```haskell
data Item = Item
    { itemId   :: !Int32
    , itemName :: !String
    , price    :: !Int32
    } deriving (Show)
```

また、この他にも様々な補助関数が作られます。


### クエリを記述する

クエリを構築していきます。

今回は、「100円以下の商品の名前を取得する」というクエリ `lessThan100yen` を作ってみます。以下のようになります。

```haskell
module Query
    ( lessThan100yen
    ) where

import Database.Relational.Query

import Item (Item, item)
import qualified Item as I

lessThan100yen :: Relation () String
lessThan100yen = relation $ do
    i <- query item
    wheres $ i ! I.price' .<. value 100
    return (i ! I.itemName')
```

この `Relation p r` 型は `Show` クラスのインスタンスになっていて、 `show` すると作られた SQL を見ることができます。

```sh
$ ghci
Prelude> :l Query.hs
*Query> lessThan100yen
SELECT T0.item_name AS f0 FROM TUTORIAL.item AS T0 WHERE (T0.price < 100)
```


### クエリを発行する

作ったクエリを発行するには、以下のようにします。

```haskell
module Main where

import Database.Relational.Query (relationalQuery)
import Database.HDBC.Session (withConnectionIO, handleSqlError')
import Database.HDBC.Record.Query (runQuery)

import DataSource (connect)
import Query (lessThan100yen)

main :: IO ()
main = handleSqlError' $ withConnectionIO connect $ \conn -> do
    names <- runQuery conn (relationalQuery lessThan100yen) ()
    print names
```

先程作った `lessThan100yen` は、`runQuery` すると `IO [String]` 型になります。

実行してみます。

```sh
$ runghc main.hs
PostgreSQL: getFields: num of columns = 3, not null columns = [0,1,2]
PostgreSQL: getPrimaryKey: primary key = ["item_id"]
["orange"]
```

`["orange"]` と出力されているので、きちんと100円未満の商品を取得できていることがわかります。

\# "PostgreSQL: ..." というのは item テーブルの情報を取得したときのログです。