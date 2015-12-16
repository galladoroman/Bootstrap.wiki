```html
<!DOCTYPE html>
<html lang="es">
<head>
  <title>Navegación por menús</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
  <style type="text/css">
  html,body{
  		height: 1500px
  	}

  	#intro{
  		background: url(assets/img/purpalt.png) repeat;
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
  		border-top:1px solid #c9c9c9;
  		width: 210px;
  		text-align: left;
  	}

  	.info{
  		background: #ffa753 url(assets/img/skyline.png) repeat-x bottom;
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
  		background: url(assets/img/shattered.png);
  		padding: 80px 0 60px 0;
  	}
  	.ftr address, .ftr a, .ftr p{
  		color:#fff;
  	}
  	.ft_space{
  		padding: 0 10px;
  	}

  	</style>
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
			<li class="active"><a href="index.html">Inicio</a></li>
			<li><a href="blog.html">Blog</a></li>
			<li><a href="clientes.html">Clientes</a></li>
			<li><a href="contacto.html">Contacto</a></li>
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
					<h1>Muevete <span class="texto-claro">tu compañía</span></h1>
					<p class="lead">Lorem Ipsum es simplemente el texto de relleno de las imprentas y archivos de texto. Lorem Ipsum ha sido el texto de relleno estándar de las industrias desde el año 1500, cuando un impresor (N. del T. persona que se dedica a la imprenta) desconocido usó una galería de textos y los mezcló de tal manera que logró hacer un libro de textos especimen. No sólo sobrevivió 500 años, sino que tambien ingresó como texto de relleno en documentos electrónicos, quedando esencialmente igual al original. Fue popularizado en los 60s con la creación de las hojas "Letraset", las cuales contenian pasajes de Lorem Ipsum, y más recientemente con software de autoedición, como por ejemplo Aldus PageMaker, el cual incluye versiones de Lorem Ipsum.
					</p>
			</div>
		</div>
	</div>
</div>
<!--Fin de intro-->
<!--Inicio pie de página
<div id="final">
<div class="container">
	<div class="row">
		<div class="col-xs-4">
			<h3>Pepelandia, S.A.</h3>
			<h3>Camino del fondo, 9</h3>
			<h3>46001 Siberia ( URSS )</h3>
		</div>
		<div class="col-xs-4">
			<img class="img-responsive" src="http://3.bp.blogspot.com/-afoS8Ah8yX0/T6GLIeXuOSI/AAAAAAAABn0/90slsaDA3vk/s1600/siberia06B.jpg">
		</div>
		<div class="col-xs-4 text-center">
			<ul id="nopuntos">
			<li class="active"><a href="index.html">Inicio</a></li>
			<li><a href="blog.html">Blog</a></li>
			<li><a href="clientes.html">Clientes</a></li>
			<li><a href="contacto.html">Contacto</a></li>
			</ul>
		</div>
	</div>
</div>
</div>
Fin de pié de página-->

<!--Contenido: start-->
<div class="container">
	<div class="row">
		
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
					<p>&copy; Mi copyright 2015 - 2016</p>
				</div>
			</footer>
		</div>
	</div>

</div>

</body>
</html>
```