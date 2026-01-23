Projeto Distância Geoespacial entre Hospitais da Região do Cariri Cearense
---
**Introdução**

O projeto tem por finalidade medir as distancias entre os hospitais da região do cariri, se trata apenas de um estudo simples sobre as bibliotecas pandas e follium.
Para além da sintaxe, os estudos focaram na manipulação de dados utilizando um banco simples CSV com alguns hospitais da região para a vizualisação das funções criadas a partir do estudo das documentações de cada biblioteca.

---

**Descrição**

O projeto funciona como uma ferramenta de inteligência geoespacial aplicada à logística de saúde. De forma prática, ele transforma uma lista de endereços em um ambiente visual e calculável.
As funcionalidades se dão por:

**1. Tradução de Dados para o Mapa**

O codigo parte da leitura de um CSV e converte linhas de texto em pontos geográficos reais. Ele identifica a latitude e longitude de cada hospital e os posiciona em um mapa interativo, permitindo que você visualize a distribuição espacial da rede de saúde na região.

**2. Cálculo de Trajetos Reais**

Diferente de uma régua comum que mede apenas linhas retas, o projeto utiliza um motor de roteamento (OSRM). Isso significa que ele:
  - Identifica as ruas e rodovias existentes.
  - Traça o caminho exato que uma ambulância ou veículo percorreria.
  - Retorna a distância precisa em quilômetros considerando as curvas e o traçado urbano.

**3. Interface de Medição e Visualização**

O projeto entrega um mapa navegável onde é possível:

- Clicar nos marcadores para ver o nome do hospital.
- Visualizar a rota desenhada na cor escolhida (ex: roxo).
- Verificar a distância ao passar o mouse sobre a linha.
- Medir manualmente qualquer outra área ou distância usando uma ferramenta de régua integrada.

---
**Resultados do Projeto**

A partir do tratamento de dados do CSV utilizando Folium, Numpy e Matplotlib consegui fazer a construção do mapa utilizando os recursos do OpenStreetMap. Com isso acabei chegando ao resultado indicado no projeto, um recurso sólido que acaba por mensurar as distancias reais utilizando API OSRM (Open Source Routing Machine) um recurso externo utilizado para calcular o trajeto real pelas ruas.

---
**Tecnologias e Referencias**

Documentação de Bibliotecas e APIs
    - PYTHON SOFTWARE FOUNDATION. **Pandas: powerful Python data analysis toolkit**. Disponível em: https://pandas.pydata.org/docs/. Acesso em: 22 jan. 2026.
    - FOLIUM. **Folium: Python data, Leaflet.js maps**. Disponível em: https://python-visualization.github.io/folium/latest/. Acesso em: 22 jan. 2026.
    - OSRM. **Open Source Routing Machine API**: Project OSRM. Disponível em: http://project-osrm.org/docs/v5.24.0/api/. Acesso em: 22 jan. 2026.

Mapas e Estilização
    - CARTO. **CartoDB Positron: Map Tiles**. Disponível em: https://carto.com/basemaps/. Acesso em: 22 jan. 2026.
    - FONTAWESOME. **Font Awesome: Icons and Tools**. Disponível em: https://fontawesome.com/. Acesso em: 22 jan. 2026.

Software e Ambiente de Desenvolvimento
    - PYTHON. **Python Language Reference, version 3.x**. Python Software Foundation. Disponível em: https://www.python.org/. Acesso em: 22 jan. 2026.

---
