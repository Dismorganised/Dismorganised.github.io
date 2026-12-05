<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset ="UTF-8">
	<meta http-equiv="X-UA-Compatible" content="IE=edge">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title> Cleevewood Garage </title>
	<link rel="stylesheet" href="style.css">
</head>
<body>
<div id="quickbar">
	<div id="quickrow">
		<div class="col">
			<img src="images/logo.png" class="logo">
			<h2> Cleevewood Garage</h2>
			<h3> MOTs and Repairs </h3>
		</div>
		<div class="col">
			<h2> Address </h2>
			<p> Cleevewood Road, <br>  Downend, <br> Bristol, <br> BS16 2SF </p>
			<p><span>What3Words:</span> ///ends.known.union </p>
		</div>
		<div class="col">
			<h2> Contact </h2>
			<p> <span>Email:</span> contact@cleevewoodgarages.co.uk <br> <span>Phone:</span> (telephone number)</p>
		</div>
	</div>
</div>
<div id="navbar">
	<nav>
	<ul id="sidemenu">
		<li><a href="#splashpage">Home</a></li>
		<li><a href="#about">About</a></li>
		<li><a href="#services">Services</a></li>
		<li><a href="#contact">Contact</a></li>
		<svg id="close" width="100" height="50" xmlns="http://www.w3.org/2000/svg" onclick="closemenu()"> <!-- close Icon -->
		<defs>
				<marker id="circle" markerWidth="8" markerHeight="8" refx="5" refy="5">
				<circle cx="5" cy="5" r="0.5" fill="white">
				</marker>
		</defs>
		<line x1="40" y1="10" x2="70" y2="40" stroke="white" stroke-width="8" marker-start="url(#circle)" marker-end="url(#circle)"/>
		<line x1="40" y1="40" x2="70" y2="10" stroke="white" stroke-width="8" marker-start="url(#circle)" marker-end="url(#circle)"/>
		</svg>
	</ul>
	<svg id="menu" width="100" height="50" xmlns="http://www.w3.org/2000/svg" onclick="openmenu()"> <!-- Menu Icon -->
		<defs>
				<marker id="circle" markerWidth="8" markerHeight="8" refx="5" refy="5">
				<circle cx="5" cy="5" r="0.5" fill="white">
				</marker>
		</defs>
		<line x1="25" y1="15" x2="75" y2="15" stroke="white" stroke-width="8" marker-start="url(#circle)" marker-end="url(#circle)"/>
		<line x1="25" y1="30" x2="75" y2="30" stroke="white" stroke-width="8" marker-start="url(#circle)" marker-end="url(#circle)"/>
		<line x1="25" y1="45" x2="75" y2="45" stroke="white" stroke-width="8" marker-start="url(#circle)" marker-end="url(#circle)"/>
	</svg>
	
	
	</nav>
</div>
<div id="splashpage">
	<div id="row">
		<div class="col">
			<h1> Quality Repairs, Decades of Experience. </h1>
			<h3> bank on your brakes, without breaking the bank</h3>
		</div>
		<div class="col">
			<h3> Your vehicle is your freedom, your job security, <br> and a vital part of the family. Trust it to people that <span> understand </span></h3>
			<h1> Call Today, and Get Back on the Road!</h1>
		</div>
	</div>
</div>

<div id="about">
	<h1> About Us</h1>
	<div id="abcol">
		<div class="abrow">
			<h2> Who We Are </h2>
			<p> A team of mechanics with decades of industry experience, we live and breathe cars. From our beginnings as classic car specialists, we've built a loyal customer base who depend on us for services, repairs, MOTs, or expert consultations. With a careful commitment to quality parts-sourcing and a deep respect for everything from starter mopeds to classic muscle cars, we've been making sure the rubber meets the road. </p>
		</div>
		<div>
		<a href="#Contact" class="btn">Contact Us!</a>
		</div>
		<div class="abrow">
		<div id="gridbox">
		<h2>Meet The Team </h2>
			<h3> Justin Searle </h3>
			<h3> Conor Macleod </h3>
			<div class="abtimg">
			<img src="images/silhouette.png">
			</div>
			<div class="abtimg">
			<img src="images/silhouette.png">
			</div>
			<div class="bio">
			<p> A veteran mechanic, Justin has been fixing vehicles since he was old enough to hold a spanner. With experience at parts sourcing, decades in car repairs, and thousands of MOTs completed, Justin treats every car he works on like his prized Ford Fiesta XR2.</p>
			</div>
			<div class="bio">
			<p>You're both going to have to submit a bio because I'm doing my best here, goddamn. Something something they love cars and they should work on yours? Humanise them!</p>
			</div>
		</div>
		</div>
	</div>
</div>

<div id="services">
</div>

<div id="contact">
	<div class="copyright">
	<p>Copyright ©2026 Morgan Searle. </p>
	</div>
</div>
</body>

<script>
var sidemenu = document.getElementById("sidemenu");


function openmenu(){
	sidemenu.style.right = "0";
	
}

function closemenu() {
	sidemenu.style.right = "-200px";
}

</script>
</html>
