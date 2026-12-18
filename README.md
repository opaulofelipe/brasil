# GeoBrasil

Jogo de adivinhação geográfica do Brasil, com panoramas Mapillary, mapa Leaflet/OpenStreetMap e interface responsiva.

## Instalação

1. Extraia o ZIP.
2. Envie todos os arquivos e pastas extraídos para a raiz do repositório (incluindo a pasta `vendor`).
3. Habilite o GitHub Pages na branch e pasta desejadas e abra a URL publicada. Nenhuma etapa de compilação é necessária.

Também é possível servir a pasta localmente por HTTP:

```bash
python -m http.server 8000
```

Abra http://localhost:8000 no navegador. É necessária conexão à internet e suporte a WebGL para as imagens e aos servidores de mapas. As bibliotecas foram incluídas na pasta vendor para evitar dependência de CDN no carregamento do código.

## Como jogar

- Cinco rodadas com regiões brasileiras sorteadas em ordem aleatória.
- Gire a câmera, aproxime e use as setas disponíveis na imagem para explorar.
- O mapa de palpites mostra cidades e estados de acordo com o zoom.
- Marque um ponto e confirme. A distância é calculada em relação à coordenada original da rodada, mesmo depois de explorar.
- Até 1 km vale 100 pontos. A pontuação decai exponencialmente, com metade dos pontos a cada 250 km adicionais. Uma partida vale até 500.
- O recorde pessoal e os locais recentemente jogados são guardados no navegador. Nenhuma conta do jogador é necessária.

## Dados

O catálogo inicial foi obtido por meio da API do Mapillary em dezembro de 2026: 260 identificadores de panoramas esféricos em 23 cidades das cinco regiões. 240 registros têm outro panorama da mesma sequência a menos de 500 m dentro da amostra consultada. Isso indica proximidade e sequência, mas não garante que todas as setas espaciais estejam disponíveis. O carregamento tenta automaticamente outra imagem quando a anterior não está disponível.

O arquivo `data.js` contém o catálogo e as áreas de pesquisa. O aplicativo prefere sequências com vizinhos, evita repetir pontos próximos e distribui as rodadas pelas cinco regiões quando há imagens disponíveis. Uma consulta complementar à API é feita somente se necessário para recuperar novas localizações. Não há garantias de cobertura de qualquer rua ou município específico.

As imagens são de colaboradores do Mapillary, licenciadas em CC BY-SA. A atribuição nativa do visualizador é mantida. O mapa usa dados OpenStreetMap, com créditos no mapa. Os nomes reais em placas e fachadas permanecem visíveis. O jogo não insere endereços nem rótulos virtuais de nomes no pavimento.

## Configuração

O arquivo `config.js` contém o Client Access Token informado pelo responsável. Esse tipo de token é usado em código para navegador; poderá ser visto por quem abrir o código do site publicado. Nunca inclua o Client Secret. Se desejar substituir o token, edite somente esse arquivo.

## Validação

- API consultada com sucesso e 260 imagens panorâmicas retornadas.
- Em cinco pontos amostrados (um em cada região), a API retornou o tipo spherical e a URL da fotografia respondeu com JPEG e HTTP 200.
- Lógica JavaScript de pontuação e fluxo de cinco rodadas, seleção de palpite, resultado, recorde e reinício testada com simuladores de componentes.
- Teste real no Chromium com WebGL: abertura do panorama em São Paulo, carregamento do mapa OpenStreetMap, seleção de um palpite e cálculo de resultado confirmados visualmente.
- A navegação entre panoramas de todas as localidades e os gestos em celular físico não foram verificados exaustivamente. Caso ocorra algum erro, informe a tela e o dispositivo/navegador usado.
