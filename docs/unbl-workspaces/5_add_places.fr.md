---
source_rev: f82db295c1b5a17087aebff964af35df218cbf65
translation_status: machine
---

# Ajouter des lieux à votre espace de travail et visualiser les métriques dynamiques

## Comment ajouter des lieux ?

L'ajout d'un nouveau lieu à votre espace de travail vous permet d'utiliser toutes les fonctionnalités du UNBL pour toute zone d'intérêt (aire protégée, niveau administratif infranational, zone transfrontalière, limite de communauté autochtone, etc.). Une fois le lieu ajouté à votre espace de travail UNBL, vous pourrez : (1) afficher les métriques dynamiques standard du UNBL pour cette zone d'intérêt ; (2) afficher vos propres métriques personnalisées (sous forme de statistiques zonales) pour cette zone d'intérêt ; et (3) découper toute couche raster publiée sur la plateforme publique du UNBL (avec une licence en accès libre) selon cette zone d'intérêt, puis la télécharger en tant que fichier GeoTIFF pour un travail ultérieur dans un logiciel SIG de bureau. L'ajout d'un lieu implique le téléchargement d'un fichier vectoriel (polygone ou multipolygone) sur le UNBL. Pour plus d'informations sur la confidentialité des données téléchargées, veuillez consulter notre [fiche d'information sur la sécurité des données](data_security.fr.md).

Pour ajouter un nouveau lieu :

1.	Naviguez vers la page **Lieux** depuis le menu déroulant sur le côté gauche de l'interface d'administration.

2.	Cliquez sur le bouton **CRÉER UN NOUVEAU LIEU**.

	![Page « Lieux » de l'interface d'administration avec le menu « Lieux » et le bouton « CREER UN NOUVEAU LIEU » en surbrillance](images/add-places-01.png)

3.	Dans la page **Nouveau lieu** qui apparaît, remplissez les informations suivantes :

	a.	**Titre** : Insérez le nom du lieu. Nous recommandons de les garder courts et clairs. Actuellement, aucun caractère spécial n'est autorisé.

	b.	**Type de lieu** : Sélectionnez la classe appropriée dans le menu déroulant. Cela sera utile pour filtrer vos recherches ultérieurement. Vous pouvez choisir parmi **Biome ou Écosystème**, **Zone Communautaire et Autochtone**, **Pays**, **Zone Transfrontalière**, **Marin**, **Autre Juridiction**, **Zone Protégée**, **Aire de Répartition des Espèces** ou **Zone d'Étude**.

	!!! note
		Le choix du type **Pays** vous invitera à saisir, de manière facultative, un code de pays ISO3/M49 pour votre pays. Cela permettra d'afficher pour votre zone d'intérêt les métriques dynamiques et les indicateurs principaux qui ne sont disponibles que pour les lieux au niveau du pays.

	c.	**Slug** : Insérez un identifiant unique pour le lieu qui contient uniquement des lettres minuscules, des chiffres et des tirets. Les espaces ne peuvent pas être utilisés. Cela identifiera de manière unique votre lieu parmi tous les autres dans le système UNBL. Nous recommandons d'utiliser le bouton **GÉNÉRER UN NOM DE SLUG** pour vous aider à générer un slug approprié.

	d.	**Forme du lieu** : Téléchargez un fichier polygone (ou multipolygone) pour définir votre lieu. Les formats pris en charge sont GeoJSON (.geojson, .geojsonl), les fichiers Google Earth (.kml, .kmz) ou les fichiers de formes ESRI (.zip contenant les fichiers .shp, .dbf, .shx, .prj). Si vous utilisez un GeoJSON, la taille du fichier ne doit pas dépasser 6 Mo. Le système permet des téléchargements jusqu'à 6 Mo, mais nous recommandons fortement d'utiliser des fichiers de 2 Mo maximum pour un rendu et des calculs de métriques optimaux. Si vous utilisez des fichiers Google Earth ou des fichiers de formes ESRI, assurez-vous que le système de référence des coordonnées est WGS-84, également connu sous le nom d'EPSG : 4326.

	Au lieu de télécharger un fichier, vous pouvez dessiner le lieu directement sur la carte. Sélectionnez l'onglet **DESSINER SUR LA CARTE**, cliquez sur le bouton de modification, puis cliquez sur la carte pour ajouter les sommets de votre polygone. Vous pouvez :

	- dessiner plusieurs polygones, ou des polygones comportant des trous ;
	- déplacer un sommet en le faisant glisser, ou ajouter un sommet en cliquant près d'un sommet existant ;
	- supprimer un polygone, et annuler vos modifications récentes ;
	- renommer une forme en double-cliquant sur son nom, en saisissant le nouveau nom et en appuyant sur Entrée.

	Pendant que vous dessinez, vous pouvez utiliser les commandes de la carte pour passer à la carte de base satellite et afficher les étiquettes, les routes ou le globe 3D, ce qui facilite le tracé des côtes, des rivières et d'autres éléments. Vous pouvez également utiliser l'onglet **DESSINER SUR LA CARTE** sur la page de modification d'un lieu pour changer la forme d'un lieu existant.

	e.	Si toutes les informations saisies sont valides, le bouton **ENREGISTRER ET AFFICHER LES DÉTAILS** s'allumera en bleu. Cliquez sur ce bouton pour télécharger votre lieu sur le UNBL.

	![Formulaire « Nouveau lieu » avec Titre, Slug, Type de lieu, chargement du shape et « SAUVEGARDER ET VOIR LES DETAILS »](images/add-places-02.png)

