## Ejercicio 10 

### missMethyl

**URL:** https://bioconductor.org/packages/release/bioc/html/missMethyl.html

**Descripción:** missMethyl es un paquete de Bioconductor para hacer análisis de enriquecimiento funcional (GO y KEGG) a partir de resultados de arrays de metilación de Illumina (450K, EPIC, EPICv2).Lo que hace es que corrige un sesgo propio de los datos, ya que no todos los genes tienen el mismo número de sondas en el array, así que un análisis de enriquecimiento estándar tendería a favorecer genes con más sondas solo por azar. missMethyl ajusta esa probabilidad antes de calcular qué procesos o vías están sobrerrepresentadas entre las sondas o genes que salieron diferencialmente metilados en un análisis previo.

**Por qué lo elegí:** Lo usaré en el pipeline de metilación para mi proyecto de tesis de exposición a pesticidas y Parkinson.Es el paso que permite pasar de "esta sonda cambió" a "estas vías o procesos biológicos están involucrados", y hacerlo sin el sesgo del número de sondas por gen es clave para no reportar resultados poco confiables.

### DMRcate

**URL:** https://bioconductor.org/packages/release/bioc/html/DMRcate.html

**Descripción:** DMRcate es un paquete de Bioconductor que identifica regiones diferencialmente metiladas (DMR), en vez de mirar sonda por sonda. Agrupa las sondas cercanas en el genoma ponderando cuánto se parece el patrón de metilación entre sondas vecinas, y así detecta tramos completos del genoma donde la metilación cambia de forma consistente entre los grupos que se comparan, no solo puntos aislados.

**Por qué lo elegí:** En mi proyecto, una sonda individual significativa puede ser ruido, pero una región completa donde varias sondas vecinas cambian en la misma dirección es una señal biológica mucho más robusta para relacionar la exposición a pesticidas con cambios epigenéticos. DMRcate me permite pasar del análisis por sonda (DMP) a un nivel de región, que es más interpretable y más fácil de conectar con genes o elementos regulatorios concretos.