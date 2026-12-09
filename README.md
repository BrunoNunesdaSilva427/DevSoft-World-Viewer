# DevSoft World Viewer

Painel de vigilância global em uma única página HTML. Reúne aviões, navios, satélites, ISS, clima, câmeras, ciberataques, ocorrências, trânsito e rádio em um mapa interativo, com controle total por teclado, transceptor de rádio amador embutido num painel e dados organizados para serem lidos por uma IA.

Copyright © 2026 Bruno Nunes da Silva

---

## Sumário

1. [Como executar](#como-executar)
2. [Visão geral da tela](#visão-geral-da-tela)
3. [Camadas do mapa](#camadas-do-mapa)
4. [Fontes de dados](#fontes-de-dados)
5. [Atalhos de teclado](#atalhos-de-teclado)
6. [Recursos especiais](#recursos-especiais)
7. [Transceptor (painel embutido)](#transceptor-painel-embutido)
8. [Exportação para IA](#exportação-para-ia)
9. [API para agentes (`window.OLHO`)](#api-para-agentes-windowolho)
10. [Parâmetros na URL](#parâmetros-na-url)
11. [Limitações conhecidas](#limitações-conhecidas)
12. [Estrutura técnica](#estrutura-técnica)

---

## Como executar

O projeto é um único arquivo: `index.html`. Não precisa de instalação nem de build.

**Opção 1 (recomendada): servidor local**

```bash
python -m http.server 8000
```

Depois abra `http://localhost:8000/index.html`.

Se você tiver o `serve.py` (com proxy), use `python serve.py`. O proxy local (`/proxy?url=`) ajuda a contornar bloqueios de CORS e a abrir câmeras de alguns sites.

**Opção 2: abrir o arquivo direto**

Funciona para a maior parte, mas:

- o player do YouTube não incorpora (erro 153) quando a página é aberta como `file://`;
- a geolocalização pode ser bloqueada pelo navegador.

É necessária conexão com a internet, pois mapas, bibliotecas e todas as fontes são carregados de serviços externos.

---

## Visão geral da tela

| Área | Conteúdo |
|---|---|
| **Cabeçalho** | Título, botões de ação (Atalhos, Legenda, OSINT, Perguntar, Diretor, MCP, Transceptor, Copiar p/ IA), relógio UTC e status das fontes |
| **Barra de indicadores** | Aviões, satélites, ISS, câmeras, ciberataques, ocorrências, navios, trânsito, rádios, clima e centro/zoom do mapa |
| **Painel esquerdo** | Camadas e opções, comandos, busca de local e lista de fontes com status |
| **Mapa** | Mapa Leaflet com bússola, mira central, legenda, rádio, cabine (HUD), barra do Modo Diretor e o painel do Transceptor (sobre o mapa, quando aberto) |
| **Painel direito** | Alvo selecionado, ciberataques, ocorrências, clima, imagens recentes e câmeras próximas |
| **Barra de status** | Último comando, filtros ativos e modo AUTO/PAUSADO |

---

## Camadas do mapa

| Camada | Tecla | Descrição |
|---|---|---|
| Aviões | `A` | Tráfego aéreo em tempo real (ADS-B). O ícone gira conforme o rumo e a cor indica a altitude |
| Satélites | `S` | Satélites do grupo escolhido em `G`. Clique em um ponto para ver a órbita |
| ISS | `I` | Estação Espacial Internacional, área visível e órbita prevista |
| Câmeras públicas | `C` | Câmeras ao vivo do catálogo (YouTube e sites) e webcams/CCTV do OpenStreetMap |
| Ciberataques | `8` | Fluxos animados entre países, com origens ponderadas por servidores C2 ativos |
| Ocorrências e alertas | `9` | Eventos das últimas 24 h (GDELT) e desastres abertos da NASA EONET |
| Clima: radar/nuvens | `W` | Alterna OFF, RADAR, NUVENS e RADAR+NUVENS |
| Bússola | `7` | Bússola e rastreio da sua posição |
| Embarcações (AIS) | `$` | Navios em tempo real |
| Trânsito | `^` | Ônibus e metrô de Boston, ônibus e BRT do Rio de Janeiro |
| Rádio mundial | `&` | Estações com localização, sintonizadas pelo mapa |
| SDR / RF local | `}` | Aeronaves captadas pelo seu receptor ADS-B local |

### Cores dos aviões

| Cor | Significado |
|---|---|
| Cinza | No solo |
| Amarelo | Abaixo de 10.000 ft |
| Azul | 10.000 a 30.000 ft (ou altitude desconhecida) |
| Ciano | Acima de 30.000 ft |
| Vermelho piscando | Emergência (squawk 7500, 7600 ou 7700) |
| Branco | Aeronave selecionada |

### Categorias de ocorrências

Conflito, energia, água, emergência, enchente, furacão, tornado, granizo, queimada, desmatamento e desastre. O tamanho do círculo representa o número de menções em 24 h (GDELT).

---

## Fontes de dados

Todas as fontes são públicas e gratuitas. O painel esquerdo mostra o status de cada uma (verde = ok, vermelho = falha).

| Recurso | Fonte |
|---|---|
| Aviões | adsb.lol, adsb.fi, airplanes.live, adsb.one, com OpenSky como reserva |
| Satélites e ISS | CelesTrak (TLE), com espelhos alternativos; wheretheiss.at para a ISS |
| Clima | Open-Meteo |
| Radar de chuva | RainViewer |
| Nuvens | NASA GIBS |
| Câmeras | Catálogo próprio (YouTube e sites) e OpenStreetMap via Overpass |
| Servidores C2 | Feodo Tracker (abuse.ch), com espelho no GitHub |
| Ocorrências | GDELT e NASA EONET |
| Navios | Digitraffic (Báltico/Finlândia). Mundo todo com chave do aisstream.io |
| Trânsito | MBTA (Boston) e dados.mobilidade.rio (Rio de Janeiro) |
| Rádios | Radio Browser |
| Imagens de satélite | Sentinel-2 (Earth Search/AWS) com TiTiler |
| Busca de local | Open-Meteo Geocoding, Nominatim, BigDataCloud |
| Mapa-base | Esri (escuro, satélite e ruas) |
| Transceptor | Brokers MQTT públicos (sinalização e transcrição) e WebRTC via PeerJS (áudio entre estações) |

Quando uma fonte falha, o sistema tenta rotas alternativas (proxy local e proxies públicos) antes de marcar erro.

---

## Atalhos de teclado

Todas as funções têm atalho, sem modificadores (Ctrl/Alt). Pressione `?` para abrir a lista completa e filtrável dentro do aplicativo. Esc fecha o painel aberto.

### Camadas e opções

| Tecla | Função |
|---|---|
| `A` | Aviões |
| `S` | Satélites |
| `I` | ISS |
| `C` | Câmeras públicas |
| `8` | Ciberataques |
| `9` | Ocorrências |
| `W` | Clima (radar/nuvens) |
| `7` | Bússola |
| `T` | Trilhas de voo |
| `B` | Filtro de aviões (todos, em voo, >30K ft, <10K ft) |
| `\` | Filtro de ocorrências |
| `G` | Grupo de satélites |
| `M` | Estilo do mapa |
| `:` | Nuvens: voltar um dia (até 7 dias) |

### Navegação

| Tecla | Função |
|---|---|
| `←` `→` `↑` `↓` | Mover o mapa (com Shift, salto maior) |
| `+` `=` / `-` `_` | Zoom |
| `1` a `6` | Zoom: mundo, continente, país, região, cidade, rua |
| `0` | Visão do mundo |
| `L` | Minha posição (Shift+L para o rastreamento) |
| `O` | Ir para a ISS |
| `/` | Buscar local |
| `F` | Seguir alvo |

### Alvos e câmeras

| Tecla | Função |
|---|---|
| `[` `]` | Avião anterior/próximo |
| `,` `.` | Satélite anterior/próximo |
| `;` `'` | Câmera anterior/próxima |
| `K` | Lista de câmeras |
| `V` | Abrir/fechar a câmera na tela |
| `N` | Câmera em nova aba |
| `Q` | Adicionar câmeras do YouTube (colar links) |
| `P` | Posicionar câmera sem local |
| `R` | Abrir no Flightradar24 |
| `X` | Limpar seleção |

### Dados e interface

| Tecla | Função |
|---|---|
| `E` | Clima do centro do mapa |
| `U` | Atualizar tudo |
| `Y` | Pausar/retomar |
| `D` | Mostrar/ocultar painéis |
| `Z` | Tela cheia |
| `J` | Copiar dados para IA |
| `?` ou `H` | Atalhos |
| `*` | Legenda |
| `@` | Painel OSINT |
| `!` | Perguntar ao planeta |
| `#` | Modo Diretor |
| `\|` | Painel MCP |
| `Ç` | Abrir/fechar o Transceptor em painel (também fecha com Esc) |

### Extras

| Tecla | Função |
|---|---|
| `"` | Chave aisstream.io (navios do mundo todo) |
| `&` | Rádio mundial; `<` `>` mudam de estação; `(` sintoniza a mais próxima ou para |
| `%` | Imagens recentes Sentinel-2; `)` troca a data |
| `{` | Cabine (HUD) |
| `}` | SDR local |

### Dentro de painéis abertos

| Painel | Teclas |
|---|---|
| Lista de câmeras | `↑` `↓` escolhem, `Enter` abre, números abrem direto, `K`/Esc fecham |
| Visor de câmera | `←` `→` trocam, `S` Street View, `O` OpenStreetMap, `N` nova aba, `V`/Esc fecham |
| OSINT | `←` `→` categoria, `↑` `↓` item, `Enter` abre, `1`-`9` abre o número, `C` copia, `X` externo, `E` troca buscador, `L` usa o local do mapa, `/` `D` `U` campos |
| Perguntar | `Enter` envia, `F2` microfone, `F3` voz, Esc fecha |
| MCP | `C` copia o manifesto, Esc fecha |
| Modo Diretor | `N` nota, `L` caminho, `A` área, `C` caixa, `Enter` finaliza, `Z` desfaz, `E` exporta GeoJSON, `Backspace` limpa, Esc sai |
| Transceptor | `Espaço` PTT, `T` liga/desliga transmissão, `P` rádio, `[` `]` canal e muitos outros (veja a [tabela completa](#atalhos-do-transceptor)). Enquanto o painel está aberto, estes atalhos têm prioridade sobre os do mapa |

---

## Recursos especiais

### Pergunte ao planeta (`!`)

Fale ou digite em português. A interpretação é local, por regras, sem IA externa. A resposta é falada e anotada no mapa. Exemplos:

- "onde está a ISS?"
- "mostre os navios"
- "clima em Natal"
- "quantos aviões"
- "sintonize uma rádio aqui"
- "imagens recentes"
- "avião mais próximo"

### Modo Diretor (`#`)

Desenhe notas, caminhos, áreas e caixas sobre o mapa. As anotações ficam salvas no navegador, são compartilhadas entre abas e podem ser exportadas em GeoJSON.

### Cabine (`{`)

Painel de instrumentos do avião selecionado: horizonte artificial, velocidade, altitude, rumo e razão de subida. A inclinação é calculada a partir do rumo e da velocidade vertical.

### OSINT (`@`)

Monta consultas com operadores avançados de busca (`filetype`, `site`, `intitle`, `inurl`, `after`) em cinco categorias: arquivos, fotos, redes sociais, web e menções, domínio e empresa. Mostra resultados dentro do painel e também permite abrir em Google, Bing, DuckDuckGo ou Yandex. Inclui busca reversa de imagem (Google Lens, TinEye, Yandex, Bing).

Use apenas para informação pública e fins legítimos, respeitando a LGPD e os termos dos sites.

### Imagens recentes (`%`)

Desenhe uma caixa no mapa (2 cliques). As cenas Sentinel-2 mais recentes e com pouca nuvem são colocadas sobre o mapa. `)` troca para a cena seguinte.

### Câmeras

O catálogo traz câmeras ao vivo do Brasil (YouTube e sites de trânsito e praias). Câmeras sem posição podem ser posicionadas com `P`. Links do YouTube podem ser adicionados com `Q`; o mapa tenta posicionar pelo título.

### Transceptor

O botão **TRANSCEPTOR** (tecla `Ç`) abre o DevSoft Transceptor num painel sobre o mapa, sem sair da página. Detalhes na seção [Transceptor (painel embutido)](#transceptor-painel-embutido).

---

## Transceptor (painel embutido)

O DevSoft Transceptor (rádio amador P2P com salas, PTT, transcrição e mapa de estações) agora está **dentro do `index.html`**. Ao pressionar `Ç` ou clicar em TRANSCEPTOR, ele abre num painel em vez de abrir uma nova aba. A versão publicada continua existindo em `https://brunonunesdasilva427.github.io/DevSoft-Transceptor/` e pode ser aberta pelo botão **↗ NOVA ABA** do painel ou pela tecla `#` dentro dele.

### Como funciona

- O código do transceptor fica embutido no arquivo e roda num iframe isolado. Isso evita conflitos de CSS e de variáveis globais com o mapa (os dois têm `S`, `me`, `map`, `$`, `:root` etc.).
- O iframe só é carregado na **primeira abertura**. Antes disso o transceptor não conecta a nada.
- Fechar o painel **não desconecta**: o rádio continua na sala, ouvindo e transcrevendo em segundo plano.
- O iframe recebe permissão de microfone, GPS, áudio automático e área de transferência. O navegador pede a permissão na primeira vez.
- O link de convite gerado dentro do painel aponta para a página publicada do transceptor, porque o iframe não tem URL própria.
- O transceptor mantém seus dados no `localStorage` com as chaves próprias dele (`hr_me`, `ra_*`, `dv_*`), sem colidir com as do mapa (`olho.*`).

### Atalhos do transceptor

Valem enquanto o painel está aberto, funcionam com o foco no mapa ou dentro do rádio e não usam modificadores. Todos aparecem na lista `?` (digite `TX:` no filtro), em `#shortcut-manifest` e em `OLHO.shortcuts`, com escopo `tx`.

| Função | Teclas |
|---|---|
| PTT (segurar para falar) | `Espaço` |
| Ligar/desligar transmissão sem segurar | `T` (use este nos comandos de voz da IA) |
| Travar TX | `L` |
| SOS (inicia ou encerra) | `O` |
| Ligar/desligar o rádio | `P` |
| Canal anterior / próximo | `[` / `]` |
| Banda LOW, MID, HI | `B` |
| Modo CW, FM, AM, USB, LSB | `M` |
| Volume, squelch, ganho do mic, ganho RF | `V`, `Q`, `G`, `F` (aumentam 10%; com Shift diminuem 10%) |
| NB/ANL, tom HI/LOW, canal 9, medidor | `N`, `U`, `9`, `Y` |
| Scan de canais | `S` |
| Repetir a última transmissão | `R` |
| Criar e entrar na sala (ou entrar pelo convite) | `E` |
| Sair da sala | `X` |
| Convidar (link) | `I` |
| Usar meu GPS | `J` |
| Próximo destinatário do chat | `D` |
| Ponte JARVIS | `A` |
| Transcrever minha fala | `Z` |
| Copiar transcrição | `C` |
| Favoritar sala | `W` |
| Design do rádio | `K` |
| Resetar botões | `0` |
| Chat (focar o campo) | `/` |
| Ir para campo: indicativo, nome, latitude, longitude, sala, senha | `1` a `6` |
| Copiar dados do transceptor para IA (texto + JSON) | `7` |
| Copiar dados de todos os painéis para IA | `8` |
| Abrir em nova aba | `#` |
| Status (sala, canal, TX ou RX) | `.` |
| Lista de atalhos | `H` ou `?` |
| Fechar o painel | `Esc` ou `Ç` |

Observações de uso:

- `Espaço` depende de keydown e keyup (segurar). Um toque simulado por teclado vira uma transmissão instantânea. Para IA e voz, use `T`.
- Depois de `/` ou `1` a `6`, o foco fica dentro do campo de texto. Pressione `Esc` para voltar aos atalhos.
- Com um campo de texto em foco, as letras digitam normalmente e não acionam atalhos.

### Transcrição e dados para a IA

Tudo o que é falado na sala e transcrito vai para os dados que a IA lê (veja [Exportação para IA](#exportação-para-ia)). Cada nova fala atualiza esses dados na hora.

### Resposta da IA pelo rádio

- **Texto:** `OLHO.tx.sendText("texto", "JARVIS")` publica a resposta na sala como fala marcada `[IA]`. Se a opção de leitura em voz do transceptor estiver ligada, o navegador lê a fala em voz alta. O transceptor não lê falas do seu próprio indicativo; por isso o indicativo padrão é `JARVIS`.
- **Áudio (voz própria da JARVIS):** `OLHO.tx.sendAudio(base64, mime, texto, indicativo)` transmite um áudio pronto na sala, e o texto entra na transcrição. Assim a voz é a mesma para todos, independente da voz instalada no PC. A voz do navegador (`speechSynthesis`) não pode ser transmitida; o áudio precisa vir do TTS da própria JARVIS.
- **Entrada pelo host:** se a página rodar dentro do WebView2 da JARVIS, mensagens `{audio, mime, text, call}` (ou só `{text}`) enviadas pelo host são encaminhadas ao rádio. Páginas da mesma origem também podem usar `postMessage({type: "jarvis-tx", audio, mime, text, call})`.
- Para transmitir áudio, o rádio precisa estar ligado e você dentro de uma sala.

---

## Exportação para IA

O painel superior e o painel lateral direito foram estruturados para que uma IA extraia os dados com facilidade.

**Botão COPIAR P/ IA (tecla `J`):** copia para a área de transferência um relatório em markdown mais o JSON completo, pronto para colar em uma LLM. Contém:

- topo (título, relógio UTC, status);
- indicadores;
- mapa (centro, zoom, estilo, filtros, camadas);
- alvo selecionado e seus campos;
- ciberataques (C2 ativos, países, alvos, fluxos recentes);
- ocorrências (por categoria e principais);
- clima atual e previsão;
- imagens recentes;
- câmeras próximas;
- rádio em reprodução;
- **transceptor**: conexão, minha estação, sala, estações na sala com posição, salas abertas, controles do rádio, últimas 40 falas transcritas, chat da sala e log de contatos (QSO);
- status de todas as fontes e avisos.

**Dentro da página:**

| Elemento | Conteúdo |
|---|---|
| `#ai-data` | JSON completo, atualizado a cada 3 segundos e a cada fala nova do transceptor |
| `#ai-brief` | Relatório em markdown, atualizado a cada 3 segundos |
| `#tx-transcript` | Transcrição do transceptor, uma fala em JSON por linha (atualizada a cada fala nova) |
| `#shortcut-manifest` | Lista de todos os atalhos com descrição e escopo |
| `document.body.dataset.state` | Estado compacto em JSON |

**Transceptor nos dados da IA:** a seção `transceptor` do JSON e a seção "Transceptor" do markdown mostram cada fala como `[hora UTC] INDICATIVO (nome) @lat,lon: texto`. Falas enviadas pela IA levam a marca `[IA]`. Os dados saem mesmo com o painel fechado, desde que o transceptor tenha sido aberto ao menos uma vez; antes disso a seção avisa para pressionar `Ç`. Os níveis dos controles (volume, squelch, ganhos) saem de 0 a 1; `nb` e `tom` saem como o valor bruto da chave.

**Atributos nos blocos HTML:** `data-panel` (topo, indicadores, direito), `data-section` (alvo_selecionado, ciberataques, ocorrencias, clima, imagens_recentes, cameras_proximas), `data-metric` e `data-field` (indicadores), `data-key` e `data-value` (pares chave/valor), além de `data-country`, `data-origin`, `data-dest`, `data-id`, `data-lat` e `data-lon` nas listas.

---

## API para agentes (`window.OLHO`)

Qualquer agente com controle do navegador (Playwright, Claude in Chrome etc.) pode controlar a página:

```js
OLHO.press("a")                 // aperta uma tecla (ex.: "Shift+ArrowLeft", "?")
OLHO.run("layer.cams")          // executa um comando pelo id
OLHO.state()                    // estado completo em JSON
OLHO.shortcuts                  // todos os atalhos
OLHO.goto(-5.8, -35.2, 10)
OLHO.search("Natal")
OLHO.cameras()
OLHO.openCamera(3)
OLHO.events()
OLHO.exportAI()                 // JSON de todos os painéis
OLHO.exportAI("texto")          // relatório em markdown
OLHO.ask("onde está a ISS")
OLHO.layer("ship", true)
OLHO.annotate({ type: "note", coords: [[-5.8, -35.2]], text: "aqui" })
OLHO.sentinel([oeste, sul, leste, norte])
OLHO.osint.set({ target: "nome", domain: "site.com", engine: "google", category: "arquivos" })
OLHO.mcp.call("olho_state", {})
```

### Transceptor (`OLHO.tx`)

```js
OLHO.tx.open()                  // abre o painel (e conecta na primeira vez)
OLHO.tx.close()                 // fecha o painel; o rádio continua conectado
OLHO.tx.toggle()
OLHO.tx.state()                 // sala, conexão, TX, níveis
OLHO.tx.snapshot(n)             // pacote completo do transceptor (JSON)
OLHO.tx.brief(n)                // o mesmo em markdown
OLHO.tx.transcript(n)           // últimas n falas (todas se omitir n)
OLHO.tx.transcriptText(n)       // últimas n falas em texto
OLHO.tx.onTranscript(fn)        // chama fn a cada fala; devolve função para cancelar
OLHO.tx.press("t")              // aperta um atalho do transceptor
OLHO.tx.set("vol", 0.7)         // vol, sq, mic ou rf (0 a 1)
OLHO.tx.say("texto")            // escreve no chat da sala
OLHO.tx.sendText("texto", "JARVIS")                  // fala [IA] na sala
OLHO.tx.sendAudio(base64, "audio/wav", "texto", "JARVIS")  // transmite áudio na sala
OLHO.tx.join({ call: "PY2ABC", name: "Rede", band: 1, ch: 12, password: "" })
OLHO.run("tx.toggle")           // qualquer atalho pelo id (tx.close, tx.power, tx.scan...)
```

### MCP / WebMCP

O painel `|` lista as ferramentas expostas: `olho_state`, `olho_export`, `olho_goto`, `olho_annotate`, `olho_annotations`, `olho_layer`, `olho_ask` e `olho_sentinel`. Quando o navegador suporta `navigator.modelContext`, elas são registradas automaticamente. Caso contrário, use `window.OLHO.mcp`.

Um navegador não abre servidor MCP sozinho; por isso a página expõe as ferramentas por essas duas vias.

---

## Parâmetros na URL

```
#c=lat,lon,zoom&l=a,s,i,c,x,e&w=0|1|2|3
```

| Parâmetro | Significado |
|---|---|
| `c` | Centro e zoom |
| `l` | Camadas ligadas: `a` aviões, `s` satélites, `i` ISS, `c` câmeras, `x` ciberataques, `e` ocorrências |
| `w` | Clima: 0 desligado, 1 radar, 2 nuvens, 3 radar+nuvens |

Exemplo: `#c=-12,-52,4&l=a,s,i,c&w=3`

---

## Limitações conhecidas

- **Navios:** sem chave, a cobertura gratuita é só o Báltico/Finlândia. Para o mundo todo, use uma chave gratuita do aisstream.io (tecla `"`).
- **Trânsito:** Boston (MBTA) e Rio de Janeiro. Outras cidades dependem de fontes abertas que ainda não foram integradas.
- **Aviões:** com o mapa muito aberto, só as 8 regiões mais próximas do centro são consultadas. Aproxime para ver tudo.
- **Câmeras OSM:** com zoom abaixo de 8, só ±1,5° ao redor do centro.
- **Ocorrências (GDELT):** libera uma categoria a cada ~6 segundos, então carregar tudo leva cerca de 1 minuto.
- **Nuvens (NASA GIBS):** imagem do dia anterior.
- **Câmeras incorporadas:** alguns sites bloqueiam incorporação; use `N` para abrir em nova aba.
- **Rádios:** em páginas HTTPS, só estações com fluxo HTTPS tocam.
- **OSINT:** o DuckDuckGo pode pedir captcha após muitas consultas.
- **Transceptor, abertura:** o rádio só conecta depois da primeira abertura do painel. Antes disso não há transcrição nem dados.
- **Transceptor, voz da IA:** a voz do navegador não pode ser transmitida pelo rádio. Para a voz própria da JARVIS ser ouvida pelas outras estações, o áudio precisa ser gerado pelo TTS da JARVIS e enviado com `sendAudio`.
- **Transceptor, dados parciais:** a lista de salas abertas e o log de contatos (QSO) dependem de campos internos do transceptor. A marca de sala privada e o chat/QSO podem vir vazios dependendo do uso. Os campos `nb`, `tom` e `canal9_ativo` são o estado bruto das chaves.
- **Transceptor, rede:** usa brokers MQTT públicos e WebRTC; precisa de conexão e de permissão de microfone. Em `file://` o GPS e o microfone podem ser bloqueados.
- **Armazenamento:** posições de câmeras, anotações, chave AIS e preferências ficam no `localStorage` do navegador. O transceptor guarda indicativo, posição, design do rádio e favoritos nas suas próprias chaves.

---

## Estrutura técnica

- Um único arquivo HTML com CSS e JavaScript embutidos, sem build.
- Bibliotecas externas: [Leaflet 1.9.4](https://leafletjs.com/) (mapa) e [satellite.js 4.1.3](https://github.com/shashwatak/satellite-js) (órbitas). O transceptor, dentro do iframe, carrega também MQTT.js 5.10.1, PeerJS 1.5.4 e o próprio Leaflet.
- O transceptor está embutido como texto (`#tx-source`, JSON) e carregado por `iframe.srcdoc` na primeira abertura. O arquivo fica com cerca de 470 KB.
- O painel é o dono do teclado: um listener em fase de captura dentro do iframe repassa as teclas ao despachante do mapa, sem duplicar as ações do próprio transceptor.
- Fontes: Rajdhani e Share Tech Mono (Google Fonts).
- Rede: busca com timeout e rotas alternativas (direta, proxy local e proxies públicos), com preferência por rota memorizada por servidor.
- Interface responsiva: em telas estreitas o painel esquerdo vira menu (☰).
- Respeita `prefers-reduced-motion`.
