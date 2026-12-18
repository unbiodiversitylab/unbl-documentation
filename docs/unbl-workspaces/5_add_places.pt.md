---
source_rev: 1e4f4c2fe9ae794c085c1ca8af1163701217e0f2
translation_status: machine
---

# Adicionar lugares ao seu espaço de trabalho e visualizar métricas dinâmicas

## Como adiciono lugares?

Adicionar um novo lugar ao seu espaço de trabalho proporciona-lhe a capacidade de utilizar todas as funcionalidades do UNBL para qualquer área de interesse (área protegida, nível administrativo subnacional, área transfronteiriça, limite de comunidade indígena, etc.). Uma vez que o lugar tenha sido adicionado ao seu espaço de trabalho UNBL, poderá: (1) exibir as métricas dinâmicas padrão do UNBL para esta área de interesse; (2) exibir as suas próprias métricas personalizadas (como estatísticas zonais) para esta área de interesse; e (3) recortar qualquer camada raster publicada na plataforma pública UNBL (com uma licença de acesso aberto) para esta área de interesse e depois descarregá-la como um ficheiro GeoTIFF para trabalho adicional num software SIG de desktop. Adicionar um lugar envolve carregar um ficheiro vetorial (polígono ou multipolígono) para o UNBL. Para obter mais informações sobre a confidencialidade dos dados transferidos, consulte a nossa [ficha informativa sobre segurança de dados](data_security.pt.md).

Para adicionar um novo lugar:

1.	Navegue até à página **Places** do menu suspenso no lado esquerdo da interface de administração.

2.	Clique no botão **CREATE NEW PLACE**.

	![Página 'Places' da interface de administração com o menu 'Places' e o botão 'CREATE NEW PLACE' destacados](images/add-places-01.png)

3.	Na página **New place** que aparece, preencha a seguinte informação:

	a.	**Title**: Insira o nome do lugar. Recomendamos mantê-los curtos e claros. Atualmente, não são permitidos caracteres especiais.

	b.	**Place type**: Selecione a classe apropriada do menu suspenso. Isto será útil para filtrar as suas pesquisas mais tarde. Pode escolher entre **Biome or Ecosystem**, **Community and Indigenous Area**, **Country**, **Cross-Boundary Area**, **Marine**, **Other Jurisdiction**, **Protected Area**, **Species Range** ou **Study Area**.

	!!! note
		Ao escolher o tipo **Country**, ser-lhe-á pedido que introduza, opcionalmente, um código de país ISO3/M49 para o seu país. Isto permitirá que as métricas dinâmicas e os indicadores principais disponíveis apenas para lugares ao nível de país sejam exibidos para a sua área de interesse.

	c.	**Slug**: Insira um identificador único para o lugar que contenha apenas letras minúsculas, números e hífens. Não podem ser usados espaços. Isto identificará de forma única o seu lugar de todos os outros dentro do sistema UNBL. Recomendamos usar o botão **GENERATE A SLUG NAME** para o ajudar a gerar um slug apropriado.

	d.	**Place shape**: Carregue um ficheiro de polígono (ou multipolígono) para definir o seu lugar. Os formatos suportados são GeoJSON (.geojson, .geojsonl), ficheiros Google Earth (.kml, .kmz) ou ESRI Shapefiles (.zip contendo ficheiros .shp, .dbf, .shx, .prj). Se usar um GeoJSON, o tamanho do ficheiro não deve ser maior que 6MB. O sistema permite carregamentos até 6MB, mas recomendamos fortemente usar ficheiros não maiores que 2MB para renderização ótima e cálculos de métricas. Se usar ficheiros Google Earth ou ESRI Shapefiles, assegure-se de que o sistema de referência de coordenadas é WGS-84, também conhecido como EPSG: 4326.

	Em vez de carregar um ficheiro, pode desenhar o lugar diretamente no mapa. Selecione o separador **DESENHAR NO MAPA**, clique no botão de edição e, em seguida, clique no mapa para adicionar os vértices do seu polígono. Pode:

	- desenhar vários polígonos, ou polígonos com buracos;
	- mover um vértice arrastando-o, ou adicionar um vértice clicando perto de um já existente;
	- eliminar um polígono e anular as suas alterações recentes;
	- mudar o nome de uma forma clicando duas vezes no nome, escrevendo o novo nome e premindo Enter.

	Durante o desenho, pode utilizar os controlos do mapa para mudar para o mapa base de satélite e para mostrar etiquetas, estradas ou o globo 3D, o que facilita traçar linhas de costa, rios e outros elementos. Também pode utilizar o separador **DESENHAR NO MAPA** na página de edição de um lugar para alterar a forma de um lugar existente.

	e.	Se toda a informação introduzida for válida, o botão **SAVE AND VIEW DETAILS** acenderá em azul. Clique neste botão para carregar o seu lugar para o UNBL.

	![Formulário 'New place' com Título, Slug, Tipo de lugar, carregamento do ficheiro de forma e 'SAVE AND VIEW DETAILS'](images/add-places-02.png)

4.	Uma vez que guarde o seu novo lugar, será levado para a página de edição do lugar. Para que o seu lugar seja descobrível e visível na vista do mapa, deve publicar o lugar ativando o botão de alternância **Published** ![Interruptor ligado](images/icons/toggle-on.png){.inline-icon}. Os lugares não publicados permanecem na interface de administração até que esteja pronto para publicá-los na vista do mapa UNBL.

	![Página de edição de um parque nacional com o botão de alternância 'Published' destacado](images/add-places-03.png)

## Como edito lugares?

