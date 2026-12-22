# WebGIS PMESP · Limites Operacionais

Mapa web dos limites operacionais da Polícia Militar do Estado de São Paulo, com funções e ferramentas úteis para análises espaciais.

O sistema inteiro está no `index.html` (cerca de 15 MB), com bibliotecas e dados embutidos. Basta abrir o arquivo no navegador, sem instalação. O mapa de fundo, a busca de endereços e as rotas precisam de internet.

## Funções

### Busca (canto superior esquerdo)
- Uma barra única para unidades (ex.: "12 BPM", "CPI-5"), municípios, endereços e coordenadas em graus decimais, em graus/minutos/segundos ou em SIRGAS 2000 UTM 23S.
- Endereços: a busca usa primeiro o Nominatim (OpenStreetMap) e, se ele não achar nada, o Photon, que tolera erros de grafia. Os dois usam dados do OpenStreetMap. A tela de rotas usa só o Nominatim.
- A busca de unidades tolera erro de acento e grafia.
- Na engrenagem, dá para ligar e desligar fontes, mudar a ordem de prioridade, usar "parar se encontrado" e permitir múltiplos resultados.

### Menu de ferramentas (lateral esquerda)
| Botão | Função |
|---|---|
| ＋ / － / ⌂ | Zoom e enquadramento do estado |
| 📏 Medição | Distância, área e raio, em metros ou jardas/milhas. Mostra o comprimento de cada segmento e a parcial ao lado do cursor enquanto se desenha. Aceita **raio digitado** em m ou km |
| ✎ Desenho | Ponto, linha, polígono, retângulo, círculo (inclusive com raio digitado) e texto, com cor, espessura e fonte. Permite modificar, excluir um ou todos, e exportar em GeoJSON, KML, GPX ou SHP |
| 🔍 Consultas | Clique, retângulo (ou Ctrl + arrastar), polígono e buffer. Mostra os resultados por camada e, em **Analisar dados**, uma tabela que exporta em CSV, JSON, GeoJSON, KML ou SHP |
| 🚗 Rotas | Origem, destino e paradas, marcados por clique ou digitados. Perfis carro, a pé e bicicleta, com rotas alternativas, itinerário em português e marcadores arrastáveis. Lista os batalhões e as companhias territoriais atravessados e exporta em GPX, KML ou GeoJSON |
| 📍 Rastrear | Trajeto por GPS, com precisão de 50, 20 ou 10 m e opção de manter a tela ativa. Exporta em GPX ou KML |
| 🗂 Ficha da área | Mostra todas as estruturas responsáveis ali (Territorial, Ambiental, Rodoviário, Bombeiros, Trânsito e Município). Exporta em CSV ou GeoJSON |

### Lateral direita
- **Mapa de fundo:** Ruas (Esri, o padrão), Ruas claro (CARTO), OpenStreetMap, Escuro (CARTO), Satélite (Esri) ou nenhum. Abre com 50% de opacidade e 90% de tons de cinza, para destacar os limites. Ajustes de opacidade, saturação e tons de cinza. Se um fundo não carregar, o sistema troca sozinho para outro.
- **Camadas:** árvore por tipo de policiamento, busca de camada, ordem padrão ou alfabética, filtros por atributo (igual, diferente, maior, menor, entre, é nulo, com curingas `*` e `.`) e **Saiba mais**. A opção **Exibir em qualquer zoom** ignora a faixa de escala, e a caixa **Rótulo** de cada camada mostra os rótulos em qualquer zoom. O Saiba mais traz os metadados, o download em GeoJSON, KML, SHP ou CSV, a opção de substituir os dados, o campo do rótulo e o zoom mínimo.
  - **Minhas camadas:** adicionar arquivo (GeoJSON, KML, KMZ, GPX ou SHP zipado, até 50 MB) ou serviço WMS. Pelo botão 🎨 de **simbologia**, dá para mudar cor, espessura, traço, preenchimento, opacidade, tamanho dos pontos, rótulo e cores por categoria de um campo.
  - Também ficam aqui as opacidades das camadas ativas, a legenda e os botões "Desligar todas" e "Restaurar padrão".
- **Legenda:** acompanha as camadas visíveis e os filtros.
- **Compartilhar:** gera um link que guarda o enquadramento, o fundo, as camadas, as opacidades e os filtros.
- **Imprimir / PDF:** título, subtítulo, folha de A4 a A0, retrato ou paisagem, legenda flutuante, fixa ou em página separada, barra de escala, escala fixa e opção de manter a área visível. Antes de imprimir, o mapa é redimensionado ao tamanho real da folha.

