<!DOCTYPE html>
<html>
<head>
  <meta http-equiv="Content-type" content="text/html;charset=utf-8">
  <meta name="MobileOptimized" content="width">
  <meta name="HandheldFriendly" content="true">
  <meta name="viewport" content="width=device-width">
  <link rel="stylesheet" type="text/css" href="/gollum/assets/app-309be032396e783b13a47df58f389b7c8e11c2b2d42640560b874f677c25f6e5.css" media="all">
  <link rel="stylesheet" type="text/css" href="/gollum/assets/print-512498c368be0d3fb1ba105dfa84289ae48380ec9fcbef948bd4e23b0b095bfb.css" media="print">

  

  <h1 class="header-title text-center text-md-left pt-4">
    NID1020 DAT - EL125
  </h1>


<ul>
<li><p>accessoires please read at page <a class="internal present" href="/Network-dat/RFID-dat/125khz-dat/125khz-dat.md">125khz-dat</a></p></li>
<li><p><a href="https://www.electrodragon.com/product/125khz-rfid-long-distance-module-40cm-serial/">product link - 125Khz RFID Long Distance Reader Module, 40CM, UART [Kit]</a></p></li>
<li><p>card and accessories link - <a href="https://www.electrodragon.com/?s=125khz&amp;post_type=product">https://www.electrodragon.com/?s=125khz&amp;post_type=product</a></p></li>
</ul>

<h2><a class="anchor" id="notice" href="#notice"></a>Notice:</h2>

<p><strong>Notice demo video shows the BEST ideal setup</strong>, different setup can not get the same good result. Read more details in our wiki instructions.</p>

<p><strong>Please ONLY use with high quality cards</strong>, if you use other cards, it may not work as expected distance.</p>

<h2><a class="anchor" id="pin-definitions" href="#pin-definitions"></a>pin definitions</h2>

<table>
<thead>
<tr>
<th>pin</th>
<th>name</th>
<th>note</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>antenna 1</td>
<td><strong>MUST CONNECT</strong></td>
</tr>
<tr>
<td>2</td>
<td>antenna 2</td>
<td><strong>MUST CONNECT</strong></td>
</tr>
<tr>
<td>3</td>
<td>high-level election serial port, low-level selection of Wigan,</td>
<td><strong>THIS MUST SELECT</strong></td>
</tr>
<tr>
<td>4</td>
<td>buzzer output, no card low, a card output 2.7k square wave</td>
<td></td>
</tr>
<tr>
<td>5</td>
<td>Serial TX output or Wigan 26 data D1</td>
<td>data out</td>
</tr>
<tr>
<td>6</td>
<td>Wigan 26 data D0</td>
<td></td>
</tr>
<tr>
<td>7</td>
<td>reset terminal, active low to repeat reading</td>
<td></td>
</tr>
<tr>
<td>8</td>
<td>ground</td>
<td><strong>MUST CONNECT</strong></td>
</tr>
<tr>
<td>9</td>
<td>power supply</td>
<td><strong>MUST CONNECT</strong></td>
</tr>
</tbody>
</table>

<ul>
<li>pin 1/2 antenna </li>
<li>pin 3 data type output selection, normally put to VCC</li>
<li>pin 5 tx output data</li>
<li>pin 8/9 power supply </li>
</ul>

<h2><a class="anchor" id="read-info" href="#read-info"></a>read info</h2>

<ul>
<li>baudrate 9600</li>
<li>EL125 tag read:  02 30 44 30 30 36 36 37 38 38 36 95 03 </li>
<li>EM4100 tag read: 02 32 37 30 30 39 44 41 36 43 45 D2 03 </li>
<li>test2:           02 30 39 30 30 37 43 42 32 43 30 07 03 </li>
</ul>

<h3><a class="anchor" id="arduino" href="#arduino"></a>Arduino</h3>

<ul>
<li>Use software serial pin 6/7, connect RFID TX data pin to Arduino RX pin 6 or 7</li>
<li><p>Module output selection pin should set to High for serial output</p></li>
<li><p>To avoid interferences, use different power supply for RFID and arduino, but connect share common ground GND</p></li>
</ul>

<h2><a class="anchor" id="checklist" href="#checklist"></a>checklist</h2>

