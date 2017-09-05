# テーブル一覧  
  
## 図書情報テーブル・books  
・ID　id int pk/autoIncreament  
・ISN　book_isn varchar(20) unique  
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
  
  
## フリル検索情報テーブル・merukari_rules（ヤオ）  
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
  
  
## ラクマ検索情報テーブル・merukari_rules（周）  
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