---
source_rev: 050e116044ed36e49bf248d0e634a6c453b367db
translation_status: machine
---
# ¿Cómo puedo recortar y exportar conjuntos de datos?

Los usuarios registrados en UN Biodiversity Lab pueden:

- Recortar conjuntos de datos ráster a un área de interés y descargarlos para utilizarlos en un software SIG de escritorio--esta función permite a los usuarios acceder a los datos subyacentes, evitando el ancho de banda y el almacenamiento necesarios para descargar y trabajar con un conjunto de datos global;

- Descargar el archivo de límites de una zona de interés en formato GeoJSON para utilizarlo en un programa de SIG de escritorio. 

<details class="unbl-video">
  <summary>▶️ ¿Prefieres el vídeo? ¡Haz clic aquí!</summary>

  <div class="video-wrapper">
    <iframe
      src="https://www.youtube-nocookie.com/embed/FQQag2Gd6rU"
      title="UNBL tutorial"
      frameborder="0"
      allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      allowfullscreen>
    </iframe>
  </div>
</details>

Para ello:

1. Asegúrese de haber iniciado sesión en su cuenta (consulte [¿Cómo me registro o inicio sesión?](1_register.md)).

2. Haga clic en la pestaña **LUGARES** y seleccione los lugares de su interés.

3. Haga clic en el icono ![Más opciones (tres puntos)](images/icons/ellipsis-icon.png){.inline-icon} situado a la derecha del nombre del país y seleccione **Descargar GeoJSON** para descargar el archivo de límites de la zona que le interese, o haga clic en **Recortar y exportar capas** si desea recortar y descargar un conjunto de datos específico. Si elige la segunda opción, siga los pasos adicionales 4 a 7 que se describen a continuación.

	![Página del lugar Colombia con el menú de tres puntos abierto y resaltado, con «Recortar y exportar capas» y «Descargar GeoJSON»](images/clip-export-01.png)

4. Escriba el nombre del conjunto de datos que desea descargar o selecciónelo en la lista **Seleccionar capa para descargar**. Si el conjunto de datos contiene varias capas, por ejemplo una por año, seleccione la que desea descargar en la segunda lista, **Seleccionar capa secundaria de** seguido del nombre del conjunto de datos. Algunos conjuntos de datos no se pueden descargar debido a restricciones del proveedor o de la licencia. Tiene la opción de descargar las capas recortadas en formato ráster GeoTIFF o en formato de archivo de imagen PNG.

5. Haga clic en **DESCARGAR**.

	- La fuente de datos seleccionada se recortará al cuadro delimitador que rodea al país.
	
	- Se añade un pequeño margen al cuadro delimitador, lo que ampliará ligeramente el área recortada. Esto ayuda a garantizar que cualquier incongruencia entre la frontera nacional utilizada en UNBL y el archivo oficial de fronteras nacionales que desee utilizar no provoque la pérdida de datos. Se parte de la base de que las diferencias son potencialmente pequeñas. Si no es así, póngase en contacto con nosotros en <support@unbiodiversitylab.org> para obtener ayuda.
	
	!!! note
		Si descarga GeoTIFFs, se trata de datos sin procesar y no incluirán información de estilo.

	![Panel de recorte y exportación de Colombia con «Densidad de carbono de biomasa superficial y subterránea 2010» y su capa secundaria «Densidad de carbono de biomasa sobre el suelo 2010» seleccionadas y visibles en el mapa; las dos listas de capas, PNG o GeoTIFF y «DESCARGAR» resaltados](images/clip-export-02.png)
	
6. Acceda al archivo comprimido .zip descargado en su carpeta de descargas una vez completada la descarga.

7. Los datos descargados se pueden abrir en cualquier software SIG para su posterior análisis.