<ul>
<li>make sure there are not other metal materials too close to them, in case to avoid the interferences, which means you may need to clean up your table. </li>
<li>Power supply 5V / GND, use a pure AA *2 battery in case (100% reliable)</li>
<li>hook pin 3 to 5V, and try to read serial data out from pin 5 TX</li>
</ul>

<h2><a class="anchor" id="demo-code" href="#demo-code"></a>demo code</h2>

<ul>
<li><a href="https://w.electrodragon.com/w/Category:EL125">https://w.electrodragon.com/w/Category:EL125</a></li>
<li>or Arduino demo code here: <a href="https://github.com/Edragon/arduino-main2/tree/main/0-BSP/NID/NID1020-EL-125">https://github.com/Edragon/arduino-main2/tree/main/0-BSP/NID/NID1020-EL-125</a>
</li>
</ul>

<h2><a class="anchor" id="demo-video" href="#demo-video"></a>demo video</h2>

<ul>
<li><a href="https://www.youtube.com/watch?v=9gzx0SZKJYE">https://www.youtube.com/watch?v=9gzx0SZKJYE</a></li>
<li>Test result is 20cm thin card, and 14cm key tag.: <a href="https://twitter.com/electro_phoenix/status/1001781336393175041">https://twitter.com/electro_phoenix/status/1001781336393175041</a>
</li>
</ul>

<h2><a class="anchor" id="ref" href="#ref"></a>Ref</h2>

<ul>
<li><p>legacy wiki page <a href="https://w.electrodragon.com/w/EL125_HDK">https://w.electrodragon.com/w/EL125_HDK</a></p></li>
<li><p>more questions check at the - <a class="internal present" href="/Board-dat/NID/NID1020-DAT/NID1020-faq-dat.md">NID1020-faq-dat</a> page</p></li>
<li><p><a class="internal present" href="/Network-dat/RFID-dat/125khz-dat/125khz-dat.md">125khz-dat</a> - <a class="internal present" href="/Network-dat/RFID-dat/rfid-dat.md">rfid-dat</a></p></li>
<li><p><a class="internal absent" href="/NID1020">NID1020</a></p></li>
</ul>

	      </div>
          <div id="wiki-sidebar" class="Box Box--condensed float-md-left col-md-3">
	        <div id="sidebar-content" class="gollum-markdown-content markdown-body px-4">
	          <p><div class="toc"><div class="toc-title">Table of Contents</div><ul><li><ul><li><a href="#notice">Notice:</a></li><li><a href="#pin-definitions">pin definitions</a></li><li><a href="#read-info">read info</a><ul><li><a href="#arduino">Arduino</a></li></ul></li><li><a href="#checklist">checklist</a></li><li><a href="#demo-code">demo code</a></li><li><a href="#demo-video">demo video</a></li><li><a href="#ref">Ref</a></li></ul></li></ul></div></p>

<p><a href="https://www.electrodragon.com" rel="nofollow">https://www.electrodragon.com</a></p>

	        </div>
	      </div>
	    </div>
	  </div>


	</div>


	<div id="footer" class="pt-4">
		  <p id="last-edit"><div class="dotted-spinner hidden"></div> <a id="page-info-toggle" data-pagepath="Board-dat/NID/NID1020-DAT/NID1020-DAT.md">When was this page last modified?</a></p>
	</div>


</div>

<form name="rename" method="POST" action="/gollum/rename/Board-dat/NID/NID1020-DAT/NID1020-DAT.md">
  <input type="hidden" name="rename"/>
  <input type="hidden" name="message"/>
</form>

</div>
</div>
<script defer src="https://static.cloudflareinsights.com/beacon.min.js/vcd15cbe7772f49c399c6a5babf22c1241717689176015" integrity="sha512-ZpsOmlRQV6y907TI0dKBHq9Md29nnaEIPlkf84rnaERnq6zvWvPUqr2ft8M1aS28oN72PdrCzSjY4U6VaAw1EQ==" data-cf-beacon='{"version":"2024.11.0","token":"e65088aab92a4ba28637da91aac160d6","r":1,"server_timing":{"name":{"cfCacheStatus":true,"cfEdge":true,"cfExtPri":true,"cfL4":true,"cfOrigin":true,"cfSpeedBrain":true},"location_startswith":null}}' crossorigin="anonymous"></script>
</body>
</html>
