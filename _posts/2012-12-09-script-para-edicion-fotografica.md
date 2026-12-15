---
layout: post
title: "Script para edición fotográfica"
date: 2012-12-09
---

Hoy voy a presentar el sistema que me monté para añadirle un borde, una firma inferior y una marca de agua central a mis fotografías antes de subirlas a cualquier hosting. El objetivo era automatizar un proceso que, haciéndolo a mano, resulta tedioso en cuanto tienes más de un par de fotos.

<!--more-->

## ImageMagick

Para todas estas tareas me recomendaron **ImageMagick**, un paquete de software disponible tanto en Linux como en Windows. En Windows se puede usar a través de archivos `.bat`.

La idea es ejecutar tres comandos en secuencia, cada uno con una tarea concreta:

1. Reducir la resolución y añadir el borde
2. Colocar la firma en la esquina inferior
3. Colocar la marca de agua en el centro

Partimos de una imagen original de alta resolución (4200×2800):

![Imagen original](/blog/assets/img/posts/IMG_2283.JPG)

Las firmas deben estar en una **carpeta diferente** a las fotos, para que el comando no las procese junto con las imágenes. Las que yo utilizo son en formato PNG:

Marca de agua central:

![Firma marca de agua](/blog/assets/img/posts/Firma.png)

Firma inferior:

![Firma inferior](/blog/assets/img/posts/FirmaPlana.png)

## Los comandos

**Reducir y añadir borde:**

```bat
mogrify -resize 800x600 -border 25 -format png -bordercolor #000000 *.JPG
```

Reduce la imagen a 800×600, añade un borde negro de 25px y convierte el resultado a PNG. A partir de aquí trabajamos con los `.png` resultantes.

**Firma inferior:**

```bat
mogrify -gravity southeast -draw "image Over 0,0 330,30 'firmas/FirmaPlana.png'" *.png
```

Sitúa la imagen `FirmaPlana.png` en la esquina sureste con las dimensiones 330×30px.

**Marca de agua central:**

```bat
mogrify -gravity center -draw "image Over 0,0 500,51 'firmas/Firma.png'" *.png
```

Sitúa `Firma.png` centrada en la imagen con las dimensiones 500×51px.

## Script completo

```bat
mogrify -resize 800x600 -border 25 -format png -bordercolor #000000 *.JPG
mogrify -gravity southeast -draw "image Over 0,0 330,30 'firmas/FirmaPlana.png'" *.png
mogrify -gravity center -draw "image Over 0,0 500,51 'firmas/Firma.png'" *.png
```

Y el resultado final:

![Resultado final](/blog/assets/img/posts/IMG_2283_resultado.png)

La primera vez me llevó un par de horas afinar los parámetros, pero una vez configurado, procesar un grupo de fotos lleva menos de un minuto.
