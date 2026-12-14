---
source_rev: ca92032be70debb3a08e69d2d09fe00e6f1a47f6
translation_status: machine
---

# Comment découper et exporter des ensembles de données ?

Les utilisateurs enregistrés sur le UN Biodiversity Lab peuvent :

- Découper des ensembles de données raster pour les limiter à une zone d'intérêt et les télécharger afin de les utiliser dans un logiciel SIG de bureau -- cette fonction permet aux utilisateurs d'accéder aux données sous-jacentes tout en évitant la bande passante et le stockage nécessaires pour télécharger et travailler avec un ensemble de données mondial ;

- Télécharger le fichier de limites d'une zone d'intérêt au format GeoJSON pour l'utiliser dans un logiciel SIG de bureau. 

<details class="unbl-video">
  <summary>▶️ Vous préférez la vidéo ? Cliquez ici !</summary>

  <div class="video-wrapper">
    <iframe
      src="https://www.youtube-nocookie.com/embed/NEkbImR--_4"
      title="UNBL tutorial"
      frameborder="0"
      allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      allowfullscreen>
    </iframe>
  </div>
</details>

Pour ce faire :

1. Assurez-vous d'être connecté à votre compte (voir [Comment m'inscrire ou me connecter ?](1_register.md)).

2. Cliquez sur l'onglet **LIEUX** et sélectionnez les lieux qui vous intéressent.

3. Cliquez sur l'icône ![Plus d'options (trois points)](images/icons/ellipsis-icon.png){.inline-icon} située à droite du nom du pays, puis cliquez sur **Télécharger GeoJSON** pour télécharger le fichier des limites de la zone qui vous intéresse, ou cliquez sur **Découper et exporter des couches** si vous souhaitez découper et télécharger un ensemble de données spécifique. Si vous choisissez cette dernière option, suivez les étapes supplémentaires 4 à 7 décrites ci-dessous.

	![Page du lieu Colombie avec le menu à trois points ouvert et mis en évidence, avec « Découper et exporter des couches » et « Télécharger GeoJSON »](images/clip-export-01.png)

4. Saisissez le nom de l'ensemble de données que vous souhaitez télécharger, ou sélectionnez-le dans la liste **Sélectionner la couche à télécharger**. Si l'ensemble de données contient plusieurs couches, par exemple une par année, sélectionnez celle que vous souhaitez télécharger dans la deuxième liste, **Sélectionner la couche enfant de** suivi du nom de l'ensemble de données. Certains ensembles de données ne peuvent pas être téléchargés en raison de restrictions liées au fournisseur ou à la licence. Vous avez la possibilité de télécharger les couches découpées au format raster GeoTIFF ou au format de fichier image PNG.

5. Cliquez sur **TÉLÉCHARGER**.

	- La source de données sélectionnée sera découpée dans le cadre entourant le pays.

	- Une petite marge est ajoutée au cadre de sélection, ce qui agrandit légèrement la zone du raster découpé. Cela permet d'éviter toute perte de données en cas d'incohérences entre les frontières nationales utilisées dans le UNBL et le fichier officiel des frontières nationales que vous souhaitez utiliser. Cela suppose que les différences sont potentiellement minimes. Si ce n'est pas le cas, veuillez nous contacter à l'adresse <support@unbiodiversitylab.org> pour obtenir de l'aide.

	!!! note
		Si vous téléchargez des fichiers GeoTIFF, il s'agit de données brutes qui ne contiennent pas d'informations de style.

	![Panneau de découpage et d'exportation pour la Colombie avec « Densité de carbone de la biomasse aérienne et souterraine en 2010 » et sa couche enfant « Densité de carbone de la biomasse aérienne 2010 » sélectionnées et affichées sur la carte ; les deux listes de couches, PNG ou GeoTIFF et TÉLÉCHARGER mis en évidence](images/clip-export-02.png)

6. Une fois le téléchargement terminé, accédez au fichier compressé .zip dans votre dossier de téléchargements.

7. Les données téléchargées peuvent être ouvertes dans n'importe quel logiciel SIG pour une analyse plus approfondie.