4.	Une fois votre nouveau lieu enregistré, vous serez amené à la page de modification du lieu. Pour que votre lieu soit découvrable et visible dans la vue cartographique, vous devez publier le lieu en activant le bouton bascule **Publié** ![Interrupteur activé](images/icons/toggle-on.png){.inline-icon}. Les lieux non publiés restent dans l'interface d'administration jusqu'à ce que vous soyez prêt à les publier dans la vue cartographique du UNBL.

	![Page de modification d'un parc national avec le bouton bascule « Publié » en surbrillance](images/add-places-03.png)

## Comment modifier des lieux ?

Vous pouvez également apporter des modifications aux lieux existants et visualiser votre lieu sur un fond de carte pour inspecter visuellement que le fichier est correctement orienté dans la vue cartographique. Pour ce faire :

1.	Naviguez vers la page **Lieux** depuis le menu déroulant sur le côté gauche de l'interface d'administration.

2.	Sélectionnez le lieu qui vous intéresse dans la liste des lieux en cliquant sur l'icône ![Modifier (crayon)](images/icons/edit.png){.inline-icon} sur le côté le plus à gauche de l'entrée du lieu.

	![Liste des « Lieux » de l'interface d'administration avec l'icône crayon de modification d'un lieu en surbrillance](images/add-places-04.png)

3.	Cliquez sur le bouton **AFFICHER ET MODIFIER LA FORME** près du coin supérieur droit de la fenêtre du fond de carte pour voir quelques informations géospatiales de base sur votre lieu – y compris les coordonnées de la boîte englobante (étendue), la superficie du lieu en hectares et les coordonnées du point d'origine – et télécharger toute nouvelle version du lieu que vous pourriez avoir à l'avenir.

	![Page de modification du lieu avec le bouton « VOIR ET CHARGER LE SHAPE » au-dessus de la carte en surbrillance](images/add-places-05.png)

4.	Utilisez le bouton **Choisir un fichier** pour télécharger de nouveaux fichiers pour votre lieu mis à jour. Cliquez sur **METTRE À JOUR LA FORME** pour enregistrer vos modifications. Vous pouvez également télécharger votre version actuelle de ce lieu sur votre ordinateur local en tant que GeoJSON en cliquant sur le bouton **Télécharger GeoJSON** (sous la vue cartographique).

	![Panneau du shape avec « Download GeoJSON », « Choisir le fichier » et « METTRE A JOUR LE SHAPE » en surbrillance, près des données de superficie](images/add-places-06.png)

## Comment afficher les métriques pour mes lieux ajoutés ?

Les métriques dynamiques standard du UNBL deviennent automatiquement disponibles pour votre lieu dès que vous le téléchargez sur le UNBL. Pour afficher les métriques dynamiques pour les lieux dans votre espace de travail UNBL :

1.	a) Cliquez sur le bouton **VOIR SUR LA CARTE** en bas de la page de modification du lieu.

	![Bas de la page de modification du lieu, sous Place Metrics, avec « VIEW ON MAP » en surbrillance](images/add-places-07.png)

	**OU**

	b) Naviguez vers la vue cartographique du UNBL en cliquant sur le nom de votre espace de travail dans l'interface d'administration de l'espace de travail dans le coin supérieur gauche, puis cliquez sur **Vue carte**.

	![Menu du nom de l'espace de travail ouvert dans l'interface d'administration, avec une flèche vers « Vue carte »](images/add-places-08.png)

	Dans l'onglet **LIEUX**, recherchez et sélectionnez un lieu téléchargé dans votre espace de travail UNBL.

	!!! note
		Les lieux sont filtrés par type *Pays* par défaut lors de l'ouverture de la vue cartographique UNBL. Si votre lieu est d'une catégorie différente, comme une Aire protégée ou une Zone transfrontalière et non de type *Pays*, vous devez cliquer sur le bouton **RÉINITIALISER** pour effacer tous les filtres, ou développer le menu déroulant **FILTRES** et décocher la case pays et sélectionner votre filtre d'intérêt pour trouver votre lieu.

2.	Lors de la sélection d'un lieu, les métriques dynamiques seront automatiquement affichées dans le panneau de gauche. Elles sont regroupées en tableaux de bord, affichés les uns après les autres : **Métriques** (les métriques dynamiques standard), **Indicateurs Phares** (les deux indicateurs principaux) et **Métriques marines**. Pour accéder directement à un tableau de bord, cliquez sur son nom dans la rangée de boutons en haut du panneau. Cette rangée n'apparaît que lorsqu'un lieu a plus d'un tableau de bord.

	!!! note
		Les métriques d'indicateurs principaux et la métrique Aires Protégées ne sont disponibles que pour les lieux de type *Pays* avec un code de pays ISO3/M49 spécifié. Les lieux qui ne sont pas de type *Pays* n'afficheront donc pas le tableau de bord **Indicateurs Phares**.

	![Panneau du lieu Albanie avec la rangée de boutons des tableaux de bord : « Métriques », « Indicateurs Phares » et « Métriques marines »](images/add-places-09.png)

3.	Activez le bouton bascule ![Interrupteur activé](images/icons/toggle-on.png){.inline-icon} à côté de n'importe quelle métrique spécifique si vous souhaitez visualiser ce jeu de données sur la carte. Cliquez à nouveau sur le bouton bascule ou sur l'icône ![Fermer](images/icons/cross.png){.inline-icon} dans la légende de la couche pour supprimer ce jeu de données de la vue cartographique. Vous pouvez également cliquer sur le titre d'un tableau de bord pour masquer ses métriques, puis cliquer à nouveau pour les afficher.

	![Bouton bascule de la métrique Couverture terrestre mondiale, titre du tableau de bord Métriques et icône de fermeture de la légende en surbrillance, couche affichée sur la carte](images/add-places-10.png)

4.	Cliquez sur l'icône ![Informations](images/icons/info.png){.inline-icon} dans le widget de métrique ou dans la légende de la couche (si vous avez un jeu de données activé) pour visualiser les informations de la couche. Les pages d'information fournissent une brève description des données, les articles scientifiques connexes à lire, les données brutes à télécharger (si disponibles gratuitement) et les spécifications de licence.

	![Icône d'information de la métrique Couverture terrestre mondiale en surbrillance, ouvrant la fenêtre d'informations de la couche](images/add-places-11.png)

5.	Pour télécharger les données récapitulatives de la métrique au format .csv, .tsv ou .json, cliquez sur l'icône ![Télécharger](images/icons/download.png){.inline-icon}. Vous pouvez ensuite choisir de télécharger les données récapitulatives dans votre répertoire local au format valeurs séparées par des virgules, valeurs séparées par des tabulations ou .json. Vous pouvez également télécharger les données à partir des liens sources dans les pages d'information de la couche.

	![Icône de téléchargement d'une métrique en surbrillance, avec un menu proposant CSV, TSV et JSON](images/add-places-12.png){style="width:400px !important" }
