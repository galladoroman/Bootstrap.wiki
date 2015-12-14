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
  		background: url(purpalt.png) repeat;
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
		<ul class="nav navbar-nav">
			<li class="active"><a href="index.html">Inicio</a></li>
			<li><a href="blog.html">Blog</a></li>
			<li><a href="clientes.html">Clientes</a></li>
			<li><a href="contacto.html">Contacto</a></li>
			<li class="dropdown">
				<a href="#" class="dropdown-toggle" data-toggle="dropdown">Redes sociales<b class="caret"></b></a>
				<ul class="dropdown-menu">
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
					<li><a href="http://www.bancsabadell.com">SAbadell</a></li>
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
				<img class="img-responsive tpad" src="moveMe.png">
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
<!--Inicio pie de página-->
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
			<ul>
			<li class="active"><a href="index.html">Inicio</a></li>
			<li><a href="blog.html">Blog</a></li>
			<li><a href="clientes.html">Clientes</a></li>
			<li><a href="contacto.html">Contacto</a></li>
			</ul>
		</div>
	</div>
</div>
</div>

</body>
</html>
```