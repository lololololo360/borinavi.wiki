<input type="text" placeholder="enter address here" class="js--address"><input type="button" value="apply" class="js--apply" />
$(document).on('click', '.js--apply', function(){
  params.address = $('.js--address').val();
  $.getJSON(url, params, function(result){
    showResult(result);
  });
});