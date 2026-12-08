# Como montar um radar de ideias com IA sem copiar ninguÃ©m

**Status:** guia de experimento real. Mostra como separar a etapa de observar tendÃªncias da etapa de criar ideias originais, com trava contra repetiÃ§Ã£o.
**VersÃ£o:** 001 Â· **Data:** 05/12/2026

## Para quem serve

- **Uso pessoal:** acompanhar assuntos que estÃ£o em alta na sua Ã¡rea e receber um resumo de leitura rÃ¡pida, sem passar horas rolando feeds.
- **Pequeno negÃ³cio:** transformar sinais do que o pÃºblico anda comentando em ideias prÃ³prias de vÃ­deos, fotos ou textos, sem copiar concorrentes e sem repetir o mesmo assunto toda semana.

## O que vocÃª precisa

- Uma ferramenta de IA com acesso Ã  busca ou resumo de anotaÃ§Ãµes (pode ser usada manualmente ou com automaÃ§Ã£o agendada no computador).
- Uma pasta ou arquivo simples de histÃ³rico com os temas que vocÃª jÃ¡ publicou (para evitar repetiÃ§Ã£o).
- Um arquivo de anotaÃ§Ãµes curtas com 2 partes: o que chamou atenÃ§Ã£o fora e o que funcionou nos seus prÃ³prios posts recentes.

**LimitaÃ§Ãµes reais:** plataformas mudam layout e podem bloquear buscas automÃ¡ticas com pedido de login ou verificaÃ§Ã£o anti-robÃ´. Quando isso acontece, o processo precisa pular aquela fonte e registrar o bloqueio â€” nunca inventar visualizaÃ§Ãµes ou comentÃ¡rios faltantes.

## Passo a passo

1. **Crie o papel do "Radar" (somente leitura).** Defina que ele sÃ³ observa e resume. Para cada referÃªncia encontrada, ele anota: gancho dos 2 primeiros segundos (em atÃ© 12 palavras), formato (ex.: bastidores, pergunta, lista rÃ¡pida), assunto e por que funcionou. ProÃ­ba baixar arquivos ou copiar frases inteiras.
2. **Anote tambÃ©m o seu prÃ³prio desempenho.** Guarde em um arquivo simples os seus Ãºltimos posts com visualizaÃ§Ãµes e comentÃ¡rios, para saber o que o seu pÃºblico realmente respondeu.
3. **Separe o papel do "Tradutor" (criaÃ§Ã£o do zero).** Ele lÃª o resumo do Radar + seu histÃ³rico de temas jÃ¡ postados e escreve ideias inÃ©ditas na sua voz.
4. **Reaproveite a lÃ³gica, nunca o texto.** Em vez de copiar uma frase viral, o Tradutor pega apenas o mecanismo (por exemplo: "comeÃ§ar mostrando um erro comum") e aplica Ã  sua realidade.
5. **Trave repetiÃ§Ãµes e nÃºmeros inventados.** Antes de sugerir uma pauta nova, a IA confere a lista do que jÃ¡ foi ao ar. Se algum dado nÃ£o estiver visÃ­vel na fonte, ela marca como nÃ£o informado (`null`).

## Prompt copiÃ¡vel

```text
VocÃª vai trabalhar em duas etapas separadas para me ajudar a ter ideias de conteÃºdo original, sem copiar ninguÃ©m.

Etapa 1 â€” Radar (sÃ³ observa):
Com base nos links ou resumos que eu te mandar abaixo (e nos resultados recentes do meu prÃ³prio perfil), faÃ§a uma tabela curta com no mÃ¡ximo 5 linhas contendo:
- Assunto
- Formato (ex.: bastidores, pergunta direta, passo a passo)
- Gancho dos primeiros segundos (resumido com suas palavras, sem copiar frases)
- Por que chamou atenÃ§Ã£o

Etapa 2 â€” Tradutor (cria do zero):
Agora leia minha lista de temas jÃ¡ publicados e gere 3 ideias inÃ©ditas para o meu negÃ³cio/perfil:
- NÃ£o repita nenhum tema que jÃ¡ estÃ¡ na minha lista.
- Aproveite apenas a lÃ³gica do gancho ou o formato da Etapa 1, adaptando 100% para a minha realidade e minha voz.
- Pelo menos 1 ideia deve seguir um formato que jÃ¡ funcionou bem no meu prÃ³prio histÃ³rico.
- Se faltar algum nÃºmero ou informaÃ§Ã£o nos dados enviados, diga que estÃ¡ ausente â€” nunca invente mÃ©tricas.
```

## Exemplo fictÃ­cio

**CenÃ¡rio de exemplo (padaria de bairro â€” dados fictÃ­cios):**

| O que o Radar notou | Por que funcionou | Ideia original do Tradutor |
|---|---|---|
| VÃ­deo curto mostrando erro na cozinha antes do acerto | Curiosidade imediata nos 2 primeiros segundos | Mostrar a fornada de pÃ£o que quase passou do ponto Ã s 5h e como ajustamos o forno |
| Pergunta direta na tela com duas opÃ§Ãµes | Gera debate rÃ¡pido nos comentÃ¡rios | Enquete simples: pÃ£o francÃªs mais clarinho ou bem cascudo no cafÃ© da manhÃ£? |

## Como testar se funcionou

- As ideias geradas soam como algo que vocÃª realmente diria ou faria no dia a dia?
- A IA evitou copiar frases inteiras das referÃªncias?
- Ela realmente bloqueou temas que vocÃª colocou na lista de "jÃ¡ publicados"?

## Cuidados com dados sensÃ­veis

- NÃ£o envie senhas, contas de clientes ou faturamento privado para gerar ideias pÃºblicas.
- Quando usar automaÃ§Ã£o no navegador, nunca tente burlar pedidos de login ou verificaÃ§Ãµes de seguranÃ§a: pule a fonte bloqueada e avise no resumo.

## AdaptaÃ§Ãµes e alternativas

- **Sem automaÃ§Ã£o:** reserve 15 minutos na segunda-feira, junte 4 links que chamaram atenÃ§Ã£o e cole direto no prompt acima.
- **Para estudos ou trabalho:** troque "posts virais" por relatÃ³rios ou editais da semana; o Radar resume os pontos principais e o Tradutor transforma em tarefas prÃ¡ticas para a sua equipe.

## Links oficiais

- Link pÃºblico deste guia: https://github.com/nataliasousa791-alt/ia-na-vida-real/blob/main/011-radar-de-ideias-sem-copiar.md

