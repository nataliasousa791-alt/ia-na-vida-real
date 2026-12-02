# Como montar um radar de ideias com IA sem copiar ninguém

**Status:** guia de experimento real. Mostra como separar a etapa de observar tendências da etapa de criar ideias originais, com trava contra repetição.
**Versão:** 001 · **Data:** 05/12/2026

## Para quem serve

- **Uso pessoal:** acompanhar assuntos que estão em alta na sua área e receber um resumo de leitura rápida, sem passar horas rolando feeds.
- **Pequeno negócio:** transformar sinais do que o público anda comentando em ideias próprias de vídeos, fotos ou textos, sem copiar concorrentes e sem repetir o mesmo assunto toda semana.

## O que você precisa

- Uma ferramenta de IA com acesso à busca ou resumo de anotações (pode ser usada manualmente ou com automação agendada no computador).
- Uma pasta ou arquivo simples de histórico com os temas que você já publicou (para evitar repetição).
- Um arquivo de anotações curtas com 2 partes: o que chamou atenção fora e o que funcionou nos seus próprios posts recentes.

**Limitações reais:** plataformas mudam layout e podem bloquear buscas automáticas com pedido de login ou verificação anti-robô. Quando isso acontece, o processo precisa pular aquela fonte e registrar o bloqueio — nunca inventar visualizações ou comentários faltantes.

## Passo a passo

1. **Crie o papel do "Radar" (somente leitura).** Defina que ele só observa e resume. Para cada referência encontrada, ele anota: gancho dos 2 primeiros segundos (em até 12 palavras), formato (ex.: bastidores, pergunta, lista rápida), assunto e por que funcionou. Proíba baixar arquivos ou copiar frases inteiras.
2. **Anote também o seu próprio desempenho.** Guarde em um arquivo simples os seus últimos posts com visualizações e comentários, para saber o que o seu público realmente respondeu.
3. **Separe o papel do "Tradutor" (criação do zero).** Ele lê o resumo do Radar + seu histórico de temas já postados e escreve ideias inéditas na sua voz.
4. **Reaproveite a lógica, nunca o texto.** Em vez de copiar uma frase viral, o Tradutor pega apenas o mecanismo (por exemplo: "começar mostrando um erro comum") e aplica à sua realidade.
5. **Trave repetições e números inventados.** Antes de sugerir uma pauta nova, a IA confere a lista do que já foi ao ar. Se algum dado não estiver visível na fonte, ela marca como não informado (`null`).

## Prompt copiável

```text
Você vai trabalhar em duas etapas separadas para me ajudar a ter ideias de conteúdo original, sem copiar ninguém.

Etapa 1 — Radar (só observa):
Com base nos links ou resumos que eu te mandar abaixo (e nos resultados recentes do meu próprio perfil), faça uma tabela curta com no máximo 5 linhas contendo:
- Assunto
- Formato (ex.: bastidores, pergunta direta, passo a passo)
- Gancho dos primeiros segundos (resumido com suas palavras, sem copiar frases)
- Por que chamou atenção

Etapa 2 — Tradutor (cria do zero):
Agora leia minha lista de temas já publicados e gere 3 ideias inéditas para o meu negócio/perfil:
- Não repita nenhum tema que já está na minha lista.
- Aproveite apenas a lógica do gancho ou o formato da Etapa 1, adaptando 100% para a minha realidade e minha voz.
- Pelo menos 1 ideia deve seguir um formato que já funcionou bem no meu próprio histórico.
- Se faltar algum número ou informação nos dados enviados, diga que está ausente — nunca invente métricas.
```

## Exemplo fictício

**Cenário de exemplo (padaria de bairro — dados fictícios):**

| O que o Radar notou | Por que funcionou | Ideia original do Tradutor |
|---|---|---|
| Vídeo curto mostrando erro na cozinha antes do acerto | Curiosidade imediata nos 2 primeiros segundos | Mostrar a fornada de pão que quase passou do ponto às 5h e como ajustamos o forno |
| Pergunta direta na tela com duas opções | Gera debate rápido nos comentários | Enquete simples: pão francês mais clarinho ou bem cascudo no café da manhã? |

## Como testar se funcionou

- As ideias geradas soam como algo que você realmente diria ou faria no dia a dia?
- A IA evitou copiar frases inteiras das referências?
- Ela realmente bloqueou temas que você colocou na lista de "já publicados"?

## Cuidados com dados sensíveis

- Não envie senhas, contas de clientes ou faturamento privado para gerar ideias públicas.
- Quando usar automação no navegador, nunca tente burlar pedidos de login ou verificações de segurança: pule a fonte bloqueada e avise no resumo.

## Adaptações e alternativas

- **Sem automação:** reserve 15 minutos na segunda-feira, junte 4 links que chamaram atenção e cole direto no prompt acima.
- **Para estudos ou trabalho:** troque "posts virais" por relatórios ou editais da semana; o Radar resume os pontos principais e o Tradutor transforma em tarefas práticas para a sua equipe.

## Links oficiais

- Link público deste guia: https://github.com/nataliasousa791-alt/ia-na-vida-real/blob/main/008-radar-de-tendencias-sem-copiar.md
