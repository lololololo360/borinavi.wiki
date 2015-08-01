<!DOCTYPE html> <html> <head> <meta charset="utf-8" /> <title>ぼりなび Webサービス</title> <link rel="stylesheet" type="text/css" href="css/bootstrap.min.css"> <link rel="dns-prefetch" href="//fonts.googleapis.com" /> <link rel="dns-prefetch" href="//code.jquery.com" /> <link rel="stylesheet" href="./css/animate.css" /> <script src="https://code.jquery.com/jquery-1.11.2.min.js"></script> <script src="js/bootstrap.min.js"></script> <script type="text/javascript" src="js/bootstrap-progressbar.min.js"></script> <style type="text/css"> body { font-size: 18px; } </style> </head> <body>
  <div style="width: 100%">
      <h1>ぼりなび Webサービス</h1>
      <br><br>
      <label class="label label-info">検索ワード</label>
      <input type="text" class="js--address">
<input type="button" value="検索" class="js--apply" />
      <br><br>
      <div class="progress">
      </div>
  <script>
(function(){
     var url = 'http://api.gnavi.co.jp/RestSearchAPI/20150630/?callback=?';
     var params = {
          keyid: '7d0c35dc79380957efda04aa97a16c36',
          format: 'json',
          address: ''
     };
  $(document).ready(function(){
    
    $("button").click(function () {
      $("pp").show();
    });
  });
var showResult = function(result){
     if ( result.total_hit_count > 0 ) {
         var res = '';
         for ( var i in result.rest ){
                         var span = 'span' + i;
                           $("#result").append('<div id="' + span + '">');
                           $("#result div:last").append('<table class="table table-striped table-bordered"></table>');
                           $("#result div:last table:last").append('<tr></tr>');
                           $("#result div:last table:last tr:last").append('<th style="width:5%;"><FONT size="2">ぼったくり登録</FONT></th><th style="width:5%;"><FONT size="2">評価</FONT></th><th style="width:5%;"><FONT size="2">店舗ID</FONT></th><th style="width:15%;"><FONT size="2">店舗名</FONT></th><th style="width:15%;"><FONT size="2">電話番号</FONT></th><th style="width:15%;"><FONT size="2">住所</FONT></th><th style="width:10%;"><FONT size="2">営業時間</FONT></th><th style="width:35%;"><FONT size="2">画像</FONT></th>');
                           $("#result div:last table:last").append('<tr></tr>');
                           $("#result div:last table:last tr:last").append('<td><FONT size="2"><input type="button" value="　登録　" class="js-regitst" /></FONT></td>');
                           $("#result div:last table:last tr:last").append('<td><FONT size="2"><input type="text" value="2" /></FONT></td>');
                           $("#result div:last table:last tr:last").append('<td><FONT size="2">' + result.rest[i].id + '</FONT></td>');
                           $("#result div:last table:last tr:last").append('<td><FONT size="2">' + result.rest[i].name + '</FONT></td>');
                           $("#result div:last table:last tr:last").append('<td><FONT size="1">' + result.rest[i].tel + '</FONT></td>');
                           $("#result div:last table:last tr:last").append('<td><FONT size="1">' + result.rest[i].address + '</FONT></td>');
                           $("#result div:last table:last tr:last").append('<td><FONT size="1">' + result.rest[i].opentime + '</FONT></td>');
                           $("#result div:last table:last tr:last").append('<img src="' + result.rest[i].image_url.shop_image1 + '" style="width:100%">');
                           if((i+1) % 2 == 1){
                               $("#"+span).addClass('fadeInLeftBig animated').one('webkitAnimationEnd mozAnimationEnd MSAnimationEnd oanimationend animationend', function(){
                                   $(this).removeClass();
                               }).css("animation-delay", i/5 + "s");
                           }else{
                               $("#"+span).addClass('fadeInRightBig animated').one('webkitAnimationEnd mozAnimationEnd MSAnimationEnd oanimationend animationend', function(){
                                   $(this).removeClass();
                               }).css("animation-delay", i/5 + "s");
                           }
         }
      } else {
           alert( '検索結果が見つかりませんでした。' );
      }
}
$(document).on('click', '.js--apply', function(){
     params.address = $('.js--address').val();
     $.getJSON(url, params, function(result){
       showResult(result);
     });
});
$(document).on('click', '.js-regitst', function(){
   alert("test");
});
})(jQuery);
  </script>
    <ul id="location"></ul>
    <div id="result"></div>
</div>
	</body>
</html>