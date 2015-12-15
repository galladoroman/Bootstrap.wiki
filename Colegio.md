```html
<!doctype html>
<html lang="es">
<head>
	<meta charset="UTF-8">
	<title>Colegio</title>
	<meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
	
	<style>

	/*Barra buscar*/
		.buscar{
			background-color: #2f506c;
			height: 54px;
		}

		.form-group{
 		 	display:inline-block;
 		 	vertical-align: middle;
 		 	margin-bottom: 0;
 		 }

 		 .search-form{
 		 	padding: 10px 0px;
 		 }

 		 .btn-theme{
 		 	margin-right: 15px;
 		 }
 	/*Fin barra buscar*/
 	
 	/*College Green*/
 		.header-main{
 			padding:30px 0px;
 			height:111.85px;
 		}	 

 		.menu-top{
 			list-style: outside  none none;
 			margin:0px;
 			padding:0px;
 			text-align: right;
 		}

 		.menu-top li{
 			list-style: outside  none none;
 			float:left;
 			font-size: 13px;
 			font-family: "open sans"
 		}

		.navbar-right{
			margin-right: 15px;
		}

		.contact{
			margin-top: 10px;

		}

		.contact p{
			float:left;
			margin-right:20px;
			font-size: 13px;
		}

		.separacionlihome{
			margin-right:10px;
			font-size: 14px;
		}
	/*Navegacion*/

		.navegacion{
			background-color: #6091Ba;
			height: 55px;
			margin-bottom: 30px;
		}
		
		.quitarcolor {
			margin-top:11px;
    		color: #FFF;
    		background-color: #6091ba;
    		border:0px;
		}
				
		
		
	/*Carrusel*/
		 .alturacarrusel{
 		 	height: 250px;
 		 	margin-bottom: 30px;
		}

		.carousel-inner > .item > img,
 		.carousel-inner > .item > a > img {
     		 width: 70%;
     		 margin: auto;
 		 }

 	/*WHY COLLEGE*/
 		 
 		 .anchowhy{
 		 	height:135.133px;
 		 	background-color:#444;
 		 	color:#fff;
 		 	margin-bottom: 30px;
 		 }

 		 .anchoh1{
 		 	margin-top: 0px;
 		 	color: #fff;
 		 	padding: 15px;
 		 }
 		 
 		 .margen{
 		 	margin-top: 30px;
 		 	padding: 10px 30px;
 		 	font-size: 20px;
 		 }
 	/*Latest New*/

 		.margen0{
 			margin: 0px;
 			padding: 0px;
 		}
 		.colorf5{
 			background-color: #F5F5F5;
 			width: 970px;
 			margin-left: -15px;
 		}

 		.paddingh3{
 			padding:15px;
 		}
 		
 	/*Events*/
 	
 		.colorfondoevents{
 			background-color: #F5F5F5;
 			margin-top: 30px;
 		}	

 		.enlinea{
 			display: inline-block;
 			float: left;
 		}

 		.enlinea2{
 			float:left;
 		}

 		/* .row{
			border:1px solid black;
		}*/
		
	</style>

</head>

<body>

<div class="container">
<!--Inicio Barra buscar -->
	<div class="row buscar">
		<div class="col-md-6">
			
		</div>
		<form class="pull-right search-form" role="search">
			<div class="form-group">	
			 <input class="form-control" type="text" placeholder="Search the site..."></input>
			</div>
			 <button class="btn btn-theme" type="submit">Go</button>
		</form>
	</div>
<!--Fin barra buscar-->

<!--Inicio barra home-->
	<div class="row header-main">
		<div class="col-md-4">
			<img src="http://themes.3rdwavemedia.com/college-green/1.5.2/assets/images/logo.png">
		</div>
		<div class="col-md-8">
			<div class="row">
				<div class="col-md-12">
			
					<ul class="menu-top navbar-right">
                        <li class="separacionlihome"><a href="index.html">Home</a></li>
                        <li class="separacionlihome"><a href="faq.html">FAQ</a></li>
                        <li class="separacionlihome"><a href="contact.html">Contact</a></li>
           			 </ul>
            	</div>
        	</div>
            <div class="pull-right contact">
                       <p class="phone">Call Us Today 0800 0123 4567</p>
                       <p class="email">Enquire@website.com</p>        
			
			</div>
		</div>
	</div>
<!--Fin barra home	
<!--Inicio Navegacion-->

		<div class="row navegacion">
			<div class="col-md-12">
				<button type="button" class="btn btn-primary quitarcolor">Home</button>
				<button type="button" class="btn btn-primary quitarcolor">Courses</button>
				<button type="button" class="btn btn-primary quitarcolor">News</button>
				<button type="button" class="btn btn-primary quitarcolor">Events</button>
				<button type="button" class="btn btn-primary quitarcolor">Pages</button>
				<button type="button" class="btn btn-primary quitarcolor">Shortcodes</button>
				<button type="button" class="btn btn-primary quitarcolor">Contact</button>
			</div>
		
		</div>
		
<!--Inicio carrusel-->		
	
	<div class="row" >
		<div class="col-md-12 alturacarrusel">
			<div id="myCarousel" class="carousel slide alturacarrusel" data-ride="carousel">
    <!-- Indicators -->
  			  <ol class="carousel-indicators">
     			 <li data-target="#myCarousel" data-slide-to="0" class="active"></li>
      			 <li data-target="#myCarousel" data-slide-to="1"></li>
			     <li data-target="#myCarousel" data-slide-to="2"></li>
			     <li data-target="#myCarousel" data-slide-to="3"></li>
			   </ol>

    <!-- Wrapper for slides -->
			    <div class="carousel-inner" role="listbox">
			      <div class="item active">
			        <img src="http://themes.3rdwavemedia.com/college-green/1.5.2/assets/images/logo.png" alt="Chania" width="460" height="345">
			      </div>
			
			      <div class="item">
			        <img src="http://themes.3rdwavemedia.com/college-green/1.5.2/assets/images/logo.png" alt="Chania" width="460" height="345">
			      </div>
			    
			      <div class="item">
			        <img src="http://themes.3rdwavemedia.com/college-green/1.5.2/assets/images/logo.png" alt="Flower" width="460" height="345">
			      </div>
			
			      <div class="item">
			        <img src="http://themes.3rdwavemedia.com/college-green/1.5.2/assets/images/logo.png" alt="Flower" width="460" height="345">
			      </div>
			    </div>

    <!-- Left and right controls -->
			    <a class="left carousel-control" href="#myCarousel" role="button" data-slide="prev">
			      <span class="glyphicon glyphicon-chevron-left" aria-hidden="true"></span>
			      <span class="sr-only">Previous</span>
			    </a>
			    <a class="right carousel-control" href="#myCarousel" role="button" data-slide="next">
			      <span class="glyphicon glyphicon-chevron-right" aria-hidden="true"></span>
			      <span class="sr-only">Next</span>
			    </a>
 			 </div>
		</div>
	</div>
<!--fIN CARRUSEL-->
<!--iNICIO wHY COLLEGE gREEN-->

	<div class="row anchowhy">
		<div class="col-md-9">
			<h1 class="anchoh1">Why College green</h1>
			<h5>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Sapiente, accusantium, numquam, perspiciatis, debitis ratione adipisci hic illum nam dolorem dolor sunt veritatis quam atque magni dolorum porro consequuntur itaque sed!</h5>
		</div>
		<div class="col-md-3">
			 <button type="button" class="btn btn-primary margen">Apply Now</button>
		</div>
	</div>	
<!--Fin WHY COLLEGE GREEN-->

<!--Latests New-->


	<div class="colorf5">
		<div class="row">
			<div class="col-md-12">
				<div><h3 class="paddingh3">Lastest News</h3></div>
			</div>
		</div>
		
			<div class="row">
				<div class="col-md-4">
					<div class="row">
						<div class="col-md-6">
							<img src="http://themes.3rdwavemedia.com/college-green/1.5.2/assets/images/news/news-thumb-1.jpg">
						</div>

						<div class="col-md-6 margen0">
							<h4 class="">Phasellus scelerisque metus</h4>
							<h5>Suspendisse purus felis, porttitor quis sollicitudin sit amet, elementum et tortor. Praesent lacinia magna in malesuada vestibulum. Pellentesque urna libero.</h5>
						</div>
					</div>
				</div>

				<div class="col-md-4">
					<div class="row">
						<div class="col-md-6">
							<img src="http://themes.3rdwavemedia.com/college-green/1.5.2/assets/images/news/news-thumb-2.jpg">
						</div>

						<div class="col-md-6 margen0">
							<h4 class="">Morbi at vestibulum turpis</h4>
							<h5>Nam feugiat erat vel neque mollis, non vulputate erat aliquet. Maecenas ac leo porttitor, semper risus condimentum, cursus elit. Vivamus vitae libero tellus.</h5>
						</div>
					</div>
				</div>

				<div class="col-md-4">
					<div class="row">
						<div class="col-md-6">
							<img src="http://themes.3rdwavemedia.com/college-green/1.5.2/assets/images/news/news-thumb-3.jpg">
						</div>

						<div class="col-md-6 margen0">
							<h4 class="">Aliquam id iaculis urna</h4>
							<h5>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Etiam bibendum mauris eget sapien consectetur pellentesque. Proin elementum tristique euismod</h5>
						</div>
					</div>
				</div>
		</div>	
	</div>

<!--fin lastest new-->

	<div class="row colorfondoevents">
		<div class="col-md-3">
			<h1>Events</h1>
				<div class="row">
					<div class="col-md-3">
						<p>Sep</p>
						<p>18</p>
					</div>
					<div class="col-md-9">
						<p>Open day</p>
						<p>10am a 18pm</p>
						<p>East Camp</p>
					</div>
				</div>
				<div class="row">
					<div class="col-md-3">
						<p>Sep</p>
						<p>06</p>
					</div>
					<div class="col-md-9">
						<p>E-Learning at College Green</p>
						<p>10am a 16pm</p>
						<p>Learning center</p>
						
					</div>
				</div>

				<div class="row">
					<div class="col-md-3">
						<p>Jun</p>
						<p>23</p>
					</div>
					<div class="col-md-9">
						<p>Career Fair</p>
						<p>09.45am a 16pm</p>
						<p>Library</p>
						
					</div>
				</div>

				<div class="row">
					<div class="col-md-3">
						<p>May</p>
						<p>17</p>
					</div>
					<div class="col-md-9">
						<p>Science Seminar</p>
						<p>14am a 18pm</p>
						<p>Library</p>
						
					</div>
				</div>

		</div>
	

	
		<div class="col-md-6">
			<h1>Course finder</h1>
			
				<p class="enlinea"><input list="superheroes" name="list" placeholder="Introduzca el valor"/></p>
				<datalist id="superheroes">
			    <option  value="Iron Man">
			    <option  value="The Hulk">
				</datalist>
				
				<p class="enlinea2"><input type="text" placeholder="Búsqueda palabras"></p>
				<button class="btn btn-theme" type="submit">Lupa</button>

				<h1>Video Tour</h1><video width="460" height="240" controls>
			    <source src="http://www.w3schools.com/HTML/movie.mp4" type="video/mp4">
 		    	 <source src="movie.ogg" type="video/ogg">
				  Your browser does not support the video tag.
				</video>

				<h6>Aenean feugiat a diam tempus sodales. Quisque lorem nulla, ultrices imperdiet malesuada at, suscipit vel lorem. Nulla dignissim nisi ac aliquet semper.</h6>
			
		</div>
				


		<div class="col-md-3">
			<div class="row colorfondoevents">
				<div class="col-md-12">
					<h1>Quick Links</h1>
					<h5>E-Learnig Portal</h5>					
					<h5>Gallery</h5>					
					<h5>Job vacancies</h5>
					<h5>Contact</h5>
				</div>
			</div>
			
			<div class="row colorfondoevents">
				<div class="col-md-12">
					<h1>Testimonial</h1>
					<h5>I’m very happy interdum eget ipsum. Nunc pulvinar ut nulla eget sollicitudin. In hac habitasse platea dictumst. Integer mattis varius ipsum, posuere posuere est porta vel. Integer metus ligula, blandit ut fermentum a, rhoncus in ligula. Duis luctus</h5>	
				</div>
			</div>

		</div>
	</div>			

	<div class="row">
		div.col
	</div>

			
</div>
http://wrapbootstrap.com/preview/WB0NSRT37
</body>
</html>
```