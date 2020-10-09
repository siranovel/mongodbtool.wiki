crtzipfdist
===========
Zipf分布表の作成する

* 使い方  
  $ crtzipfdist CommonsMath3ModulePath numberOfElements exponent | mongoDBurl  

* テーブルの型  
  DataBase名:distdb  
  コレクション名:zipfinv  

  |カラム名|型     |
  |--------|-------|
  |_id     |ID     |
  |elm     |double |
  |exponent|double |
  |p       |double |
  |zipf    |double |
  
* クラス図  
![crtzipfdist](https://github.com/siranovel/mongodbtool/blob/master/images/pkgCrtZipfDist.jpg)

* シーケンス図  
![crtzipfdist](https://github.com/siranovel/mongodbtool/blob/master/images/sdCrtZipfDist.jpg)
