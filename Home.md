Welcome to the pamel_slots wiki!

monetize.js

Track User Clicks and allow for quota before credit purchase prompt.

```
<h4 id=credits style='position:absolute;float:right;margin:4px;background:rgba(0,0,0,0.7);color:white;' >CREDITS: "+credits+"</h4>

<div id=start style="position: absolute;background-color:rgba(0,0,0,0.7);width:100%;height:100%;z-index:1000;" >
   <h4>Credits:</h4>
   <div style='margin-top:200px;' ><input type=number id=credits value=40 placeholder=credits /><button onclick='monetize_purchase(e("credits").value);return false;' >buy</button></div>
</div>
   <script>
      toggle(e("start"));
   </script>


    <script src=https://mngz47.github.io/F-Snake/rr/api.js ></script>
    <script src=https://mngz47.github.io/F-Snake/rr/cookie.js ></script>
    <script src=https://mngz47.github.io/F-Snake/rr/payfast.js ></script>
    <script src=https://mngz47.github.io/pamel_slots/rr/monetize.js ></script>

```
