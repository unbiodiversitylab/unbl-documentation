---
source_rev: 050e116044ed36e49bf248d0e634a6c453b367db
translation_status: machine
---

# Como posso recortar e exportar conjuntos de dados?

Os utilizadores registados no UN Biodiversity Lab podem:

- Recortar conjuntos de dados raster para uma área de interesse e descarregá-los para utilização num software SIG para computador — esta função permite aos utilizadores aceder aos dados subjacentes, evitando ao mesmo tempo a largura de banda e o espaço de armazenamento necessários para descarregar e trabalhar com um conjunto de dados global;

- Descarregar o ficheiro de limites de uma área de interesse no formato GeoJSON para utilização num software SIG para computador.

<details class="unbl-video">
  <summary>▶️ Prefere vídeo? Clique aqui!</summary>

  <div class="video-wrapper">
    <iframe
      src="https://www.youtube-nocookie.com/embed/QWW4Dm1ssBg"
      title="UNBL tutorial"
      frameborder="0"
      allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      allowfullscreen>
    </iframe>
  </div>
</details>

Para o fazer:

1.	Certifique-se de que iniciou sessão na sua conta (consulte [Como me registo ou inicio sessão?](1_register.md)).

2.	Clique no separador **LOCAIS** e selecione os seus locais de interesse.

3.	Clique no ícone ![Mais opções (três pontos)](images/icons/ellipsis-icon.png){.inline-icon} à direita do nome do país e clique em **Baixar GeoJSON** para descarregar o ficheiro de limites da sua área de interesse, ou clique em **Recortar e Exportar Camadas** se pretender recortar e descarregar um conjunto de dados específico. Se escolher a última opção, siga os passos adicionais 4 a 7 descritos abaixo.

	![Página do local Colômbia com o menu de três pontos aberto e destacado, com 'Recortar e Exportar Camadas' e 'Baixar GeoJSON'](images/clip-export-01.png)

4.  Escreva o nome do conjunto de dados que pretende descarregar ou selecione-o na lista **Selecione a camada para download**. Se o conjunto de dados contiver várias camadas, por exemplo uma por ano, selecione a que pretende descarregar na segunda lista, **Selecione a camada secundária de** seguido do nome do conjunto de dados. Alguns conjuntos de dados não podem ser descarregados devido a restrições do fornecedor ou da licença. Tem a opção de descarregar as camadas recortadas em formato raster GeoTIFF ou em formato de ficheiro de imagem PNG.

5. Clique em **BAIXAR**.

	- A fonte de dados selecionada será recortada para a caixa delimitadora em torno do país.

	- É adicionada uma pequena margem (buffer) à caixa delimitadora, que alarga ligeiramente a área do raster recortado. Isto ajuda a garantir que eventuais incongruências entre o limite nacional utilizado no UNBL e o ficheiro oficial de limites nacionais que pretenda utilizar não resultem em perda de dados. Pressupõe-se que as diferenças sejam potencialmente pequenas. Se não for o caso, contacte-nos através de <support@unbiodiversitylab.org> para obter assistência.

	!!! note
		Se estiver a descarregar GeoTIFFs, estes são dados brutos e não incluem informações de estilo.

	![Painel de recorte e exportação da Colômbia com 'Densidade de Carbono da Biomassa Acima e Subterrânea 2010' e a camada secundária 'Densidade de Carbono da Biomassa Acima do Solo 2010' selecionadas e visíveis no mapa; as duas listas de camadas, PNG ou GeoTIFF e 'BAIXAR' destacados](images/clip-export-02.png)

6.	Aceda ao ficheiro comprimido .zip descarregado na sua pasta de transferências assim que a transferência estiver concluída.

7.	Os dados descarregados podem ser abertos em qualquer software SIG para análise adicional.
