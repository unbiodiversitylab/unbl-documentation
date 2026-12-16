# How do I clip and export datasets?

Registered users on UN Biodiversity Lab are able to:

- Clip raster datasets to an area of interest and download them for use in a desktop GIS software--this function allows users to access the underlying data while avoiding the bandwidth and storage required to download and work with a global dataset;

- Download the boundary file of an area of interest as a GeoJSON for use in a desktop GIS software. 

<details class="unbl-video">
  <summary>▶️ Prefer video? Click here!</summary>

  <div class="video-wrapper">
    <iframe
      src="https://www.youtube-nocookie.com/embed/Ec1JfnYVFoY"
      title="UNBL tutorial"
      frameborder="0"
      allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      allowfullscreen>
    </iframe>
  </div>
</details> 

To do this:

1.	Make sure you are signed in to your account (see [How do I register or log-in?](1_register.md)).

2.	Click on the **PLACES** tab and select your places of interest.

3.	Click on the ![More options (three dots)](images/icons/ellipsis-icon.png){.inline-icon} icon to the right of the country’s name and click on **Download GeoJSON** to download the boundary file for your area of interest, or click on **Clip and Export Layers** if you want to clip and download a specific dataset. If picking the latter option, follow the additional steps 4 - 7 outlined below.

	![Colombia's place page with the three-dots menu open and highlighted, showing 'Clip and Export Layers' and 'Download GeoJSON'](images/clip-export-01.png)

4.  Type the name of the dataset you want to download, or select it from the **Select layer for download** list. If the dataset contains several layers, for example one for each year, select the one you want to download from the second list, **Select child layer of** followed by the dataset's name. Some datasets can't be downloaded because of provider or licence restrictions. You have the option of downloading clipped layers in a GeoTIFF raster format or a PNG image file format.

5. Click **DOWNLOAD**.

	- The selected data source will be clipped to the bounding box around the country.
	
	- There is a small buffer added to the bounding box, which will slightly enlarge the area of the clipped raster. This helps to ensure that any incongruities between the national boundary used in UNBL and the official national boundary file you may wish to use do not result in loss of data. This assumes that differences are potentially small. If this is not the case, please contact us at <support@unbiodiversitylab.org> for assistance.
	
	!!! note
		If you are downloading GeoTIFFs, this is raw data and will not include styling information.

	![Clip and export panel for Colombia with Aboveground and Belowground Biomass Carbon Density 2010 and its child layer Aboveground Biomass Carbon Density 2010 selected and shown on the map; the two layer lists, PNG or GeoTIFF and DOWNLOAD highlighted](images/clip-export-02.png)
	
6.	Access the downloaded .zip compressed file in your downloads folder once the download is complete. 

7.	The downloaded data can be opened in any GIS software for further analysis.

