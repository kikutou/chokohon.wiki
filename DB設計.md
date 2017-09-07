# テーブル一覧  
  
## 図書情報テーブル・books　　 
・ID　id int pk/autoIncreament  
・ISBN　book_isbn varchar(20) unique  
**・Asin　book_asin varchar(15) unique notnull（仕様変更20170906によって、図書情報テーブルにASINコードフィールドを追加する。）**  
・書名　book_name longtext  
・コメント　book_comment longtext    
・作成時間　created datetime default:now  
・更新時間　updated datetime  
・削除フラグ　del_flg　smallint default:0  
  
## メルカリ検索情報テーブル・merukari_rules  
・ID　id int pk/autoIncreament  
・図書ID　book_id int fk(books.id)  
・キーワード　key_words longtext  
・カテゴリID　category_id int  
・商品状態 book_status int  
・発送状況　delivery_id int  
・販売状況 sale_status int  
・作成時間　created datetime default:now  
・更新時間　updated datetime  
・削除フラグ　del_flg　smallint default:0         
  
  
## フリル検索情報テーブル・fril_rules（ヤオ）  
・ID　id int pk/autoIncreament  
・図書ID　book_id int fk(books.id)  
・キーワード　key_words longtext  
・カテゴリID　category_id int  
・商品状態 book_status int  
・発送状況　delivery_id int  
・販売状況 sale_status int  
・作成時間　created datetime default:now  
・更新時間　updated datetime    
・削除フラグ　del_flg　smallint default:0   
  
  
## ラクマ検索情報テーブル・rakuma_rules（周）  
・ID　id int pk/autoIncreament  
・図書ID　book_id int fk(books.id)  
・キーワード　key_words longtext  
・カテゴリID　category_id int  
・商品状態 book_status int  
・発送状況　delivery_id int  
・販売状況 sale_status int  
・作成時間　created datetime default:now  
・更新時間　updated datetime  
・削除フラグ　del_flg　smallint default:0  

DBの構築は完了しました、エクスポートファイルはこちらです。

file:///var/www/html/chukohon/Dump20170907.txt
