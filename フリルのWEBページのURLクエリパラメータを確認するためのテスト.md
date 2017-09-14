フリルのWEBページのURLに付与されていたパラメータを確認するためのテストです。  
テスト内容(フリルの例をここに挙げさせてもらいます。)：  
https://fril.jp/s?query=php&category_id=733&status=new&carriage=?  
↑フリルのWEBページのURLクエリパラメータを除外した場合には、表示された画面に影響を与えてしまうかどかのテストです。　　
  
実行結果：  
URLクエリパラメータを除外しても(正しく付与されていなくても)、表示されたWEBページ(下記の①)とURLに付与されたパラメータを除外する前のWEBページ(下記の②)が全く同じであるということがわかりました。  
①　https://fril.jp/s?query=php&category_id=733&status=new  
②　https://fril.jp/s?query=php&category_id=733&status=new&carriage=   
   
  
よって、 フリルページの中の「①商品画像」、「②商品名」、「③販売状況」、「④価格」、「⑤購入へのリンク」を  
この５つの要素の値を取得する前に、URLクエリパラメータに関するバリデーションが不要となります。  
（一部の例として、バリデーションを下記のように記載されております。）  

$url = "https://fril.jp/s?query={$key_words}";  
   if($category_id){  
     $url = $url . "&category_id={$category_id}";  
   }  
    if($book_status) {  
      $url = $url . "&status={$book_status}";  
   }  
  .........  
※↑上記のバリデーションは不要となります。  