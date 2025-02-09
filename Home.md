Welcome to the pamel_slots wiki!

monetize.js

Track User Clicks and allow for quota before credit purchase prompt.

```
<h4 id=credits style='position:absolute;float:right;margin:4px;background:rgba(0,0,0,0.7);color:white;' ></h4>

	<script src=https://mngz47.github.io/F-Snake/rr/api.js ></script>
    <script src=https://mngz47.github.io/F-Snake/rr/cookie.js ></script>
    <script src=https://mngz47.github.io/F-Snake/rr/payfast.js ></script>
    <script src=https://mngz47.github.io/pamel_slots/rr/monetize.js ></script>

<div id=start style="position: absolute;background-color:rgba(0,0,0,0.7);width:100%;height:100%;z-index:1000;" >
   <h6>Buy Credits:</h6>
   <div style='margin-top:200px;' ><input type=number id=credits value=40 placeholder=credits /><button onclick='monetize_purchase(e("credits").value);return false;' >buy</button></div>

<div id=menu ></div>

<script>

	var menu = 
	    [ 
		"F-Snake",
	      "pamel_slots",
	      "travis-slot-machine",
	      "HangMan",
		    "Slot-Machine",
	      "mia-slot-machine"
	    ];


var menu_index = 0;

				function serve_menu(name){
				var res = sendreq(name+"/meta.json");
					res.onload = function(){

					if(res.responseText){
						alert(res.responseText);
			let jsonData = JSON.parse(res.responseText);
			
e('menu').innerHTML += '<a class=block href='+jsonData["run"]+' ><img src='+jsonData["cover_image"]+' width=200px />'+jsonData["title"]+'</a>';

if(menu_index<menu.length){
serve_menu( menu[menu_index]);
menu_index+=1;
}
					}	
					};
			
	}
serve_menu(menu[menu_index]);
				
</script>


</div>
   <script>
      toggle(e("start"));
   </script>

```
