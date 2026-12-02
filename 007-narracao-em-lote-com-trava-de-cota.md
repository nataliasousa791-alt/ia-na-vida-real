# Como gerar várias narrações de IA em um único pedido (com trava de gasto e plano B)

**Status:** guia de experimento real. Mostra como juntar várias falas em uma só chamada de voz, fatiar os trechos pelo silêncio e proteger seu limite diário.
**Versão:** 001 · **Data:** 04/12/2026

## Para quem serve

- **Uso pessoal:** transformar textos longos, resumos de estudo ou roteiros em vários áudios organizados de uma vez, sem clicar frase por frase.
- **Pequeno negócio:** produzir narrações de vídeos curtos, catálogos ou tutoriais gastando menos chamadas de API e sem correr risco de misturar duas vozes no mesmo vídeo.

## O que você precisa

- Um serviço de voz por IA que aceite texto com vários parágrafos (por exemplo, Gemini TTS, ElevenLabs ou similar).
- Um código simples em Python ou Node.js (que você pode pedir para uma IA gerar com o prompt abaixo) para:
  1. registrar o contador diário de uso em um arquivo local (ex.: `uso_diario.json`);
  2. enviar os parágrafos juntos pedindo pausa silenciosa entre eles;
  3. detectar os trechos de silêncio no arquivo WAV e salvar um áudio para cada fala.
- Uma voz alternativa gratuita ou local (como o Edge TTS) como plano B caso a voz principal falhe ou o limite do dia termine.

**Limitações e custos:** um contador local controla o número de chamadas feitas pelo seu script, mas não substitui conferir o painel de faturamento do provedor de IA. Se uma fala tiver uma pausa longa no meio da mesma frase, o detector de silêncio pode errar a contagem e exigir ajuste no texto ou no tempo mínimo de pausa.

## Passo a passo

1. **Separe as falas em parágrafos limpos.** Cada parágrafo vira um arquivo de áudio separado no final. Evite reticências ou pausas muito longas dentro do mesmo parágrafo.
2. **Peça pausas silenciosas entre parágrafos.** Na instrução enviada ao gerador de voz, peça uma pausa silenciosa perceptível (por exemplo, pelo menos 0,8 segundo) entre um parágrafo e outro, sem ler números ou instruções em voz alta.
3. **Crie uma trava diária antes da chamada.** Antes de enviar o pedido, o script lê um arquivo local com a data e a quantidade de tentativas do dia. Se atingir o teto definido (por exemplo, 6 chamadas por dia), ele bloqueia a requisição na hora.
4. **Fatie o áudio só se a conta bater.** O detector analisa o volume do arquivo WAV e procura exatamente `N - 1` pausas silenciosas para `N` falas. Se encontrar menos ou mais pausas que o esperado, cancela o corte em vez de entregar áudios errados.
5. **Ative o plano B para o lote inteiro.** Se a chamada falhar, a cota acabar ou o corte não bater, o sistema descarta os arquivos parciais, mantém intacto o que já existia e refaz **todas** as falas com a voz reserva — assim o vídeo nunca fica com duas vozes diferentes.

## Prompt copiável

```text
Crie um script simples em Python (com módulo wave e numpy) para gerar narrações em lote com proteção de custo e plano B.

Regras:
1. Receba uma lista de frases (falas) e junte todas em um único pedido de texto para a API de voz, separando por linhas em branco e instruindo a voz a fazer pelo menos 0,8 segundo de silêncio entre cada parágrafo.
2. Antes de chamar a API, leia um arquivo local uso_diario.json com a data de hoje e o número de tentativas; se atingir o limite máximo do dia (ex.: 6), bloqueie a chamada e avise para usar a voz reserva.
3. Analise o arquivo WAV retornado procurando exatamente (N - 1) intervalos de silêncio dentro do áudio. Se a quantidade bater, salve trecho_00.wav, trecho_01.wav... sem nunca sobrescrever arquivos que já existem.
4. Se qualquer etapa falhar, não deixe arquivos quebrados na pasta e devolva um erro claro para o fluxo usar a voz alternativa em todas as falas.
```

## Exemplo fictício

**Entrada (3 falas enviadas juntas em 1 chamada):**
1. `"Abertura: veja como organizar seus pedidos da semana em cinco minutos."`
2. `"Passo um: junte todas as mensagens em uma única lista antes de começar."`
3. `"Passo dois: confira o resumo final antes de enviar qualquer resposta."`

**Saída esperada na pasta:**
- `uso_diario.json` atualizado (`1 / 6` chamadas no dia)
- `trecho_00.wav` (3,8 s)
- `trecho_01.wav` (4,2 s)
- `trecho_02.wav` (3,9 s)

## Como testar se funcionou

- O áudio final tem exatamente a mesma quantidade de arquivos que a lista de frases enviada?
- Se você rodar o comando de novo para a mesma pasta, ele recusa sobrescrever os arquivos já prontos?
- Se simular o limite diário esgotado no `uso_diario.json`, o programa bloqueia o envio antes de gastar uma nova chamada?

## Cuidados com dados sensíveis

- Nunca coloque chaves de API (`GEMINI_API_KEY` ou equivalentes) dentro do código ou em arquivos enviados para a internet; use variáveis de ambiente.
- Se usar o modelo para gravar áudios de atendimento, não envie dados pessoais de clientes nos exemplos de teste.

## Adaptações e alternativas

- **Sem programação:** você pode colar roteiros separados por marcadores em uma ferramenta de áudio com pausa manual e recortar depois em um editor gratuito como o Audacity.
- **Outros usos em lote:** a mesma ideia de "juntar em 1 chamada + trava diária + plano B" funciona para resumir dezenas de avaliações de clientes ou classificar notas fiscais sem disparar uma requisição por item.

## Links oficiais

- Link público deste guia: https://github.com/nataliasousa791-alt/ia-na-vida-real/blob/main/007-narracao-em-lote-com-trava-de-cota.md
