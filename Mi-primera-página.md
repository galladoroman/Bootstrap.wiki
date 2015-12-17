```html
<!DOCTYPE html>
<html lang="es">
<head>
  <title>Mi primera página web</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link href='https://fonts.googleapis.com/css?family=Lato:300,400' rel='stylesheet' type='text/css'>
  <link href='https://fonts.googleapis.com/css?family=Abel' rel='stylesheet' type='text/css'>
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
  <style>

/*Cambio la barra de navegación*/
	/*.row{
		border:1px solid black;
	}*/
	.colorbarra{
		background-color: orange;
	}
/*Cambio el color de la barra de navegación*/
	 ul{
		color: #fff;
	}

/*Cambio el backgound de las imagenes*/

	.imagenes{

		 100%;
		background-color: 
			background: #ebf1f6; /* Old browsers */
			background: -moz-linear-gradient(top,  #ebf1f6 0%, #abd3ee 50%, #89c3eb 51%, #d5ebfb 100%); /* FF3.6-15 */
			background: -webkit-linear-gradient(top,  #ebf1f6 0%,#abd3ee 50%,#89c3eb 51%,#d5ebfb 100%); /* Chrome10-25,Safari5.1-6 */
			background: linear-gradient(to bottom,  #ebf1f6 0%,#abd3ee 50%,#89c3eb 51%,#d5ebfb 100%); /* W3C, IE10+, FF16+, Chrome26+, Opera12+, Safari7+ */
			filter: progid:DXImageTransform.Microsoft.gradient( startColorstr='#ebf1f6', endColorstr='#d5ebfb',GradientType=0 ); /* IE6-9 */
	}

	.info{
		/* Permalink - use to edit and share this gradient: http://colorzilla.com/gradient-editor/#fceabb+0,fccd4d+50,f8b500+51,fbdf93+100 */
		background: #fceabb; /* Old browsers */
		background: -moz-linear-gradient(top, #fceabb 0%, #fccd4d 50%, #f8b500 51%, #fbdf93 100%); /* FF3.6-15 */
		background: -webkit-linear-gradient(top, #fceabb 0%,#fccd4d 50%,#f8b500 51%,#fbdf93 100%); /* Chrome10-25,Safari5.1-6 */
		background: linear-gradient(to bottom, #fceabb 0%,#fccd4d 50%,#f8b500 51%,#fbdf93 100%); /* W3C, IE10+, FF16+, Chrome26+, Opera12+, Safari7+ */
		filter: progid:DXImageTransform.Microsoft.gradient( startColorstr='#fceabb', endColorstr='#fbdf93',GradientType=0 ); /* IE6-9 */
	}

	.anchoimagen:hover{
		width:220px;
	}
	
	.paddingprincipal{
		padding-top: 55px;
	}

	.paddingdiarios{
		padding-top: 15px;
	}
	
	.textogrande{
		height: 100px;
		font-size: 20px;
		text-align: justify;
	}

	.centrado{
		margin:5px auto;
	}

	.ftr{
		/* Permalink - use to edit and share this gradient: http://colorzilla.com/gradient-editor/#bfd255+0,8eb92a+50,72aa00+51,9ecb2d+100 */
		background: #bfd255; /* Old browsers */
		background: -moz-linear-gradient(top,  #bfd255 0%, #8eb92a 50%, #72aa00 51%, #9ecb2d 100%); /* FF3.6-15 */
		background: -webkit-linear-gradient(top,  #bfd255 0%,#8eb92a 50%,#72aa00 51%,#9ecb2d 100%); /* Chrome10-25,Safari5.1-6 */
		background: linear-gradient(to bottom,  #bfd255 0%,#8eb92a 50%,#72aa00 51%,#9ecb2d 100%); /* W3C, IE10+, FF16+, Chrome26+, Opera12+, Safari7+ */
		filter: progid:DXImageTransform.Microsoft.gradient( startColorstr='#bfd255', endColorstr='#9ecb2d',GradientType=0 ); /* IE6-9 */
	}


  </style>

  </head>



  <body>

  <!--barra de navegación: Inicio-->

  <nav class="navbar navbar-default navbar-fixed-top colorbarra" role="navigation">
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
			<li><a href="simon.html">Simon</a></li>
			<li><a href="tablaperiodica.html">Tabla Periódica</a></li>
			<li><a href="euromillon.html">Euromillón</a></li>
			<li class="dropdown">
				<a href="#" class="dropdown-toggle" data-toggle="dropdown">Periódicos<b class="caret"></b></a>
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
<!--Barra de navegación: Final-->
<!--Inicio de container1-->
<!--Caja de 6 columnas de Tabla periódica y Simon: Inicio-->
<div class="imagenes">
	<div class="container">
		<div class="row paddingprincipal">
			<div class="col-xs-6 text-center altura">
				<div class="row">
					<div class="col-xs-6">
					<a href="tablaperiodica.html"><img class="img-responsive" src="assets/img/tablaperiodica.png" alt=""><br></a>
					<p>Tabla Periódica</p>
					</div>
					
					<div class="col-xs-6">
						<a href="simon.html"><img class="img-responsive" src="assets/img/simon.jpg" alt=""></a>
						<p>Simon</p>
					</div>
				</div>
<!-- Caja de 6 columnas de Tabla periódica y Simon: Final-->

<!--Caja de 6 columnas de conocimiento:Inicio-->
				<div class="row">
					<div class="col-xs-12">
						<blockquote><p class="textogrande">Espacio destinado para el desarrollo del conocimiento y el estudio en las más diversas etapas del comportamiento humano</p></blockquote>
						<span class="glyphicon glyphicon-chevron-down"></span>
					</div>
				</div>

				<div class="row">
					<div class="col-xs-4">
						<img class="img-responsive centrado" src="assets/img/euromillon.jpg">
					</div>
				
				
					<div class="col-xs-4">
						<img class="img-responsive centrado" src="assets/img/conocimiento.jpg">
					</div>

					<div class="col-xs-4">
						<img class="img-responsive centrado" src="assets/img/loterianavidad.jpg">
					</div>

				</div>


			</div>

<!-- Caja de 6 columnas de conocimiento:Final-->

<!--Imagenes de periódicos:Inicio-->
			<div class="col-xs-6">
				<div class="row">
					<div class="col-xs-6">
						
						<a href="http://www.elpais.com"><img class="anchoimagen img-responsive centrado" src="assets/img/elpais.jpg" alt=""></a>
						<p class="text-center"><span><img src="assets/img/periodico.png" width="20" height="20"></span >Diario El <cite>País</cite></p>
					</div>

					<div class="col-xs-6">
						<a href="http://www.elmundo.es"><img class="anchoimagen img-responsive centrado" src="assets/img/elmundo.jpg" alt="" width="160" height="210"></a>
						<p class="text-center"><span><img src="assets/img/periodico.png" width="20" height="20"></span>Diario <cite>El Mundo</cite></p>
					</div>
				</div>

				<div class="row">
					<div class="col-xs-6">
						<a href="http://www.levante-emv.es"><img class="paddingdiarios anchoimagen img-responsive centrado" src="assets/img/levante.jpg" alt="" width="160" height="210"></a>
						<p class="text-center"><span><img src="assets/img/periodico.png" width="20" height="20"></span>Diario <cite>Levante</cite></p>
					</div>

					<div class="col-xs-6">
						<a href="http://www.lasprovincias.es"><img class="paddingdiarios anchoimagen img-responsive centrado" src="assets/img/lasprovincias.jpg" alt="" width="160" height="210"></a>
						<p class="text-center"><span><img src="assets/img/periodico.png" width="20" height="20"></span>Diario <cite>Las Provincias</cite></p>
					</div>

				</div>
			</div>
		</div>
<!-- Imagenes de periódicos:Inicio-->	
	</div>
 </div>	
<!--Fin de container1-->

<!--Tablas y texto: Inicio-->
 <div class="info">
	<div class="container">
		<div class="row">
			<div class="col-sm-6 tabbable">
				<!-- Aquí iran tabs -->
				<ul class="nav nav-tabs">
					<li class="active"><a href="#tab" data-toggle="tab">Tabla Periódica</a></li>
					<li><a href="#bb" data-toggle="tab">Simon</a></li>
					<li><a href="#ios" data-toggle="tab">Euromillón</a></li>
					<li><a href="#win" data-toggle="tab">Lotería Navidad</a></li>
				</ul>
				<div class="tab-content">

					<div class="tab-pane fade in active" id="tab">
						<img class="img-responsive" src="assets/img/tablaperiodica.png" alt="" width="250">
					</div>
					<div class="tab-pane fade in" id="bb">
						<img class="img-responsive" src="assets/img/simon.jpg" alt=""  width="215">
					</div>
					<div class="tab-pane fade in" id="ios">
						<img class="img-responsive" src="assets/img/euromillon.jpg" alt=""  width="250">
					</div>
					<div class="tab-pane fade in" id="win">
						<img class="img-responsive" src="assets/img/loterianavidad.jpg" alt="" width="250">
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
<!--Tablas y texto:Fin-->
<!--Footer:Inicio-->
<div class="ftr">
	<div class="container">
		<div class="row">
			<footer>
				<div class="pull-left ft_space">
					<address>
						<h3>Ediciones JAGR, S.L.</h3>
						<span class="glyphicon glyphicon-home" aria-hidden="true"></span>  Enmedio, 15<br>
						<span class="glyphicon glyphicon-home" aria-hidden="true"></span>  Congo Belga<br>
						<span class="glyphicon glyphicon-envelope" aria-hidden="true"></span><a href="mailto:Tame@formación.com">   jagr.gmail.com</a><br>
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
<!--Footer:Fin-->
  </body>
  </html>
```