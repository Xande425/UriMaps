# UriMaps 🗺️

**UriMaps** é um projeto acadêmico de Ciência da Computação desenvolvido em 2026, pelos alunos:Alexandre Barbieri, João Vitor Delanora, Paulo Muradas e Vicente Fontana para calcular e visualizar rotas entre pontos do campus da URI usando o **algoritmo de Dijkstra**.

🔗 **Acesse o site:** https://xande425.github.io/UriMaps/

## Funcionalidades

- Seleção de origem e destino entre os locais cadastrados, com sugestões de preenchimento.
- Cálculo do menor caminho com base nas distâncias das conexões do campus.
- Visualização dos **vértices** e das **arestas permanentes** do grafo sobre um mapa de satélite.
- Destaque da rota calculada, com marcadores distintos de origem e destino.
- Exibição da distância total, do tempo estimado de caminhada e da sequência de locais percorridos.
- Botões para **inverter a rota** e **centralizar o mapa**.
- Mensagens de erro para campos vazios, locais inválidos, origem igual ao destino e trajetos indisponíveis.
- Interface adaptada para computadores e celulares.

## Tecnologias utilizadas

- **HTML5:** estrutura das páginas e dos formulários.
- **CSS3:** identidade visual e responsividade.
- **JavaScript:** validação, modelagem do grafo e cálculo de rotas.
- **Leaflet 1.9.4:** exibição e interação com o mapa.
- **Esri World Imagery:** camada de imagens de satélite.
- **Bootstrap Icons:** ícones da interface.

## Como funciona

O campus é representado como um **grafo ponderado**:

- **Vértices:** pontos de interesse, como prédios, cruzamentos e estacionamentos.
- **Arestas:** conexões possíveis entre esses pontos.
- **Pesos:** distâncias aproximadas, em metros, atribuídas às conexões.

O algoritmo de **Dijkstra** calcula o caminho de menor distância entre os pontos escolhidos. Algumas ligações são **direcionadas** para representar trechos de mão única; por isso, uma rota pode estar disponível em um sentido e indisponível no sentido contrário.

O tempo de caminhada é uma **estimativa**, calculada considerando velocidade média de **5 km/h**. Não representa tempo real de deslocamento.

## Como usar

1. Abra o [UriMaps](https://xande425.github.io/UriMaps/).
2. Escolha um ponto de **origem** e outro de **destino**.
3. Clique em **Calcular rota**.
4. Consulte o trajeto no mapa, a distância, o tempo estimado e a sequência de pontos.
5. Use **Inverter origem e destino** para trocar os campos ou **Centralizar mapa** para retornar à visualização inicial.

## Executar localmente

1. Baixe ou clone este repositório.
2. Mantenha os arquivos `index.html`, `style.css` e `script.js` na mesma pasta.
3. Abra `index.html` no navegador ou utilize a extensão **Live Server** no VS Code.

A aplicação não exige instalação de pacotes nem um servidor de backend. **É necessária conexão com a internet** para carregar as bibliotecas externas e a camada de satélite.

## Estrutura do projeto

```text
UriMaps/
├── index.html    # Estrutura da interface
├── style.css     # Estilos e responsividade
├── script.js     # Grafo, Dijkstra e interação com o mapa
└── README.md     # Documentação
```

## Limitações e observações

- Os locais e as conexões são previamente cadastrados no código; não há atualização automática das vias.
- As distâncias são aproximadas e não substituem sinalização ou orientação presencial.
- O mapa mostra as conexões, mas não diferencia visualmente o sentido das vias de mão única; essa restrição é respeitada pelo cálculo do algoritmo.
- O cálculo das rotas acontece no JavaScript do navegador. A aplicação não possui cadastro de usuários ou banco de dados próprio; recursos externos do mapa e bibliotecas são carregados de serviços de terceiros.

## Sobre

Projeto desenvolvido para fins acadêmicos no curso de **Ciência da Computação**, em 2026, com foco na aplicação prática de **grafos, algoritmos de caminhos mínimos e desenvolvimento web**.

## Créditos

**Projeto:** UriMaps — 2026

**Equipe do projeto UriMaps:**
Alexandre Barbieri, João Vitor Delanora, Paulo Muradas e Vicente Fontana.

Projeto acadêmico desenvolvido para o curso de Ciência da Computação Uri 2026.