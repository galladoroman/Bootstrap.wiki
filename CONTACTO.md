```html
<!DOCTYPE html>
<html lang="es">
<head>
  <title>Blog</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link href='https://fonts.googleapis.com/css?family=Lato:300,400' rel='stylesheet' type='text/css'>
  <link href='https://fonts.googleapis.com/css?family=Abel' rel='stylesheet' type='text/css'>
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
  <link rel="stylesheet" href="./assets/styles/bootstrap.css">
  <link rel="stylesheet" href="./assets/styles/estilo.css">
</head>
<body>
<!--Navegacion:Start-->
<!-- Fixed-top deja el menu arriba-->
<nav class="navbar navbar-default navbar-fixed-top" role="navigation">
	<div class="navbar-header">
		<button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
			<span class="sr-only"></span>
			<span class="icon-bar"></span>
			<span class="icon-bar"></span>
			<span class="icon-bar"></span>
		</button>
		<a class="navbar-brand" href="index.html">Logo</a>
	</div>
	<div class="navbar-collapse collapse">
	<!--navbar right coloca los botones a la derecha-->
		<ul class="nav navbar-nav">
			<li ><a href="index.html">Inicio</a></li>
			<li><a href="blog.html">Blog</a></li>
			<li><a href="clientes.html">Clientes</a></li>
			<li class="active"><a href="contacto.html">Contacto</a></li>
			<li class="dropdown">
				<a href="#" class="dropdown-toggle" data-toggle="dropdown">Redes sociales<b class="caret"></b></a>
				<ul class="dropdown-menu">
				<!--Active señala el botón activo-->
					<li class="active"><a href="google.es">Google</a></li>
					<li><a href="http://www.elpais.com">El Pais</a></li>
					<li><a href="levante-emv.com">Levante</a></li>
					<li><a href="lasprovincias.es">Las provincias</a></li>
				</ul>
			</li>
			<li class="dropdown">
				<a href="#" class="dropdown-toggle" data-toggle="dropdown">Bancos<b class="caret"></b></a>
				<ul class="dropdown-menu">
					<li class="active"><a href="http://www.bancosantander.es">Santander</a></li>
					<li><a href="http://www.bankia.es">Bankia</a></li>
					<li><a href="http://www.unoe.com">Unoe</a></li>
					<li><a href="http://www.invertia.com">Invertia</a></li>
				</ul>
			</li>
		</ul>
	</div>
</nav>	
<!--Fin Navegacion-->


<!--Intro:Start-->
<div id="intro">
	<div class="container">
		<div class="row">
			<div class="col-xs-3">
				<img class="img-responsive tpad" src="assets/img/moveMe.png">
			</div>
			<div class="col-xs-9">
					<h1>Contacto</h1>
					
			</div>
		</div>
	</div>
</div>

<!--Intro:End-->

<div class="map">
	<iframe src="https://www.google.com/maps/embed?pb=!1m14!1m12!1m3!1d12315.883109783854!2d-0.46229402358398425!3d39.492574456611436!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!5e0!3m2!1ses!2ses!4v1450885327244" width="100%" height="100%" frameborder="0" style="border:0" allowfullscreen></iframe>
</div>
<!--Contenido: start-->
<div class="container padded">
	<div class="row">
		<div class="col-sm-8">
			<h2>Contacta</h2>
			<hr>
			<p>Cualquier cosa que quieras saber</p>
			<form action="" class="form-horizontal" role="form">
				<div class="form-group">
					<label for="email" class="col-lg-2 control-label">Email</label>
					<div class="col-lg-10">
						<input type="email" class="form-control" id="email" placeholder="Email">
					</div>
				</div>
				<div class="form-group">
					<label for="mensaje" class="col-lg-2 control-label">Mensaje</label>
					<div class="col-lg-10">
						<textarea class="form-control" id="mensaje" placeholder="Mensaje" rows="6"></textarea>
					</div>
				</div>
				<div class="form-group">
					<div class="col-lg-offset-2 col-lg-10">
						<a href='#modal-id' data-toggle="modal" class="btn btn-default btn-lg">Botón abre ventana modal</a>
					</div>
				</div>
			</form>
		</div>
		
	<!-- <a class="btn btn-primary" data-toggle="modal" href='#modal-id'>Trigger modal</a> -->
	<div class="modal fade" id="modal-id">
		<div class="modal-dialog">
			<div class="modal-content">
				<div class="modal-header">
					<button type="button" class="close" data-dismiss="modal" aria-hidden="true">&times;</button>
					<h4 class="modal-title">Modal title</h4>
				</div>
				<div class="modal-body">
					
				</div>
				<div class="modal-footer">
					<button type="button" class="btn btn-default" data-dismiss="modal">Cerrar</button>
					<a href="index.html" class="btn btn-primary btn-lg">Enviar</a>
				</div>
			</div>
		</div>
	</div>





		<div class="col-sm-4">
			<img src="./assets/img/office.jpg" class="img-responsive img-circle" alt="">
			<hr>
			<address>
						<h3>Tame</h3>
						<span class="glyphicon glyphicon-home" aria-hidden="true"></span>  Rue del Percebe, 13 Congo Belga
						<br>
						<span class="glyphicon glyphicon-envelope" aria-hidden="true"></span><a href="mailto:Tame@formación.com">   Tame@formación.com</a><br>
						<span class="glyphicon glyphicon-phone-alt" aria-hidden="true"></span><a href="tel:696135894">   696135894</a><br>

			</address>
			
		</div>
	</div>
</div>
<!--Contenido: End-->

<!--Marketing: start-->
<div class="marketing">
	<div class="container">
		<div class="row">
			<div class="col-sm-6">
				<img class="img-responsive tpad" src="assets/img/app.png">
			</div>
			<div class="col-sm-6">
				<h3>SIEMPRE A MANO</h3>
				<hr>
				<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Dolorum culpa hic in maxime perferendis modi. Nihil porro inventore similique quisquam ipsam illum, beatae eius, ullam dolorem, repellat quo quasi officiis.</p>
				<a href="#" class="btn btn-large btn-primary">Quédatelo</a>
			</div>
		</div>
	</div>
</div>	

<!--Marketing: End-->

<!-- Panel info:Start -->

<div class="info">
	<div class="container">
		<div class="row">
			<div class="col-sm-6 tabbable">
				<!-- Aquí iran tabs -->
				<ul class="nav nav-tabs">
					<li class="active"><a href="#android" data-toggle="tab">Android</a></li>
					<li><a href="#bb" data-toggle="tab">Blackberry</a></li>
					<li><a href="#ios" data-toggle="tab">IOS</a></li>
					<li><a href="#win" data-toggle="tab">Windows</a></li>
				</ul>
				<div class="tab-content">

					<div class="tab-pane fade in active" id="android">
						<p>Android<span class="glyphicon glyphicon-search" aria-hidden="true"></span>
						<span class="glyphicon glyphicon-star" aria-hidden="true"></span>
						<span class="glyphicon glyphicon-star" aria-hidden="true"></span>
						<span class="glyphicon glyphicon-star" aria-hidden="true"></span>
						<span class="glyphicon glyphicon-star" aria-hidden="true"></span>
						<span class="glyphicon glyphicon-star-empty" aria-hidden="true"></span>
						</p>
					</div>
					<div class="tab-pane fade in" id="bb">
						<p>Blackberry<img src="assets/img/black.png" class="pull-right" alt=""></p>
					</div>
					<div class="tab-pane fade in" id="ios">
						<p>IOS</p>
					</div>
					<div class="tab-pane fade in" id="win">
						<p>Windows</p>
					</div>
				</div>
			</div>
			<div class="col-sm-4 col-sm-offset-2">
				<!-- notas aquí -->
				<blockquote>
					<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Quo temporibus, aspernatur doloribus id quae tempora repudiandae dicta aperiam pariatur magnam natus dignissimos iure architecto, reiciendis enim illum esse similique? Veniam.</p>
				</blockquote>
				<small>Pep Gotera, <cite>y Otilio</cite></small>
				

			</div>
		</div>
	</div>
</div>

<!-- Panel info:Out -->

<!-- footer Ponemos unos textos con iconos a la izquierda y una imagen a la derecha  Pull-right y pull-left-->
<div class="ftr">
	<div class="container">
		<div class="row">
			<footer>
				<div class="pull-left ft_space">
					<address>
						<h3>Tame</h3>
						<span class="glyphicon glyphicon-home" aria-hidden="true"></span>  Rue del Percebe, 13<br>
						Congo Belga<br>
						<span class="glyphicon glyphicon-envelope" aria-hidden="true"></span><a href="mailto:Tame@formación.com">   Tame@formación.com</a><br>
						<span class="glyphicon glyphicon-phone-alt" aria-hidden="true"></span><a href="tel:696135894">   696135894</a><br>

					</address>
				</div>

				<div class="pull-right ft_space">
					<img src="assets/img/moveMe.png" alt="" class="image-responsive">
					<p>&copy; Mi <b>copyright</b> 2015 - 2016</p>
				</div>
			</footer>
		</div>
	</div>

</div>

<script>
	$(function(){
		$('.carousel').carousel({
			interval: 2000
		})
	})
</script>
</body>
</html>

Página estilos
html, body{
  		font-family: 'lato', sans-serif;
  		font-weight: 300;
  		font-size: 16px;
  		line-height: 1.7;
  		background-color: #eeefe9;
  	}

  	h1, h2, h3, h4{
  		font-family: 'Abel', sans-serif;
  	}

  	b, strong{
  		font-weight: 400; 
  	}

  	#intro{
  		background: url(../img/purpalt.png) repeat;
  		padding:100px 15px 60px;
  		color:#fff;
  		
  	}
  	.texto-claro{
  		color: #000;
  		font-size: 0.4em;
  	}
  	.tpad{
  		padding-top: 15px;
  	}

  	#final{
  		position: fixed;
		bottom: 0px;
  	}

  	#nopuntos{
  		list-style-type: none;
  	}

  	.marketing{
  		background-color: #e9e6df;
  	}

  	hr{
  		border-top: 1px solid #c9c9c9;
  			text-align: left;
  	}

  	.info{
  		background: #ffa753 url(../img/skyline.png) repeat-x bottom;
  		padding: 180px 0;
  		
  	}
  	.info small {
  		color: #eeefe9;
  	}

  	.info a{
  		color: #fff;
  	}

  	.info a:hover{
  		color: #333;
  	}
  	.tab-pane{
  		padding: 40px 10px 0 10px;
  	}

  	.ftr{
  		background: url(../img/shattered.png);
  		padding: 80px 0 60px 0;
  	}
  	.ftr address, .ftr a, .ftr p{
  		color:#fff;
  	}
  	.ft_space{
  		padding: 0 10px;
  	}

    /* CARRUSEL:INICIO */

  .carousel-caption{
    z-index: 10;
  }

  .carousel-inner > .item > img{  /*Le damos una posición absoluta en el eje item, con un top
    un ancho mínimo y una altura auto*/
    position: absolute;
    top: 50px;
    left: 0;
    min-width: 100%;
    height: auto;
    }

   .carousel-inner > .item{ /*Le damos una altura para que se ppuedan ver las fotos*/
    height: 500px;
   } 
  
/* Mapa:Inicio */
    .map{
      height: 350px;
      width: 100%;
    }

 /*Mapa:Fin*/
    
   @media(min-width: 768px){ 
    .carousel-inner > .item{
      height: 700px;
    }
    .map{
      height: 500px;
      }        
    }
   
  /* CARRUSEL:FIN */
   .padded{
    padding: 100px 15px;
   }

   /* Blog:Inicio */

   .sidebar{
    background-color: #e9e6df;
   }

   .blog h1 a{
    color: #4b8575;
   }

   .blog p a{
    color: #ed7337;
   }

   /* Blog:Fin */

   
```
