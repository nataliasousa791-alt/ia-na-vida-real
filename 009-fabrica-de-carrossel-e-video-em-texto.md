# Como transformar um arquivo de texto simples em carrossel e vídeo narrado

**Status:** guia baseado em experimento real de automação local. Mostra como padronizar um único roteiro em `.txt` (bloco de notas) para gerar imagens de carrossel, vídeo vertical narrado e arquivos de legenda em uma única execução.
**Versão:** 001 · **Data:** 06/12/2026

## Para quem serve

- **Pequeno negócio ou autônomo:** montar sequências semanais de dicas, cardápios ou listas em carrossel e vídeo curto sem precisar diagramar slide por slide nem editar áudio manualmente toda vez.
- **Uso pessoal ou educativo:** transformar resumos de estudo, listas de hábitos ou histórias curtas em cartões visuais e vídeos narrados a partir de um único arquivo de rascunho.

## O que você precisa

- Um editor de texto simples (Bloco de Notas, VS Code ou similar) para preencher arquivos `.txt`.
- Uma ferramenta de IA para ajudar a redigir os roteiros no formato certo e, se quiser montar seu próprio motor local, gerar o script em Python.
- Para rodar o motor local no computador (versão gratuita):
  - **Python** com um conversor de texto em fala (como `edge-tts`, que oferece vozes naturais em português sem custo de assinatura).
  - **Playwright** (ou navegador automatizado) para transformar modelos HTML fixos em imagens PNG e quadros de vídeo.
  - **FFmpeg** (ferramenta gratuita de linha de comando) para juntar quadros, narração, música de fundo (`.mp3`) e efeitos sonoros em um arquivo `.mp4`.

**Limitações reais:** a primeira configuração do motor no computador exige instalar Python e FFmpeg (você pode pedir ajuda à IA para esse passo). Depois de pronto, o uso diário vira só editar texto e dar dois cliques — mas se faltar o arquivo de música citado no roteiro ou se alguma linha fugir do número esperado de colunas, o script interrompe a geração e avisa. Vozes automáticas também costumam soletrar palavras inteiras em letras maiúsculas se não houver tratamento ou coluna separada de fala.

## Como funciona na prática

1. **Padronize o cabeçalho do arquivo `.txt`.** No topo do roteiro, você define opções simples em formato `CHAVE: valor`, como:
   - `ARQUIVO:` nome curto sem acento nem espaço para nomear a pasta/saída.
   - `ESTILO:` nome do visual escolhido (por exemplo, `claro`, `colorido` ou `escuro`).
   - `VOZ:` e `VELOCIDADE:` qual voz vai narrar e em que ritmo (ex.: `+12%`).
   - `MUSICA:` o nome do `.mp3` que já está salvo na pasta de trilhas.
   - `CAPA_TITULO:` usando `|` para quebrar a linha e `*palavra*` para destacar termos.
2. **Escreva cada cartão em uma única linha com separador `|`.** Em vez de abrir vários documentos, cada item segue uma ordem fixa:
   `Tópico | Frase principal | Virada ou complemento | Narração opcional`
3. **Use a 4ª coluna para corrigir a pronúncia.** Se você escreveu *"ISSO"* em maiúsculas para chamar atenção no texto da imagem, a narração automática pode ler *"i-esse-esse-ó"*. Colocando na 4ª coluna a forma natural (*"isso"*), o visual mantém a ênfase e o áudio sai certo.
4. **Dispare com um atalho de dois cliques.** Um lançador simples (como um `.bat` no Windows que lista os arquivos da pasta de roteiros) abre a escolha do arquivo e chama o script que gera:
   - Todas as lâminas do carrossel em **PNG (`1080×1350`)**;
   - Um **vídeo vertical (`MP4`)** com transições, narração, trilha de fundo e efeitos sonoros;
   - Os arquivos `.txt` de legenda já separados para carrossel e vídeo.

## Modelo copiável de roteiro (`.txt`)