Também pode fazer edições a lugares existentes e ver o seu lugar num mapa base para inspecionar visualmente se o ficheiro está corretamente orientado na vista do mapa. Para fazer isto:

1.	Navegue até à página **Places** do menu suspenso no lado esquerdo da interface de administração.

2.	Selecione o lugar que lhe interessa da lista de lugares clicando no ícone ![Editar (lápis)](images/icons/edit.png){.inline-icon} no lado mais à esquerda da entrada do lugar.

	![Lista 'Places' da interface de administração com o ícone de lápis para editar um lugar destacado](images/add-places-04.png)

3.	Clique no botão **VISUALIZAR E EDITAR FORMA** perto do canto superior direito da janela do mapa base para ver alguma informação geoespacial básica sobre o seu lugar – incluindo coordenadas da caixa delimitadora (extensão), área do lugar em hectares e as coordenadas do ponto de origem – e carregar quaisquer novas versões do lugar que possa ter no futuro.

	![Página de edição do lugar com o botão 'VIEW AND UPLOAD SHAPE' acima do mapa destacado](images/add-places-05.png)

4.	Use o botão **Choose File** para carregar novos ficheiros para o seu lugar atualizado. Clique em **UPDATE SHAPE** para guardar as suas alterações. Também pode descarregar a sua versão atual deste lugar para o seu computador local como um GeoJSON clicando no botão **Download GeoJSON** (abaixo da vista do mapa).

	![Painel da forma com 'Download GeoJSON', 'Choose File' e 'UPDATE SHAPE' destacados junto aos dados de área](images/add-places-06.png)

## Como mostro métricas para os meus lugares adicionados?

As métricas dinâmicas padrão do UNBL tornam-se automaticamente disponíveis para o seu lugar assim que o carrega no UNBL. Para exibir métricas dinâmicas para lugares dentro do seu espaço de trabalho UNBL:

1.	a) Clique no botão **VIEW ON MAP** na parte inferior da página de edição do lugar.

	![Parte inferior da página de edição do lugar, abaixo de Place Metrics, com 'VIEW ON MAP' destacado](images/add-places-07.png)

	**OU**

	b) Navegue até à vista do mapa UNBL clicando no nome do seu espaço de trabalho na interface de administração do espaço de trabalho no canto superior esquerdo, e depois clique em **Map View**.

	![Menu do nome do espaço de trabalho aberto na interface de administração, com uma seta para 'Map View'](images/add-places-08.png)

	No separador **PLACES**, pesquise e selecione um lugar carregado no seu espaço de trabalho UNBL.

	!!! note
		Os lugares são filtrados por tipo *Country* por defeito ao abrir a vista do mapa UNBL. Se o seu lugar for de uma categoria diferente, como Protected Area ou Cross-Boundary Area e não tipo *Country*, então precisa de clicar no botão **CLEAR** para limpar todos os filtros, ou expandir o menu suspenso **FILTERS** e desmarcar a caixa de país e selecionar o seu filtro de interesse para encontrar o seu lugar.

2.	Ao selecionar um lugar, as métricas dinâmicas serão automaticamente exibidas no painel esquerdo. Estão agrupadas em painéis, apresentados uns a seguir aos outros: **Métricas** (as métricas dinâmicas padrão), **Indicadores de Referência** (os dois indicadores principais) e **Métricas marinhas**. Para ir diretamente para um painel, clique no respetivo nome na fila de botões no topo do painel esquerdo. A fila só aparece quando um local tem mais de um painel.

	!!! note
		As métricas de indicadores principais e a métrica Protected Area apenas estão disponíveis para lugares de tipo *Country* com um código de país ISO3/M49 especificado. Os lugares que não sejam do tipo *Country* não apresentarão, portanto, o painel **Indicadores de Referência**.

	![Painel do lugar Albânia com a fila de botões dos painéis: 'Métricas', 'Indicadores de Referência' e 'Métricas marinhas'](images/add-places-09.png)

3.	Ative o botão de alternância ![Interruptor ligado](images/icons/toggle-on.png){.inline-icon} ao lado de qualquer métrica específica se quiser ver este conjunto de dados no mapa. Clique no botão de alternância novamente ou no ícone ![Fechar](images/icons/cross.png){.inline-icon} na legenda da camada para remover este conjunto de dados da vista do mapa. Também pode clicar no título de um painel para ocultar as respetivas métricas e voltar a clicar para as mostrar.

	![Botão de alternância da métrica Cobertura terrestre global, título do painel Métricas e ícone de fechar da legenda destacados, com a camada no mapa](images/add-places-10.png)

4.	Clique no ícone ![Informações](images/icons/info.png){.inline-icon} no widget de métricas ou na legenda da camada (se tiver um conjunto de dados alternado) para ver a informação da camada. As páginas de informação fornecem uma breve descrição dos dados, artigos relacionados para ler, dados brutos para descarregar (se disponíveis gratuitamente) e especificações de licença.

	![Ícone de informação da métrica Cobertura terrestre global destacado, abrindo a janela de informação da camada](images/add-places-11.png)

5.	Para descarregar dados de resumo para a métrica em formato .csv, .tsv ou .json, clique no ícone ![Descarregar](images/icons/download.png){.inline-icon}. Pode então escolher se descarrega dados de resumo para o seu diretório local em formato de valores separados por vírgulas, valores separados por tabulações ou formato .json. Também pode descarregar os dados de links de fonte nas páginas de informação da camada.

	![Ícone para descarregar os dados de uma métrica destacado, com um menu que oferece CSV, TSV e JSON](images/add-places-12.png){style="width:400px !important" }
