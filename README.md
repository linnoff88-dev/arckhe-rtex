ï»¿# rtex ê¢â¬â o reel de "N peêÂ§as" do ARCKHÉ

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


[![rtex](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O rtex êÂ© o motor que o Nei usa para fazer reels (vêÂ­deos curtos verticais) do ARCKHÉ com o prêÂ³prio rosto: o avatar dele no HeyGen fala o roteiro, e o motor desenha por cima as telas, a legenda palavra por palavra e o cartêÂ£o final. Cada vêÂ­deo trata de um tema sêÂ³, num formato fixo: um gancho forte no quadro de abertura, os passos do mêÂ©todo em "N peêÂ§as" e, no fim, uma pergunta de opiniêÂ£o para o pêÂºblico responder nos comentêÂ¡rios. Um validador, um crêÂ­tico automêÂ¡tico e um QA conferem o formato antes de publicar. O cêÂ³digo êÂ© aberto para estudar e adaptar; para gerar o seu vêÂ­deo, vocêÂª precisa do seu prêÂ³prio avatar no HeyGen, alêÂ©m de Python, Node, ffmpeg e Whisper.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo + o que muda em relaêÂ§êÂ£o ao r7ex): **https://linnoff88-dev.github.io/arckhe-/guia/** êÂ· vêÂ­deo exemplo (formato v1.0.0, antes da isca de opiniêÂ£o): https://www.youtube.com/watch?v=vLOgLCVs7gg

**rtex = o que o ARCKHÉ jêÂ¡ tem (motor r7ex v1.1.0) + o padrêÂ£o rtex de roteiro e tela.**
Um reel vertical (9:16, 60ê¢â¬â90 s), um tema por vêÂ­deo, com o avatar real do Nei falando em 1êÂª pessoa: o gancho no quadro 0
(manchete curta e agressiva + um objeto que se quebra), uma prova com fonte ou autoridade atêÂ© 20 s, o problema de quem assiste
(com "nêÂ£o êÂ© culpa sua"), "N peêÂ§as" (os passos do mêÂ©todo) com êÂ­ndice, uma prova com fonte, a ressalva honesta, a mêÂ¡xima em
antêÂ­tese depois de um silêÂªncio e o fecho com uma **pergunta de opiniêÂ£o** com o cartêÂ£o segurado. Objetivo: levar gente ao ARCKHÉ AI.

VersêÂ£o **1.4.0** (13/11/2026: retenêÂ§êÂ£o ê¢â¬â pesquisa de ganchos no YouTube em `gancho.referencias`, CTA de pertencimento antes da isca e loop do fim avaliado pelo crêÂ­tico). VersêÂ£o 1.3.0 (12/11/2026: ganchos `promessa` e `acusacao`, a dor ou o desejo de quem assiste em "vocêÂª", e crêÂ­tico com o teste dos 15 s; regra `ARCKHÉ-design/regras/chamada.md`). VersêÂ£o 1.2.0 em 05/11/2026 (`/rtex` no ARCKHÉccbot + produêÂ§êÂ£o sem sessêÂ£o). VersêÂ£o 1.1.0 em 28/10/2026. Repo: `linnoff88-dev/rtex`.

---

## O processo, do inêÂ­cio ao fim

ê°Å¸Â§Â  = sessêÂ£o com o Nei (gasta tokens) êÂ· ê¢Å¡â¢ê¯Â¸Â = script (zero token) êÂ· ê°Å¸Â¤â = `claude -p` curto pela assinatura (nunca API)

| # | Passo | Comando / o que acontece | Quem |
|---|---|---|---|
| 1 | Pedido | o Nei diz o tema (ou as pautas), a pêÂ¡gina do ARCKHÉ AI e o canal | Nei |
| 2 | Pesquisa e fontes | conferir cada nêÂºmero na fonte (estrelas do GitHub no dia, matêÂ©ria com data) e anotar em `fontes[]` com `valor` e `verificado_em`; **ganchos de quem fala do tema** (1.4.0): têÂ­tulos com `yt-dlp --flat-playlist "ytsearch15:<termo>"` e a 1êÂª fala (0ê¢â¬â35 s) pela legenda automêÂ¡tica ê¢â â `gancho.referencias` (3ê¢â¬â5 `{canal, titulo, abertura, gatilho}`; nêÂºmero de terceiro nêÂ£o entra no roteiro, sêÂ³ serve de rêÂ©gua) | ê°Å¸Â§Â  |
| 3 | Roteiro | `python3 rtex.py novo <slug>` e escrever `roteiro.json`: um tema, o `gancho`, os blocos do padrêÂ£o (abaixo), a fala por extenso, o objeto de cada bloco, a `isca` de opiniêÂ£o | ê°Å¸Â§Â  |
| 4 | Validador | `python3 rtex.py checar <pasta>`: gancho (tipo, manchete ê¢â°Â¤ 6 palavras em caixa alta com 1 palavra amarela, sem lista/"vocêÂª sabia"/"eu fiz", objeto-metêÂ¡fora), prova ê¢â°Â¤ 20 s, problema com absolviêÂ§êÂ£o logo depois, um tema (mêÂ©todo sem 3+ fontes diferentes), ordem dos blocos, êÂ­ndice = mêÂ©todo, fala sem algarismo nem "!", ê¢â°Â¥ 8 palavras por bloco, gatilhos na fala, fonte em todo nêÂºmero, isca de opiniêÂ£o (abaixo), duraêÂ§êÂ£o estimada 60ê¢â¬â90 s; **avisos** 1.4.0: sem `gancho.referencias` (3ê¢â¬â5) e CTA sem "ARCKHÉ ponto club" ou sem frase de comunidade antes da pergunta | ê¢Å¡â¢ê¯Â¸Â |
| 5 | CrêÂ­tico | `python3 rtex.py critico <pasta>` (`prompts/critico.md`): nota por bloco + bloqueios; passa sem bloqueio, tese ê¢â°Â¥ 8, mêÂ©dia ê¢â°Â¥ 7,2, nenhum < 6; atêÂ© 3 rodadas, com saêÂ­da marcada para sugestêÂ£o (tese ê¢â°Â¥ 7) e histêÂ³rico em `criticas.jsonl` (D29); compara o gancho com a melhor referêÂªncia, como sugestêÂ£o, cobra o loop do fim (tese/autoridade prometem o que a mêÂ¡xima entrega) e a frase de comunidade no CTA (1.4.0) | ê°Å¸Â¤â |
| 6 | OK do avatar | `avatar/APROVADO_HEYGEN` com a frase do Nei para ESTA produêÂ§êÂ£o (um avatar por reel) | ê°Å¸Â§Â  |
| 7 | EstêÂºdio | `python3 rtex.py avatar-enviar <pasta>`: a fala vai ao estêÂºdio do HeyGen (assinatura, tela `:99`), grava `avatar/video_id.txt` | ê¢Å¡â¢ê¯Â¸Â |
| 8 | Prints | `python3 rtex.py prints <pasta>`: prints reais das pêÂ¡ginas do GitHub (`ferramentas/print.mjs`) e logos; LER os prints | ê¢Å¡â¢ê¯Â¸Â |
| 8b | Capa chocante | `python3 rtex.py capa <pasta>`: o Codex desenha a capa do quadro 0 (manchete da tese + cena de `gancho.capa`, o momento da perda/quebra) e grava a prova `capa/abertura.codex.json`; LER a capa. O `render` recusa sem ela (D24, 1.7.1) | ê¢Å¡â¢ê¯Â¸Â |
| 9 | PrêÂ©via sem avatar (opcional) | numa cêÂ³pia da pasta: `python3 ferramentas/tempos_sinteticos.py <cêÂ³pia>` + `rtex.py cena` + `node motor/render.mjs <cêÂ³pia> --quadros 1,10,20` ê¢â¬â acha bug de layout antes do HeyGen | ê¢Å¡â¢ê¯Â¸Â |
| 10 | Avatar e ritmo | `python3 rtex.py avatar-conferir <pasta>` (leitura) atêÂ© `pronto`; `python3 rtex.py avatar <pasta>`: tempo de cada palavra (Whisper), fala esticada atêÂ© ~182 palavras/min (mêÂ¡x. 12%), silêÂªncio antes da mêÂ¡xima, 9 s de cartêÂ£o. **Minutos a horas** ê¢â¬â espera longa vai para o vigia `continua` | ê¢Å¡â¢ê¯Â¸Â |
| 11 | Cena e render | `python3 rtex.py cena <pasta>` + `python3 rtex.py render <pasta>`: palco (`motor/palco.html`) a 30 fps + avatar no terêÂ§o de baixo + trilha, ê¢Ëâ14 LUFS em 2 passadas | ê¢Å¡â¢ê¯Â¸Â |
| 12 | QA | `python3 rtex.py qa <pasta>` ê¢â â `build/qa.json` + `build/folha.jpg` (16 quadros); LER a folha | ê¢Å¡â¢ê¯Â¸Â |
| 13 | Revisor independente | `Agent` general-purpose novo (nunca fork) ou `claude -p` com `~/.claude/runbooks/revisor-independente.md`: lêÂª sêÂ³ a folha + `qa.json` + este README; nota em `~/projetos/wifi/scripts/revisor-nota.py` | ê°Å¸Â¤â |
| 14 | Entregar | `python3 rtex.py enviar <pasta>` (bot v3) e `python3 rtex.py fila <pasta>` (fila com timer do r7ex, canal em `publicar.fila`). Precisa do link do YouTube (portal, têÂ³pico)? Publicar direto com o yt-pubx e marcar o item da fila `feito` (regra do Nei, 05/11/2026); senêÂ£o o portal pode entrar antes e ganhar o link depois | ê¢Å¡â¢ê¯Â¸Â |
| 15 | ComentêÂ¡rios | nada a fazer: a isca êÂ© de opiniêÂ£o e ninguêÂ©m espera resposta. Ler os comentêÂ¡rios êÂ© opcional (bom para a prêÂ³xima pauta). Links/fontes, se quiser, vêÂ£o parados no `publicar.comentario_fixado` | Nei (opcional) |

Atalho: `python3 rtex.py fazer <pasta>` = passos 4, 8, 10, 11 e 12 em sequêÂªncia.

**Pelo bot, sem sessêÂ£o nenhuma (05/11/2026): `/rtex <tema>` no ARCKHÉccbot** (prefixo `RT`; antes era apelido do `/r7ex`).
O comando vale como OK do avatar daquele pedido.

| # | Passo | Comando / o que acontece | Quem |
|---|---|---|---|
| B1 | Pedido | `/rtex <tema ou tese>` no Telegram (canal e "agora" no texto; sem canal ê¢â â lives11) | Nei |
| B2 | Roteiro + portêÂµes | fase `ficha` (`prompts/bot-ficha.md`): passos 2ê¢â¬â6 acima (checar + crêÂ­tico, teto de 5 rodadas), `APROVADO_HEYGEN`, `producao/producao.py --add`; mostra o `BOT-RESUMO.md` | ê°Å¸Â¤â |
| B3 | ProduêÂ§êÂ£o | timer `rtex-producao` (5 em 5 min, `producao/producao.py`): estêÂºdio ê¢â â espera o HeyGen (teto 6 h) ê¢â â `fazer` (prints, avatar, cena, render, QA) ê¢â â revisor `claude -p` (`producao/revisor.md`) ê¢â â v3 + fila do canal; reprovou/falhou ê¢â â `parado` + "Falhou" no v3; depois de corrigir: `producao.py --retomar <pasta>` | ê¢Å¡â¢ê¯Â¸Â + ê°Å¸Â¤â |
| B4 | Fim no bot | fase `producao`: `producao/esperar.py <pasta>` espera `na_fila` e mostra o `BOT-FIM.md` | ê¢Å¡â¢ê¯Â¸Â |

Teste da produêÂ§êÂ£o sem HeyGen nem Telegram: `python3 producao/teste_producao.py`. Estado: `python3 producao/producao.py --status`.

---

## DecisêÂµes (28/10/2026; isca de opiniêÂ£o, gancho e um tema por vêÂ­deo na v1.1.0)

- **Paleta ARCKHÉ:** fundo `#0c0c10`, cartêÂ£o `#16161e` com borda `#272730`, texto `#e9e9ee`/`#9a9aa6`. TêÂ­tulos **Sora**, corpo **Inter**,
  rêÂ³tulos/fonte/êÂ­ndice **JetBrains Mono**, legenda Montserrat Black com contorno preto. **Amarelo `#FACC15` racionado:** como letra
  (palavra-chave, item ativo, destaque do têÂ­tulo) e **uma êÂºnica superfêÂ­cie amarela sêÂ³lida no vêÂ­deo inteiro: a pêÂ­lula das opêÂ§êÂµes da
  isca** (um elemento sêÂ³, com as opêÂ§êÂµes separadas por divisêÂ³rias escuras). O QA conta (`background:` amarelo no palco = 1). Verde `#2bff88` sêÂ³ para ê¢Åâ, vermelho `#ff2a1f` sêÂ³ para ê¢Åâ/erro, `#F2B45C` na ressalva,
  azul `#38bdf8` sêÂ³ na pêÂ­lula ARCKHÉ AI.
- **Apresentador:** o avatar real do Nei no HeyGen, pelo estêÂºdio (assinatura), como no r7ex ê¢â¬â nêÂ£o ilustraêÂ§êÂ£o. Fica no **terêÂ§o de baixo**
  (1080êâ640 em y 1280) o reel inteiro; os 2/3 de cima sêÂ£o do conteêÂºdo (como a D17 do kit para reels 9:16).
- **Um tema por vêÂ­deo (v1.1.0):** o formato de lista com 5 temas diferentes no mesmo vêÂ­deo saiu do modelo; as "N peêÂ§as" sêÂ£o os
  passos do mêÂ©todo desse tema. O `checar` reprova mêÂ©todo com 3 ou mais fontes diferentes.
- **Estrutura (o padrêÂ£o rtex), no lugar das 7 etapas do r7ex:**
  1. `tese` ê¢â¬â o **gancho** (quadro 0 + 3 primeiros segundos), com `gancho.tipo` = `contrario` (manda parar algo que todo mundo
     faz), `perda` (e se X sumisse?), `estatistica_medo` (com fonte na tela) `historia_terceiro` (com nêÂºmero), `promessa` ou `acusacao` (1.3.0: a dor ou o desejo de quem assiste, em "vocêÂª"). Proibido: lista
     ("5 peêÂ§as do mêÂªs", "N coisasê¢â¬Â¦"), "vocêÂª sabia queê¢â¬Â¦", "eu fizê¢â¬Â¦". A manchete (`tela.linhas`) tem atêÂ© 6 palavras, caixa alta,
     **uma** palavra amarela (`tela.destaque`) e êÂ© mais agressiva que a fala (o texto puxa quem rola sem som, a voz suaviza); jêÂ¡
     estêÂ¡ pronta no quadro 0, que serve de capa. Um objeto-metêÂ¡fora com dano (`objeto.params.metafora`, hoje `"fio"`: agentes ligados
     por um fio que estica, arrebenta e cai) muda a cada ~1 s nos 3 primeiros segundos;
  2. `autoridade` ê¢â¬â prova (nêÂºmero com fonte ou autoridade) na tela **atêÂ© 20 s** (contador que **pousa** no valor da fonte, ou selo);
  3. `problema` ê¢â¬â a dor de quem assiste, **logo depois** da prova, com absolviêÂ§êÂ£o na fala ("nêÂ£o êÂ© culpa sua"), com um objeto (ex.: chat sendo riscado);
  4. `virada` ê¢â¬â "N peêÂ§as" anunciadas; o êÂ­ndice 01ê¢â¬âN aparece antes do 1êÂº item e vira pêÂ­lulas no topo atêÂ© a mêÂ¡xima;
  5. `metodo` ê¢â¬â os passos numerados (30ê¢â¬â60% do tempo), um objeto por passo, rêÂ³tulo "0N / NOME";
  6. `prova` ê¢â¬â um fato com fonte que confirma;
  7. `ressalva` ê¢â¬â limitaêÂ§êÂµes honestas faladas, legêÂ­veis (ê¢â°Â¥ 40 px), convertidas em instruêÂ§êÂ£o;
  8. `maxima` ê¢â¬â antêÂ­tese curta, com ~0,6ê¢â¬â0,75 s de silêÂªncio antes (voz e trilha somem);
  9. `cta` ê¢â¬â primeiro uma frase de **comunidade** (1.4.0: "Toda semana tem kit novo, grêÂ¡tis, no ARCKHÉ ponto club."), depois a **isca de opiniêÂ£o** (v1.1.0, pedido do Nei em 28/10/2026: a isca nêÂ£o pode obrigar o Nei a responder cada comentêÂ¡rio):
     uma pergunta forte, emocional e com lado, ligada êÂ  tese, que a pessoa responde com a prêÂ³pria opiniêÂ£o. O Nei diz o lado dele
     antes, para provocar. O cartêÂ£o fica 9 s depois da êÂºltima palavra com a pergunta, as opêÂ§êÂµes e o gesto de comentar encenado
     (a mêÂ£o digita uma opêÂ§êÂ£o e aperta Publicar). **Nada êÂ© entregue a quem comenta.**
- **Loop do fim (1.4.0):** a `tese` ou a `autoridade` prometem o que a `maxima` entrega ("no fim eu te conto por que a IA
  erra" ê¢â â "ela nêÂ£o êÂ© burra, sêÂ³ nêÂ£o sabe o teu trabalho"). Quem promete segura atêÂ© o fim; o crêÂ­tico avalia.
- **Pesquisa de ganchos (1.4.0):** `gancho.referencias` = 3ê¢â¬â5 `{canal, titulo, abertura, gatilho}` de quem fala do tema no
  YouTube. êâ° a rêÂ©gua do crêÂ­tico (o nosso gancho tem de ser pelo menos têÂ£o forte quanto o melhor) e fica sêÂ³ no `roteiro.json`:
  nêÂºmero e nome de terceiro nêÂ£o vêÂ£o para fala, têÂ­tulo ou descriêÂ§êÂ£o.
- **A isca no `roteiro.json`:**
  ```json
  "isca": {"tipo": "opiniao", "pergunta": "Um agente sêÂ³ ou um para cada tarefa?", "opcoes": ["UM", "VêÂRIOS"],
           "lado": "um agente sêÂ³ (o Nei diz antes de perguntar)", "tensao": "agente"}
  ```
  `pergunta` termina em "?" (ê¢â°Â¤ 70 caracteres) e êÂ© dita no CTA; `opcoes` = 2 ou 3 palavras em CAIXA ALTA, ditas no CTA (sem
  `opcoes`, a pergunta êÂ© aberta e `exemplo` êÂ© a resposta curta que a mêÂ£o digita); `lado` = a posiêÂ§êÂ£o do Nei; `tensao` = uma palavra
  da pergunta que estêÂ¡ no quadro 0 (manchete ou fala da tese) e volta na mêÂ¡xima ou no CTA. `publicar.descricao` termina com a pergunta.
  O `checar` reprova promessa de entrega em qualquer fala, na isca, nos parêÂ¢metros do CTA, no têÂ­tulo, na descriêÂ§êÂ£o e no contexto
  ("te mando", "eu mando", "eu envio", "manda o link", "link na bio", "comenta X queê¢â¬Â¦", "para receber", "no privado") e, na fala,
  qualquer menêÂ§êÂ£o ao comentêÂ¡rio fixado. `isca.palavra` e `isca.entregavel` dêÂ£o erro: acabaram. `publicar.comentario_fixado` pode
  trazer links e fontes (fica parado, ninguêÂ©m precisa interagir).
- **Mantido do r7ex:** avatar pelo estêÂºdio, legenda karaokêÂª, painêÂ©is no tempo da fala, ritmo (`arckhe-rtex/ritmo.py`), Whisper/retempo,
  crêÂ­tico ê°Å¸Â¤â + revisor independente, fila com timer e envio ao v3.
- **Ritmo e som:** fala 160ê¢â¬â190 palavras/min, ê¢Ëâ14 LUFS (TP ê¢â°Â¤ ê¢Ëâ1,5), troca visual ê¢â°Â¥ 17/min (medida pelos eventos da cena; a rêÂ©gua de
  luminêÂ¢ncia a 1 fps vai no QA como informaêÂ§êÂ£o, porque dissolve subconta).
- **Zonas seguras do reel:** nada êÂºtil abaixo de 80% da altura (y > 1536) nem na coluna direita dos êÂ­cones da rede (x > 950).
  O conteêÂºdo fica nos 2/3 de cima; o cartêÂ£o de comentêÂ¡rio termina em x 940.
- **êâ°tica:** nêÂºmero sêÂ³ com fonte lida no dia; a voz nêÂ£o infla a tela; "grêÂ¡tis" sêÂ³ se a pêÂ¡gina diz; a ressalva vem antes da mêÂ¡xima;
  a isca nêÂ£o promete nada.

## O que tem aqui

| Arquivo | O que faz |
|---|---|
| `rtex.py` | a linha de comando (validador, crêÂ­tico, estêÂºdio, prints, cena, render, QA, envio, fila) |
| `modelo/roteiro.json` | roteiro modelo da v1.1.0 (um tema: "um agente sêÂ³ e uma pasta por tarefa", gancho contrêÂ¡rio, isca de opiniêÂ£o) ê¢â¬â o formato do `roteiro.json` |
| `arckhe-rtex/cena.py` | roteiro + tempos das palavras ê¢â â `cena.js` (cada gatilho de palavra vira um instante; lista de eventos para o QA) |
| `motor/palco.html` | a composiêÂ§êÂ£o: componentes `tese` (com a metêÂ¡fora `fio` no quadro 0), `contador`, `chat_riscado`, `indice` (+ pêÂ­lulas de progresso), `pasta`, `repo` (print real + estrelas), `manchete`, `selo_prova`, `ressalva`, `maxima` (flash tipogrêÂ¡fico), `isca` (pergunta + pêÂ­lula amarela das opêÂ§êÂµes) e a caixa de comentêÂ¡rio |
| `motor/render.mjs` | filma o palco a 30 fps (Playwright, tela `:99`) |
| `motor/mix.sh` | avatar no terêÂ§o de baixo + trilha com ducking + loudness em 2 passadas |
| `arckhe-rtex/qa.py` | mediêÂ§êÂµes e folha de revisêÂ£o |
| `arckhe-rtex/ritmo.py`, `retempo.py`, `whisper.py`, `pecas.py`, `heygen/` | cêÂ³pias do r7ex v1.1.0 (ritmo da fala, tempos, transcriêÂ§êÂ£o, prints/logos, estêÂºdio do HeyGen) |
| `ferramentas/print.mjs` | print de pêÂ¡gina pelo Playwright |
| `ferramentas/tempos_sinteticos.py` | prêÂ©via do palco sem avatar (tempos e ritmo sintêÂ©ticos; com um vêÂ­deo cinza de marcaêÂ§êÂ£o no lugar do avatar dêÂ¡ atêÂ© para rodar `render` e `qa`) |
| `prompts/critico.md` | pedido do crêÂ­tico de viralidade |

## PendêÂªncias

- Registrar as decisêÂµes do rtex no kit `ARCKHÉ-design` (`DECISOES.md`/`HISTORICO.md`) ê¢â¬â o orquestrador decide o nêÂºmero (o D18 jêÂ¡ estêÂ¡ duplicado lêÂ¡).
- Skill `/rtex` no terminal (a produêÂ§êÂ£o sem sessêÂ£o e o `/rtex` do bot saêÂ­ram em 05/11/2026).
- Modo longo (110ê¢â¬â135 s), skin claro (`papel`) e composiêÂ§êÂ£o em HyperFrames ficam para a v2.
- A ediêÂ§êÂ£o publicada `2026-10-28-cinco-pecas-ia` êÂ© do formato antigo (isca PASTA + entregêÂ¡vel, lista de 5 temas); propostas de
  pergunta e manchete para a prêÂ³xima em `edicoes/2026-10-28-cinco-pecas-ia/PROPOSTA-ISCA.md` (nêÂ£o re-renderizar sem o OK do Nei).

## LicenêÂ§a
MIT.

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>