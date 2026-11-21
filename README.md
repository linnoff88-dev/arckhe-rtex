# rtex â€” o reel de "N peÃ§as" do INEMA

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![rtex](capa/capa.png)](https://inematds.github.io/rtex/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O rtex Ã© o motor que o Nei usa para fazer reels (vÃ­deos curtos verticais) do INEMA com o prÃ³prio rosto: o avatar dele no HeyGen fala o roteiro, e o motor desenha por cima as telas, a legenda palavra por palavra e o cartÃ£o final. Cada vÃ­deo trata de um tema sÃ³, num formato fixo: um gancho forte no quadro de abertura, os passos do mÃ©todo em "N peÃ§as" e, no fim, uma pergunta de opiniÃ£o para o pÃºblico responder nos comentÃ¡rios. Um validador, um crÃ­tico automÃ¡tico e um QA conferem o formato antes de publicar. O cÃ³digo Ã© aberto para estudar e adaptar; para gerar o seu vÃ­deo, vocÃª precisa do seu prÃ³prio avatar no HeyGen, alÃ©m de Python, Node, ffmpeg e Whisper.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo + o que muda em relaÃ§Ã£o ao r7ex): **https://inematds.github.io/rtex/guia/** Â· vÃ­deo exemplo (formato v1.0.0, antes da isca de opiniÃ£o): https://www.youtube.com/watch?v=vLOgLCVs7gg

**rtex = o que o INEMA jÃ¡ tem (motor r7ex v1.1.0) + o padrÃ£o rtex de roteiro e tela.**
Um reel vertical (9:16, 60â€“90 s), um tema por vÃ­deo, com o avatar real do Nei falando em 1Âª pessoa: o gancho no quadro 0
(manchete curta e agressiva + um objeto que se quebra), uma prova com fonte ou autoridade atÃ© 20 s, o problema de quem assiste
(com "nÃ£o Ã© culpa sua"), "N peÃ§as" (os passos do mÃ©todo) com Ã­ndice, uma prova com fonte, a ressalva honesta, a mÃ¡xima em
antÃ­tese depois de um silÃªncio e o fecho com uma **pergunta de opiniÃ£o** com o cartÃ£o segurado. Objetivo: levar gente ao inema.club.

VersÃ£o **1.4.0** (13/11/2026: retenÃ§Ã£o â€” pesquisa de ganchos no YouTube em `gancho.referencias`, CTA de pertencimento antes da isca e loop do fim avaliado pelo crÃ­tico). VersÃ£o 1.3.0 (12/11/2026: ganchos `promessa` e `acusacao`, a dor ou o desejo de quem assiste em "vocÃª", e crÃ­tico com o teste dos 15 s; regra `inema-design/regras/chamada.md`). VersÃ£o 1.2.0 em 05/11/2026 (`/rtex` no inemaccbot + produÃ§Ã£o sem sessÃ£o). VersÃ£o 1.1.0 em 28/10/2026. Repo: `inematds/rtex`.

---

## O processo, do inÃ­cio ao fim

ðŸ§  = sessÃ£o com o Nei (gasta tokens) Â· âš™ï¸ = script (zero token) Â· ðŸ¤– = `claude -p` curto pela assinatura (nunca API)

| # | Passo | Comando / o que acontece | Quem |
|---|---|---|---|
| 1 | Pedido | o Nei diz o tema (ou as pautas), a pÃ¡gina do inema.club e o canal | Nei |
| 2 | Pesquisa e fontes | conferir cada nÃºmero na fonte (estrelas do GitHub no dia, matÃ©ria com data) e anotar em `fontes[]` com `valor` e `verificado_em`; **ganchos de quem fala do tema** (1.4.0): tÃ­tulos com `yt-dlp --flat-playlist "ytsearch15:<termo>"` e a 1Âª fala (0â€“35 s) pela legenda automÃ¡tica â†’ `gancho.referencias` (3â€“5 `{canal, titulo, abertura, gatilho}`; nÃºmero de terceiro nÃ£o entra no roteiro, sÃ³ serve de rÃ©gua) | ðŸ§  |
| 3 | Roteiro | `python3 rtex.py novo <slug>` e escrever `roteiro.json`: um tema, o `gancho`, os blocos do padrÃ£o (abaixo), a fala por extenso, o objeto de cada bloco, a `isca` de opiniÃ£o | ðŸ§  |
| 4 | Validador | `python3 rtex.py checar <pasta>`: gancho (tipo, manchete â‰¤ 6 palavras em caixa alta com 1 palavra amarela, sem lista/"vocÃª sabia"/"eu fiz", objeto-metÃ¡fora), prova â‰¤ 20 s, problema com absolviÃ§Ã£o logo depois, um tema (mÃ©todo sem 3+ fontes diferentes), ordem dos blocos, Ã­ndice = mÃ©todo, fala sem algarismo nem "!", â‰¥ 8 palavras por bloco, gatilhos na fala, fonte em todo nÃºmero, isca de opiniÃ£o (abaixo), duraÃ§Ã£o estimada 60â€“90 s; **avisos** 1.4.0: sem `gancho.referencias` (3â€“5) e CTA sem "inema ponto club" ou sem frase de comunidade antes da pergunta | âš™ï¸ |
| 5 | CrÃ­tico | `python3 rtex.py critico <pasta>` (`prompts/critico.md`): nota por bloco + bloqueios; passa sem bloqueio, tese â‰¥ 8, mÃ©dia â‰¥ 7,2, nenhum < 6; atÃ© 3 rodadas, com saÃ­da marcada para sugestÃ£o (tese â‰¥ 7) e histÃ³rico em `criticas.jsonl` (D29); compara o gancho com a melhor referÃªncia, como sugestÃ£o, cobra o loop do fim (tese/autoridade prometem o que a mÃ¡xima entrega) e a frase de comunidade no CTA (1.4.0) | ðŸ¤– |
| 6 | OK do avatar | `avatar/APROVADO_HEYGEN` com a frase do Nei para ESTA produÃ§Ã£o (um avatar por reel) | ðŸ§  |
| 7 | EstÃºdio | `python3 rtex.py avatar-enviar <pasta>`: a fala vai ao estÃºdio do HeyGen (assinatura, tela `:99`), grava `avatar/video_id.txt` | âš™ï¸ |
| 8 | Prints | `python3 rtex.py prints <pasta>`: prints reais das pÃ¡ginas do GitHub (`ferramentas/print.mjs`) e logos; LER os prints | âš™ï¸ |
| 8b | Capa chocante | `python3 rtex.py capa <pasta>`: o Codex desenha a capa do quadro 0 (manchete da tese + cena de `gancho.capa`, o momento da perda/quebra) e grava a prova `capa/abertura.codex.json`; LER a capa. O `render` recusa sem ela (D24, 1.7.1) | âš™ï¸ |
| 9 | PrÃ©via sem avatar (opcional) | numa cÃ³pia da pasta: `python3 ferramentas/tempos_sinteticos.py <cÃ³pia>` + `rtex.py cena` + `node motor/render.mjs <cÃ³pia> --quadros 1,10,20` â€” acha bug de layout antes do HeyGen | âš™ï¸ |
| 10 | Avatar e ritmo | `python3 rtex.py avatar-conferir <pasta>` (leitura) atÃ© `pronto`; `python3 rtex.py avatar <pasta>`: tempo de cada palavra (Whisper), fala esticada atÃ© ~182 palavras/min (mÃ¡x. 12%), silÃªncio antes da mÃ¡xima, 9 s de cartÃ£o. **Minutos a horas** â€” espera longa vai para o vigia `continua` | âš™ï¸ |
| 11 | Cena e render | `python3 rtex.py cena <pasta>` + `python3 rtex.py render <pasta>`: palco (`motor/palco.html`) a 30 fps + avatar no terÃ§o de baixo + trilha, âˆ’14 LUFS em 2 passadas | âš™ï¸ |
| 12 | QA | `python3 rtex.py qa <pasta>` â†’ `build/qa.json` + `build/folha.jpg` (16 quadros); LER a folha | âš™ï¸ |
| 13 | Revisor independente | `Agent` general-purpose novo (nunca fork) ou `claude -p` com `~/.claude/runbooks/revisor-independente.md`: lÃª sÃ³ a folha + `qa.json` + este README; nota em `~/projetos/wifi/scripts/revisor-nota.py` | ðŸ¤– |
| 14 | Entregar | `python3 rtex.py enviar <pasta>` (bot v3) e `python3 rtex.py fila <pasta>` (fila com timer do r7ex, canal em `publicar.fila`). Precisa do link do YouTube (portal, tÃ³pico)? Publicar direto com o yt-pubx e marcar o item da fila `feito` (regra do Nei, 05/11/2026); senÃ£o o portal pode entrar antes e ganhar o link depois | âš™ï¸ |
| 15 | ComentÃ¡rios | nada a fazer: a isca Ã© de opiniÃ£o e ninguÃ©m espera resposta. Ler os comentÃ¡rios Ã© opcional (bom para a prÃ³xima pauta). Links/fontes, se quiser, vÃ£o parados no `publicar.comentario_fixado` | Nei (opcional) |

Atalho: `python3 rtex.py fazer <pasta>` = passos 4, 8, 10, 11 e 12 em sequÃªncia.

**Pelo bot, sem sessÃ£o nenhuma (05/11/2026): `/rtex <tema>` no inemaccbot** (prefixo `RT`; antes era apelido do `/r7ex`).
O comando vale como OK do avatar daquele pedido.

| # | Passo | Comando / o que acontece | Quem |
|---|---|---|---|
| B1 | Pedido | `/rtex <tema ou tese>` no Telegram (canal e "agora" no texto; sem canal â†’ lives11) | Nei |
| B2 | Roteiro + portÃµes | fase `ficha` (`prompts/bot-ficha.md`): passos 2â€“6 acima (checar + crÃ­tico, teto de 5 rodadas), `APROVADO_HEYGEN`, `producao/producao.py --add`; mostra o `BOT-RESUMO.md` | ðŸ¤– |
| B3 | ProduÃ§Ã£o | timer `rtex-producao` (5 em 5 min, `producao/producao.py`): estÃºdio â†’ espera o HeyGen (teto 6 h) â†’ `fazer` (prints, avatar, cena, render, QA) â†’ revisor `claude -p` (`producao/revisor.md`) â†’ v3 + fila do canal; reprovou/falhou â†’ `parado` + "Falhou" no v3; depois de corrigir: `producao.py --retomar <pasta>` | âš™ï¸ + ðŸ¤– |
| B4 | Fim no bot | fase `producao`: `producao/esperar.py <pasta>` espera `na_fila` e mostra o `BOT-FIM.md` | âš™ï¸ |

Teste da produÃ§Ã£o sem HeyGen nem Telegram: `python3 producao/teste_producao.py`. Estado: `python3 producao/producao.py --status`.

---

## DecisÃµes (28/10/2026; isca de opiniÃ£o, gancho e um tema por vÃ­deo na v1.1.0)

- **Paleta INEMA:** fundo `#0c0c10`, cartÃ£o `#16161e` com borda `#272730`, texto `#e9e9ee`/`#9a9aa6`. TÃ­tulos **Sora**, corpo **Inter**,
  rÃ³tulos/fonte/Ã­ndice **JetBrains Mono**, legenda Montserrat Black com contorno preto. **Amarelo `#FACC15` racionado:** como letra
  (palavra-chave, item ativo, destaque do tÃ­tulo) e **uma Ãºnica superfÃ­cie amarela sÃ³lida no vÃ­deo inteiro: a pÃ­lula das opÃ§Ãµes da
  isca** (um elemento sÃ³, com as opÃ§Ãµes separadas por divisÃ³rias escuras). O QA conta (`background:` amarelo no palco = 1). Verde `#2bff88` sÃ³ para âœ“, vermelho `#ff2a1f` sÃ³ para âœ—/erro, `#F2B45C` na ressalva,
  azul `#38bdf8` sÃ³ na pÃ­lula inema.club.
- **Apresentador:** o avatar real do Nei no HeyGen, pelo estÃºdio (assinatura), como no r7ex â€” nÃ£o ilustraÃ§Ã£o. Fica no **terÃ§o de baixo**
  (1080Ã—640 em y 1280) o reel inteiro; os 2/3 de cima sÃ£o do conteÃºdo (como a D17 do kit para reels 9:16).
- **Um tema por vÃ­deo (v1.1.0):** o formato de lista com 5 temas diferentes no mesmo vÃ­deo saiu do modelo; as "N peÃ§as" sÃ£o os
  passos do mÃ©todo desse tema. O `checar` reprova mÃ©todo com 3 ou mais fontes diferentes.
- **Estrutura (o padrÃ£o rtex), no lugar das 7 etapas do r7ex:**
  1. `tese` â€” o **gancho** (quadro 0 + 3 primeiros segundos), com `gancho.tipo` = `contrario` (manda parar algo que todo mundo
     faz), `perda` (e se X sumisse?), `estatistica_medo` (com fonte na tela) `historia_terceiro` (com nÃºmero), `promessa` ou `acusacao` (1.3.0: a dor ou o desejo de quem assiste, em "vocÃª"). Proibido: lista
     ("5 peÃ§as do mÃªs", "N coisasâ€¦"), "vocÃª sabia queâ€¦", "eu fizâ€¦". A manchete (`tela.linhas`) tem atÃ© 6 palavras, caixa alta,
     **uma** palavra amarela (`tela.destaque`) e Ã© mais agressiva que a fala (o texto puxa quem rola sem som, a voz suaviza); jÃ¡
     estÃ¡ pronta no quadro 0, que serve de capa. Um objeto-metÃ¡fora com dano (`objeto.params.metafora`, hoje `"fio"`: agentes ligados
     por um fio que estica, arrebenta e cai) muda a cada ~1 s nos 3 primeiros segundos;
  2. `autoridade` â€” prova (nÃºmero com fonte ou autoridade) na tela **atÃ© 20 s** (contador que **pousa** no valor da fonte, ou selo);
  3. `problema` â€” a dor de quem assiste, **logo depois** da prova, com absolviÃ§Ã£o na fala ("nÃ£o Ã© culpa sua"), com um objeto (ex.: chat sendo riscado);
  4. `virada` â€” "N peÃ§as" anunciadas; o Ã­ndice 01â€“N aparece antes do 1Âº item e vira pÃ­lulas no topo atÃ© a mÃ¡xima;
  5. `metodo` â€” os passos numerados (30â€“60% do tempo), um objeto por passo, rÃ³tulo "0N / NOME";
  6. `prova` â€” um fato com fonte que confirma;
  7. `ressalva` â€” limitaÃ§Ãµes honestas faladas, legÃ­veis (â‰¥ 40 px), convertidas em instruÃ§Ã£o;
  8. `maxima` â€” antÃ­tese curta, com ~0,6â€“0,75 s de silÃªncio antes (voz e trilha somem);
  9. `cta` â€” primeiro uma frase de **comunidade** (1.4.0: "Toda semana tem kit novo, grÃ¡tis, no inema ponto club."), depois a **isca de opiniÃ£o** (v1.1.0, pedido do Nei em 28/10/2026: a isca nÃ£o pode obrigar o Nei a responder cada comentÃ¡rio):
     uma pergunta forte, emocional e com lado, ligada Ã  tese, que a pessoa responde com a prÃ³pria opiniÃ£o. O Nei diz o lado dele
     antes, para provocar. O cartÃ£o fica 9 s depois da Ãºltima palavra com a pergunta, as opÃ§Ãµes e o gesto de comentar encenado
     (a mÃ£o digita uma opÃ§Ã£o e aperta Publicar). **Nada Ã© entregue a quem comenta.**
- **Loop do fim (1.4.0):** a `tese` ou a `autoridade` prometem o que a `maxima` entrega ("no fim eu te conto por que a IA
  erra" â†’ "ela nÃ£o Ã© burra, sÃ³ nÃ£o sabe o teu trabalho"). Quem promete segura atÃ© o fim; o crÃ­tico avalia.
- **Pesquisa de ganchos (1.4.0):** `gancho.referencias` = 3â€“5 `{canal, titulo, abertura, gatilho}` de quem fala do tema no
  YouTube. Ã‰ a rÃ©gua do crÃ­tico (o nosso gancho tem de ser pelo menos tÃ£o forte quanto o melhor) e fica sÃ³ no `roteiro.json`:
  nÃºmero e nome de terceiro nÃ£o vÃ£o para fala, tÃ­tulo ou descriÃ§Ã£o.
- **A isca no `roteiro.json`:**
  ```json
  "isca": {"tipo": "opiniao", "pergunta": "Um agente sÃ³ ou um para cada tarefa?", "opcoes": ["UM", "VÃRIOS"],
           "lado": "um agente sÃ³ (o Nei diz antes de perguntar)", "tensao": "agente"}
  ```
  `pergunta` termina em "?" (â‰¤ 70 caracteres) e Ã© dita no CTA; `opcoes` = 2 ou 3 palavras em CAIXA ALTA, ditas no CTA (sem
  `opcoes`, a pergunta Ã© aberta e `exemplo` Ã© a resposta curta que a mÃ£o digita); `lado` = a posiÃ§Ã£o do Nei; `tensao` = uma palavra
  da pergunta que estÃ¡ no quadro 0 (manchete ou fala da tese) e volta na mÃ¡xima ou no CTA. `publicar.descricao` termina com a pergunta.
  O `checar` reprova promessa de entrega em qualquer fala, na isca, nos parÃ¢metros do CTA, no tÃ­tulo, na descriÃ§Ã£o e no contexto
  ("te mando", "eu mando", "eu envio", "manda o link", "link na bio", "comenta X queâ€¦", "para receber", "no privado") e, na fala,
  qualquer menÃ§Ã£o ao comentÃ¡rio fixado. `isca.palavra` e `isca.entregavel` dÃ£o erro: acabaram. `publicar.comentario_fixado` pode
  trazer links e fontes (fica parado, ninguÃ©m precisa interagir).
- **Mantido do r7ex:** avatar pelo estÃºdio, legenda karaokÃª, painÃ©is no tempo da fala, ritmo (`rtex/ritmo.py`), Whisper/retempo,
  crÃ­tico ðŸ¤– + revisor independente, fila com timer e envio ao v3.
- **Ritmo e som:** fala 160â€“190 palavras/min, âˆ’14 LUFS (TP â‰¤ âˆ’1,5), troca visual â‰¥ 17/min (medida pelos eventos da cena; a rÃ©gua de
  luminÃ¢ncia a 1 fps vai no QA como informaÃ§Ã£o, porque dissolve subconta).
- **Zonas seguras do reel:** nada Ãºtil abaixo de 80% da altura (y > 1536) nem na coluna direita dos Ã­cones da rede (x > 950).
  O conteÃºdo fica nos 2/3 de cima; o cartÃ£o de comentÃ¡rio termina em x 940.
- **Ã‰tica:** nÃºmero sÃ³ com fonte lida no dia; a voz nÃ£o infla a tela; "grÃ¡tis" sÃ³ se a pÃ¡gina diz; a ressalva vem antes da mÃ¡xima;
  a isca nÃ£o promete nada.

## O que tem aqui

| Arquivo | O que faz |
|---|---|
| `rtex.py` | a linha de comando (validador, crÃ­tico, estÃºdio, prints, cena, render, QA, envio, fila) |
| `modelo/roteiro.json` | roteiro modelo da v1.1.0 (um tema: "um agente sÃ³ e uma pasta por tarefa", gancho contrÃ¡rio, isca de opiniÃ£o) â€” o formato do `roteiro.json` |
| `rtex/cena.py` | roteiro + tempos das palavras â†’ `cena.js` (cada gatilho de palavra vira um instante; lista de eventos para o QA) |
| `motor/palco.html` | a composiÃ§Ã£o: componentes `tese` (com a metÃ¡fora `fio` no quadro 0), `contador`, `chat_riscado`, `indice` (+ pÃ­lulas de progresso), `pasta`, `repo` (print real + estrelas), `manchete`, `selo_prova`, `ressalva`, `maxima` (flash tipogrÃ¡fico), `isca` (pergunta + pÃ­lula amarela das opÃ§Ãµes) e a caixa de comentÃ¡rio |
| `motor/render.mjs` | filma o palco a 30 fps (Playwright, tela `:99`) |
| `motor/mix.sh` | avatar no terÃ§o de baixo + trilha com ducking + loudness em 2 passadas |
| `rtex/qa.py` | mediÃ§Ãµes e folha de revisÃ£o |
| `rtex/ritmo.py`, `retempo.py`, `whisper.py`, `pecas.py`, `heygen/` | cÃ³pias do r7ex v1.1.0 (ritmo da fala, tempos, transcriÃ§Ã£o, prints/logos, estÃºdio do HeyGen) |
| `ferramentas/print.mjs` | print de pÃ¡gina pelo Playwright |
| `ferramentas/tempos_sinteticos.py` | prÃ©via do palco sem avatar (tempos e ritmo sintÃ©ticos; com um vÃ­deo cinza de marcaÃ§Ã£o no lugar do avatar dÃ¡ atÃ© para rodar `render` e `qa`) |
| `prompts/critico.md` | pedido do crÃ­tico de viralidade |

## PendÃªncias

- Registrar as decisÃµes do rtex no kit `inema-design` (`DECISOES.md`/`HISTORICO.md`) â€” o orquestrador decide o nÃºmero (o D18 jÃ¡ estÃ¡ duplicado lÃ¡).
- Skill `/rtex` no terminal (a produÃ§Ã£o sem sessÃ£o e o `/rtex` do bot saÃ­ram em 05/11/2026).
- Modo longo (110â€“135 s), skin claro (`papel`) e composiÃ§Ã£o em HyperFrames ficam para a v2.
- A ediÃ§Ã£o publicada `2026-10-28-cinco-pecas-ia` Ã© do formato antigo (isca PASTA + entregÃ¡vel, lista de 5 temas); propostas de
  pergunta e manchete para a prÃ³xima em `edicoes/2026-10-28-cinco-pecas-ia/PROPOSTA-ISCA.md` (nÃ£o re-renderizar sem o OK do Nei).

## LicenÃ§a
MIT.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>