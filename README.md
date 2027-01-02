<p align="center">
  <a href="https://gustavomurai.github.io/Rota-Trip/"><img src="docs/rota-trip.svg" width="100%" alt="Rota Trip — Sua viagem no mapa, em vídeo"></a>
</p>

<p align="center">
  Combine carro, moto, avião, trem, metrô e barco na mesma viagem.<br>
  Adicione fotos às paradas e exporte o mapa animado em MP4.
</p>

<p align="center">
  <a href="https://gustavomurai.github.io/Rota-Trip/"><img src="docs/abrir-editor.svg" width="192" alt="Abrir o editor Rota Trip"></a>
</p>

<p align="center">
  <a href="https://gustavomurai.github.io/Rota-Trip/docs/pt/demo.mp4">Assistir à demonstração</a> &nbsp; · &nbsp;
  <a href="https://gustavomurai.github.io/Rota-Trip/guide/pt.html">Guia ilustrado</a>
</p>

[![Prévia do editor em português. Um avião segue de Veneza a Paris sobre um mapa noturno dos Alpes.](docs/trip-alpes.png)](https://gustavomurai.github.io/Rota-Trip/)

<p align="center">
  <strong>Munique → Innsbruck → Veneza → Paris</strong><br>
  <a href="test/Rota-Trip-Alpes.zip?raw=true">Baixar este projeto dos Alpes em ZIP</a>
</p>

## Seu primeiro vídeo

O [editor](https://gustavomurai.github.io/Rota-Trip/) é gratuito e funciona no navegador, sem cadastro. Para experimentar, faça uma viagem de Chicago a Santa Mônica.

1. **Abra a Rota 66.** Na aba **Rota**, selecione **Carro** e clique em **Exemplo · Rota 66**. Pressione <kbd>Espaço</kbd> para assistir.
2. **Ajuste o ritmo.** Digite os segundos ao lado de cada veículo. Apague o número para voltar ao cálculo automático.
3. **Personalize uma parada.** Abra a seta ao lado da cidade, adicione uma foto e escreva a legenda de chegada. Em **Roteiro**, dê um título ao vídeo.
4. **Exporte o MP4.** Em **Exportar**, escolha o formato e clique em **Exportar MP4**. Mantenha a aba visível até o download começar.

> **Quer editar depois?** Em **Rota**, clique em **Salvar viagem com fotos · ZIP**. Para retomar, escolha **Importar GPX / GeoJSON / GTFS / ZIP** e abra o arquivo. Guarde modelos e imagens de veículos personalizados à parte.

## Como trocar de transporte no caminho

Para fazer uma viagem de **carro → trem → carro**, comece com **Carro** e adicione quatro paradas. Veja um exemplo no norte da Itália.

| Saída | Chegada | Transporte |
| --- | --- | --- |
| Treviso | Venezia Mestre | Carro |
| Venezia Mestre | Padova Stazione FS | **Trem** |
| Padova Stazione FS | Vicenza | Carro |

Toque em **Carro** entre as duas estações e selecione **Trem**. Os outros trechos continuam de carro. Os seis ícones no topo abrem viagens separadas.

<details>
<summary><strong>Como o editor calcula os seis tipos de percurso?</strong></summary>

- **Carro** segue as estradas atuais pelo OSRM. As 29 paradas da [Rota 66](test/preview.mp4?raw=true) aproximam o caminho histórico.
- **Moto** usa a mesma rede do carro, sem restrições específicas para motocicletas.
- **Avião** segue um arco geodésico entre aeroportos. Use códigos como GRU e SCL. Após a pausa no terminal, a cena passa para a pista. A pista e a altitude são ilustrativas. Sem dados de pista, o voo usa o ponto de referência do aeroporto.
- **Trem** segue trilhos conectados por até 1.500 km entre paradas, em buscas de até 180 km de diagonal.
- **Metrô** procura estações conectadas em uma área com até 90 km de diagonal.
- **Barco** usa linhas de barcas mapeadas. Para travessias oceânicas, selecione **Mar aberto**.

Em um traçado fixo importado, trocar o veículo preserva o caminho. Os trajetos são estimativas para animação. Confirme horários e serviços com a operadora.

</details>

## Personalize a animação

- **Veículos** · Escolha o modelo, a cor e o tamanho ou importe [uma picape 3D](https://gustavomurai.github.io/Rota-Trip/test/pickup.glb).
- **Mapa** · Escolha o estilo do mapa e ajuste a cor, a espessura e o brilho do rastro.
- **Câmera** · Siga o veículo, estabilize a imagem no relevo ou ative a neblina distante. Ela começa desligada.
- **Tempo** · Alterne entre **Por trecho** e **Tempo total** sem perder seus ajustes. Regule o som, que começa desligado, e confira **Ver cena final**. A abertura, as pausas e o final são somados ao tempo em movimento.

<details>
<summary><strong>Temas, acessibilidade e controles no celular</strong></summary>

Clique na paleta ao lado de **Novo** para trocar o tema, ampliar os controles ou reduzir as animações. A interface está disponível em português, inglês, espanhol e russo.

Em **Filtro para daltonismo**, escolha protanopia, deuteranopia ou tritanopia. Ajuste a intensidade de **0 a 10** com as amostras de cor. A opção **Aplicar também à prévia** muda o mapa na tela. O MP4 mantém as cores originais.

No celular, use os botões ao lado da linha do tempo para ampliar a edição ou a prévia. Toque novamente para voltar à tela dividida.

</details>

## Escolha o formato do vídeo

| Formato | Em 1080p | Onde usar |
| --- | --- | --- |
| **9:16** | 1080 × 1920 | Reels, Shorts e TikTok |
| **16:9** | 1920 × 1080 | YouTube e apresentações |
| **4:5** | 1080 × 1350 | Feed vertical |
| **1:1** | 1080 × 1080 | Feed quadrado |

Para exportar, prefira Chrome ou Edge no computador com internet. O editor usa WebGL e WebCodecs. Os codecs disponíveis dependem do dispositivo.

A assinatura do Rota Trip aparece em todos os quadros. Em **Mapa → Créditos do mapa**, escolha quando exibir a atribuição cartográfica. Ao publicar, inclua na descrição do vídeo o crédito abaixo.

> © OpenStreetMap contributors · https://www.openstreetmap.org/copyright

## Arquivos e suporte

<details>
<summary><strong>Importar GPS, transporte público, modelos e estilos</strong></summary>

- **GPX ou GeoJSON** — Importe o percurso, avance até um ponto da gravação e escolha **Adicionar parada neste instante**. **Baixar GeoJSON** preserva o traçado e a fonte, sem as fotos e os ajustes.
- **GTFS** — Abra o arquivo `shapes.txt` da operadora e escolha o identificador da linha no sentido desejado.
- **GLB ou imagem** — Em **Veículos → Importar veículo**, escolha um GLB estático de até 20 MiB com texturas incorporadas ou uma imagem com a frente do veículo para cima.
- **Estilo** — Em **Roteiro → Salvar estilo**, guarde um JSON para reaproveitar o visual em outra viagem. Locais, fotos e textos ficam de fora.

</details>

<details>
<summary><strong>Preparar um ZIP manualmente</strong></summary>

Use uma viagem exportada como modelo. Inclua um único `.geojson` do tipo `FeatureCollection` com uma `LineString` e 2 a 200 pontos `Point` em ordem de viagem. Use longitude e latitude, nessa ordem. A primeira e a última parada devem coincidir com as extremidades da linha.

Cada parada precisa de `properties.name`. Se houver fotos, indique caminhos relativos ao GeoJSON em `properties.photos`, como `["fotos/ponte.jpg", "fotos/praca.png"]`.

Use ZIP sem senha, sem compressão ou com Deflate. O limite é de 100 MiB para o ZIP, 8 MiB para o GeoJSON e 128 fotos JPEG ou PNG de até 20 MiB cada. O espaço disponível no navegador também limita a importação.

</details>

<details>
<summary><strong>Privacidade e rascunhos</strong></summary>

O navegador guarda os rascunhos e as fotos. O dispositivo gera o MP4. Trocar de navegador, perfil ou aparelho pode deixar os rascunhos inacessíveis. Antes de usar **Novo**, salve cada viagem que deseja manter. A confirmação de três segundos apaga todos os rascunhos.

O editor usa serviços externos para mapas, relevo, fontes, bibliotecas e rotas. Buscas podem enviar nomes e coordenadas. Para evitar o envio de texto ao Photon enquanto digita, desmarque as sugestões em **Rota** antes de pesquisar. Evite endereços sensíveis e guarde o ZIP em local privado.

</details>




---

**Dados e licenças** · [Licença MIT do Rota Trip](LICENSE)

- **Mapas e rotas** · © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) sob ODbL, OpenFreeMap, OpenMapTiles, OSRM, Overpass, AWS Terrain Tiles e NASA GIBS.
- **Voos** · Aeroportos e pistas de [OurAirports](https://ourairports.com/data/). Telemetria de Kuangwei Hwang sob [MIT](routes/FLIGHT-LICENSE.txt).
- **Rotas marítimas** · Eurostat SeaRoute sob [EUPL](routes/MARNET-LICENSE.txt).

<p align="center"><strong><a href="https://gustavomurai.github.io/Rota-Trip/">Abrir o Rota Trip</a></strong></p>