### Outros
- **Metadados** (canto superior direito): catálogo com todas as camadas.
- **Rodapé:** coordenadas do cursor (SIRGAS 2000 ou WGS 84 em graus decimais, ou WGS 84 em graus/minutos/segundos, com casas decimais configuráveis) e escala numérica e gráfica.
- **Clique direito no mapa:** copiar coordenadas, Open Location Code, ficha da área, buffer, "rota a partir daqui" e "rota até aqui".
- Funciona em computador, tablet e celular.

## Camadas e cores

Os dados vêm de `BASES SHP 2.zip`, em SIRGAS 2000 geográfico. As cores partiram do *Mapa da estrutura da PM 2026 - NOVO.pdf*. Cada grupo usa uma única cor no mapa.

| Grupo (cor) | Camada exibida | Shapefile | Feições | Aparece a partir do zoom |
|---|---|---|---|---|
| Policiamento Territorial (azul) | Comando Territorial | CMDO_TERRITORIAL | 22 | todos (**ligada ao abrir**) |
| | Batalhão Territorial | BTL_TERRITORIAL | 97 | 8 |
| | Companhia Territorial | CIA_TERRITORIAL | 360 | 9 |
| Policiamento Ambiental (verde) | Comando Ambiental | CMDO_AMB | 1 | todos |
| | Batalhão Ambiental | BTL_AMB | 5 | 8 |
| | Companhia Ambiental | CIA_AMB | 19 | 9 |
| | Pelotão Ambiental | PEL_AMB | 48 | 10 |
| Policiamento Rodoviário (ocre) | Batalhão Rodoviário | LIMITE_BPRV | 6 | todos |
| | Companhia Rodoviária | LIMITE_CIARV | 24 | 8 |
| | Pelotão Rodoviário | LIMITE_PELRV | 56 | 9 |
| Corpo de Bombeiros (vermelho) | Comando de Bombeiros | CMB_BOMBEIRO_2025 | 4 | todos |
| | Grupamento de Bombeiros | LIMITE_GB | 20 | 8 |
| | SubGrupamento de Bombeiros | LIMITE_SGB | 53 | 9 |
| | Pelotão de Bombeiros | LIMITE_PEL_GB | 125 | 10 |
| Policiamento de Trânsito (laranja) | Comando de Trânsito | CMD_CPTRAN | 1 | todos |
| | Batalhão de Trânsito | BTL_CPTRAN | 2 | 8 |
| | Companhia de Trânsito | CIA_CPTRAN | 8 | 9 |
| Base municipal (contorno cinza) | Municípios | IBGE_SP_MUNIC | 645 | 8 |

Estilo por nível: comando com linha grossa; batalhão com linha média; companhia tracejada; pelotão pontilhado. No Rodoviário, cada camada usa o estilo de um nível acima: o batalhão aparece como comando, a companhia como batalhão e o pelotão como companhia. Cada nível tem seus rótulos, e quando dois rótulos se sobrepõem fica o de nível mais alto. A cor do rótulo segue o grupo: azul-escuro no Territorial, verde-escuro no Ambiental, ocre no Rodoviário, vinho nos Bombeiros, laranja-escuro no Trânsito e cinza nos Municípios. Para mudar a cor dos rótulos de um grupo, edite o campo `lbl` em `GROUPS`, no `index.html`.

As divisas foram simplificadas com tolerância de 25 m. Na escala de rua, podem ficar até cerca de 25 m deslocadas do traçado original.

## Manutenção

Edite o `index.html`:

| O que mudar | Onde |
|---|---|
| Camadas | `LAYER_DEFS` |
| Cores dos grupos e dos rótulos | `GROUPS` |
| Traço, preenchimento e zoom de cada nível | `LVL` |
| Mapas de fundo | `BASEMAPS` |

Para testar outros limites sem editar o arquivo, use Camadas › ⓘ Saiba mais › **Substituir dados**. A troca vale só para a sessão aberta.

## Serviços externos e limites de uso

- **Endereços:** Nominatim e Photon, com dados do OpenStreetMap. Os servidores públicos são para uso leve.
- **Rotas:** servidor público do OSRM, sem trânsito em tempo real.
- **Mapas de fundo:** Esri, CARTO e OpenStreetMap. Com o arquivo aberto do disco, o OpenStreetMap fica desabilitado.

## Bibliotecas

Leaflet 1.9, Leaflet-Geoman, Turf, proj4, shpjs, togeojson, shp-write e topojson-client.