```text
# Linhas com # são comentários ignorados pelo gerador
ARQUIVO: guia-cafe-da-manha
ESTILO: colorido
VOZ: feminina
VELOCIDADE: +12%
MUSICA: lofi.mp3

CABECALHO: CAFÉ SEM PRESSA
CAPA_TITULO: 3 detalhes|que mudam|seu *café*|em casa.
CAPA_CHAMADA: ARRASTA →
CTA_FRASE: Qual desses|você já faz?
NARRACAO_ABERTURA: Três detalhes simples que mudam seu café da manhã em casa.
NARRACAO_FINAL: Salva esse guia para testar amanhã cedo.

# ITEM | frase principal | virada | narração opcional (como deve ser falado)
1. Água | Não deixe ferver demais. | Apague o fogo antes das bolhas grandes.
2. Moagem | Café fino demais amarga. | Se entupir o filtro, engrosse um pouco.
3. Xícara | Esquente a xícara antes. | Só ISSO já segura o calor por mais tempo. | Só isso já segura o calor por mais tempo.

LEGENDA:
Três ajustes simples para melhorar o café passado em casa sem trocar de equipamento.
```

## Prompt copiável para montar sua própria fábrica com IA

```text
Quero criar um pequeno gerador local no meu computador que transforme um arquivo de texto simples (.txt) em dois formatos prontos na mesma pasta:
1) Uma sequência de imagens PNG (1080x1350) para carrossel;
2) Um vídeo vertical MP4 narrado com música de fundo suave.

Regras que o gerador deve seguir:
- Ler cabeçalhos simples no topo do .txt (ARQUIVO, ESTILO, VOZ, VELOCIDADE, MUSICA, CAPA_TITULO, LEGENDA).
- Permitir que | quebre linha no título e *palavra* fique em cor de destaque.
- Ler cada card no formato: Tópico | Frase principal | Virada | Narração opcional. Se a 4ª coluna estiver preenchida, usar ela apenas no áudio para evitar erros de pronúncia.
- Gerar a narração usando uma biblioteca gratuita em português (como edge-tts) e montar os slides usando um template HTML fixo capturado em PNG.
- Criar um atalho simples (arquivo .bat no Windows ou .sh no Mac/Linux) para eu escolher o roteiro da lista sem precisar digitar comandos todo dia.

Me entregue primeiro a estrutura de pastas sugerida e o código comentado passo a passo.
```

## Exemplo fictício de uso

**Cenário de exemplo (cafeteria de bairro — dados fictícios):**

- **Antes:** 1 hora e meia toda semana montando 6 telas no editor de imagem e depois refazendo tudo em formato de vídeo.
- **Com o bloco de notas:** o dono preenche 1 roteiro `.txt` em 10 minutos na segunda-feira, dá dois cliques no atalho e já sai com as imagens do carrossel, o vídeo narrado e a legenda prontos na pasta de saída.

## Como testar se funcionou

- Verifique se a quantidade de colunas separadas por `|` bate com a esperada em todas as linhas do `.txt`.
- Ouça os primeiros 15 segundos do vídeo gerado para confirmar se nenhuma sigla ou palavra em maiúsculas foi soletrada (se foi, preencha a 4ª coluna daquela linha).
- Confira se as imagens geradas estão no tamanho certo (`1080×1350`) e sem texto cortado nas bordas.

## Cuidados com dados sensíveis

- Não coloque senhas, dados de clientes ou endereços privados dentro dos arquivos `.txt` que vão virar postagens públicas.
- Antes de publicar vídeos com música de fundo, use sempre trilhas livres de direitos autorais ou licenciadas para redes sociais.

## Adaptações e alternativas

- **Sem instalar nada no computador:** use apenas o modelo de `.txt` acima para escrever seus roteiros mais rápido com a IA e cole cada linha manualmente em ferramentas visuais como o Canva.
- **Para equipes ou escolas:** o mesmo sistema pode transformar roteiros de aula ou comunicados internos em slides padronizados + áudio explicativo em minutos.

## Links oficiais

- Link público deste guia: https://github.com/nataliasousa791-alt/ia-na-vida-real/blob/main/009-fabrica-de-carrossel-e-video-em-texto.md
