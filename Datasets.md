## Estructura del fichero lme.cvs

Fichero con 4 columnas separadas por el carácter coma ','

### Tipo de informacion recogida en cada campo:

* Date: Fecha de la captura. Dato cualitativo ordinal.
* Product: Nombre del metal. Dato cualitativo nominal.
* Currency: Moneda utilizada. Dato cualitativo nominal.
* Value: Precio del metal. Dato cuantitativo.

### Formato de cada campo:

* Date - Fecha codificada 'dd mes aaaa', donde 'dd' es un numero entre 0 y 31, 'mes' es el nombre del mes en ingles y 'aaaa' es un número entre 2000 y 2020.
* Product - Texto, valores admitidos: 'LME Aluminium', 'LME Copper', 'LME Zinc', 'LME Nickel', 'LME Lead', 'LME Tin', 'LME Aluminium Alloy', 'LME NASAAC', 'LME Cobalt', 'LME Gold', 'LME Silver', 'LME Steel Scrap', 'LME Steel Rebar'
* Currency - Texto, valores admitidos: 'US$', '€' 
* Value - Número según sistema anglosajón, la coma como separador de miles, el punto como separador de la parte decimal


## Estructura del fichero lme_sorter.cvs

Fichero con 5 columnas separadas por el carácter coma ','

### Tipo de informacion recogida en cada campo:

* Date: Fecha de la captura. Dato cualitativo ordinal.
* Product: Nombre del metal. Dato cualitativo nominal.
* Currency: Moneda utilizada. Dato cualitativo nominal.
* Value: Precio del metal. Dato cuantitativo.
* Type: Familia a la que pertenece. Dato cualitativo nominal.

### Formato de cada campo:

* Date - Fecha codificada 'dd mes aaaa', donde 'dd' es un numero entre 0 y 31, 'mes' es el nombre del mes en ingles y 'aaaa' es un número entre 2000 y 2020.
* Product - Texto, valores admitidos: 'LME Aluminium', 'LME Copper', 'LME Zinc', 'LME Nickel', 'LME Lead', 'LME Tin', 'LME Aluminium Alloy', 'LME NASAAC', 'LME Cobalt', 'LME Gold', 'LME Silver', 'LME Steel Scrap', 'LME Steel Rebar'
* Currency - Texto, valores admitidos: 'US$', '€'  
* Value - Número según sistema anglosajón, la coma como separador de miles, el punto como separador de la parte decimal
* Type - Texto, valores admitidos: 'Ferrous metals', 'Non ferrous metals', 'Minor metals', 'Precious metals'

