```js
	<script>
		var base;
		var altura;
		var area;
		
		var cateto_1;
		var cateto_2;
		var hipotenusa;
		
		var pi;
		var radio;
		var Area;
		
		
		base = 5;
		altura = 9;
		area = (base * altura) /2;
		
		cateto_1 = 5
		cateto_2 = 9
		hipotenusa = Math.sqrt((cateto_1 *cateto_1 ) + (cateto_2 *cateto_2 ));
		
		pi = 3.1416;
		radio = 5;
		Area =  pi * (radio *  radio) ;
		
		
		
		document.write("el area es : " +area + "<br>");
		document.write("la hipotenusa es : " + hipotenusa + "<br>");
		document.write("el area de la circunferencia es : " + Area );
		
		
	</script>
```