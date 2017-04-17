file list
style.css
===================
html, body {
	height: 100%;
}
body {
	font-family: "Helvetica Neue", Helvetica, Arial, Sans-Serif;
	font-size: 16px;
	margin: 0;
	padding: 0;
}
#map {
	height: 100%;
}
.notification {
	position: absolute;
	z-index: 100;
	bottom: 30px;
	left: 50%;
	width: 80%;
	padding: 10px 2%;
	margin-left: -42%;

	background: orange;
	color: #000;
	text-align: center;
	font-size: 12px;
	font-weight: bold;

	border: 1px solid #dd8500;
	-moz-border-radius: 3px;
	-webkit-border-radius: 3px;
	-o-border-radius: 3px;
	border-radius: 3px;
	box-shadow: 0 0 10px rgba(0,0,0,.3);
}
a {
	color: #0069D6;
}
a:hover,
a:focus {
	color: #0050A3;
}
.legendHeads {
    position: fixed;
    bottom: 0;
    left: 0;
    z-index: 999;
    background: #fff;
    width: 100%;
    padding: 15px;
    box-sizing: border-box;
}
.col-left, .col-right {
    float: left;
}

.col-left {
    padding-right: 15px;
}
.p-title {
    float: left;
    padding: 10px 5px;
}

.legends {
    display: inline-block;
    padding: 0 15px;
}

.img {
    float: left;
}
.spacer{display:table; height:10px; clear:both;}
====================
img.png


map.js
======================
(function() {

	window.onload = function() {

		// Creating a new map
		var map = new google.maps.Map(document.getElementById("map"), {
          center: new google.maps.LatLng(25.2256477,55.2867056),
          zoom: 12,
          mapTypeId: google.maps.MapTypeId.ROADMAP
        });
		// Creating the JSON data
		var json = [
		  {
			"title": "Head Office",
			"mapcontent": "<div class='col-left'><strong>Service Account</strong><br>641858671 (BS)<br><div class='spacer'></div><strong>Label 1</strong><br>Bur Dubai<br><div class='spacer'></div><strong>Label 2:</strong><br>Al Fahidi Area<br><div class='spacer'></div><strong>Status</strong><br>Active</div><div class='col-right'><strong>Base Bandwidth</strong><br> 50Mbps<br><div class='spacer'></div><strong>Tunnel Bandwidth</strong><br> 5Mb/s<br><div class='spacer'></div><strong>Product</strong><br> IDA+<br><div class='spacer'></div><a href='#'>Manage Account</a></div>",
			"lat": 25.240865,
			"lng": 55.264733,
			"type": "img/marker_ho.png",
			
		  },
		  {
			"title": "Business Super",
			"mapcontent": "<div class='col-left'><strong>Service Account</strong><br>641858671 (BS)<br><div class='spacer'></div><strong>Label 1</strong><br>Bur Dubai<br><div class='spacer'></div><strong>Label 2:</strong><br>Al Fahidi Area<br><div class='spacer'></div><strong>Status</strong><br>Active</div><div class='col-right'><strong>Base Bandwidth</strong><br> 50Mbps<br><div class='spacer'></div><strong>Tunnel Bandwidth</strong><br> 5Mb/s<br><div class='spacer'></div><strong>Product</strong><br> IDA+<br><div class='spacer'></div><a href='#'>Manage Account</a></div>",
			"lat": 25.220018,
			"lng": 55.269797,
			"type": "img/marker_bs.png",
		  },
		  {
			"title": "IDA+",
			"mapcontent": "<div class='col-left'><strong>Service Account</strong><br>641858671 (BS)<br><div class='spacer'></div><strong>Label 1</strong><br>Bur Dubai<br><div class='spacer'></div><strong>Label 2:</strong><br>Al Fahidi Area<br><div class='spacer'></div><strong>Status</strong><br>Active</div><div class='col-right'><strong>Base Bandwidth</strong><br> 50Mbps<br><div class='spacer'></div><strong>Tunnel Bandwidth</strong><br> 5Mb/s<br><div class='spacer'></div><strong>Product</strong><br> IDA+<br><div class='spacer'></div><a href='#'>Manage Account</a></div>",
			"lat": 25.210234,
			"lng": 55.272458,
			"type": "img/marker_ida.png",
			
		  },
		  {
			"title": "IP VPN",  
			"mapcontent": "<div class='col-left'><strong>Service Account</strong><br>641858671 (BS)<br><div class='spacer'></div><strong>Label 1</strong><br>Bur Dubai<br><div class='spacer'></div><strong>Label 2:</strong><br>Al Fahidi Area<br><div class='spacer'></div><strong>Status</strong><br>Active</div><div class='col-right'><strong>Base Bandwidth</strong><br> 50Mbps<br><div class='spacer'></div><strong>Tunnel Bandwidth</strong><br> 5Mb/s<br><div class='spacer'></div><strong>Product</strong><br> IDA+<br><div class='spacer'></div><a href='#'>Manage Account</a></div>",
			"lat": 25.219821,
			"lng": 55.2604123,
			"type": "img/marker_ipvpn.png"
		  }
		  
		]
	var htmlRender = '';
	for ( var key in json ) {
	  htmlRender += '<div class="legends"><div class="img"><img src="'+json[key].type+'"></div><div class="p-title">' + json[key].title + '</div></div>';
	  document.getElementById("legendHeads").innerHTML=htmlRender;	  
	}

		
		// Creating a global infoWindow object that will be reused by all markers
		var infoWindow = new google.maps.InfoWindow();

		// Looping through the JSON data
		for (var i = 0, length = json.length; i < length; i++) {
			var data = json[i],
				latLng = new google.maps.LatLng(data.lat, data.lng);

			// Creating a marker and putting it on the map
			var marker = new google.maps.Marker({
				position: latLng,
				icon: data.type,
				map: map,
				

				title: data.title
			});

			// Creating a closure to retain the correct data, notice how I pass the current data in the loop into the closure (marker, data)
			(function(marker, data) {

				// Attaching a click event to the current marker
				google.maps.event.addListener(marker, "click", function(e) {
					infoWindow.setContent(data.mapcontent);
					infoWindow.open(map, marker);
				});


			})(marker, data);

		}
		

	}

})();
======================
map.html
=================
<!DOCTYPE html>
<html>
  <head>
    <title>Custom Markers</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <meta charset="utf-8">

<link rel="stylesheet" href="css/style.css">
  </head>
  <body>

	<div id="map" class="mapContainer" ></div>
	<div class="legendHeads" id="legendHeads">
	
	</div>
	<script src="http://maps.googleapis.com/maps/api/js?key=AIzaSyDX-6ZAspxTrtZknORO335Ist8cGKze4tI&callback=false"></script>
	<script src="js/map.js"></script>
  </body>
</html>
================



