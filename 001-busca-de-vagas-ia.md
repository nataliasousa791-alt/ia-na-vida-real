# Como pedir para uma IA reunir vagas de emprego em uma lista

**Status:** protótipo. Este guia descreve um experimento. Os passos abaixo não foram comprovados em uma execução real de rotina automática. Testes manuais com um bom pedido são o ponto de partida.
**Versão:** 001 · **Data:** 02/12/2026

## Para quem serve

- **Pessoa procurando emprego:** juntar, em um só lugar, vagas que combinam com o que você busca, em vez de abrir vários sites todo dia.
- **Pequeno negócio:** usar a mesma ideia para acompanhar novos fornecedores, licitações ou oportunidades de negócio.

## O que você precisa

- Uma ferramenta de IA que consiga **pesquisar na internet** (alguns assistentes têm essa função; em outros ela precisa ser ativada).
- Uma conta nessa ferramenta. Algumas são gratuitas, mas limitadas; outras cobram assinatura. Confira antes de começar.
- Tempo para conferir os resultados. A IA pode errar, citar vagas antigas ou deixar de encontrar algumas.

**Limitações:** a busca depende do que a ferramenta consegue acessar. Sites que exigem login ou que bloqueiam buscas automáticas podem não aparecer. Não há garantia de resultado.

## Passo a passo (manual)

1. **Escreva o que você procura.** Cargo, cidade ou modalidade (remoto, presencial, híbrido), faixa salarial se quiser e o que deve ficar de fora.
2. **Abra a ferramenta de IA** e escolha a opção de pesquisa na internet, se ela existir.
3. **Cole o prompt abaixo**, trocando os campos entre colchetes.
4. **Confira cada vaga.** Abra o link, veja a data de publicação e confirme que a vaga ainda está aberta.
5. **Guarde o que interessa** em uma planilha simples: título, empresa, link, data e observação.
6. **Repita a busca** em outro dia para ver o que é novo. Peça para ela ignorar as vagas que você já tem.

## Prompt copiável

```text
Quero uma lista de vagas abertas que combinem com o seguinte perfil:
- Cargo ou área: [ex.: assistente administrativo]
- Cidade ou modalidade: [ex.: remoto, ou presencial em Manaus]
- Palavras que devem aparecer ou ser evitadas: [ex.: incluir "atendimento"; excluir "vendas externas"]
- Faixa salarial, se importante: [ex.: a partir de R$ 2.500, ou "não informar"]

Pesquise na internet e responda em uma tabela com estas colunas:
| Cargo | Empresa | Local | Data de publicação | Link | Observação |

Regras:
- Inclua somente vagas que encontrou com link direto.
- Se não conseguir ver a data de publicação, escreva "não informada".
- Não invente vagas. Se encontrar poucas, diga quantas.
- No fim, liste em uma frase o que você não conseguiu verificar.
```

## Exemplo fictício

**Entrada (exemplo fictício):**
Cargo: auxiliar de logística. Cidade: Manaus, presencial. Excluir: turnos noturnos.

**Saída (exemplo fictício, sem vaga real):**

| Cargo | Empresa | Local | Data de publicação | Link | Observação |
|---|---|---|---|---|---|
| Auxiliar de logística (exemplo) | Empresa Exemplo Ltda. | Manaus | 20/11/2026 | https://exemplo.com/vaga-1 | Horário comercial |

Duas vagas encontradas. Não consegui verificar a data de uma delas.

## Como testar se funcionou

- Os links abrem e levam à mesma vaga?
- As datas batem com o que está no site?
- Alguma vaga contradiz o que você pediu? Se sim, ajuste o prompt e repita.

## Evitar dados sensíveis

- Não cole seu currículo completo, CPF, telefone ou endereço no prompt se a ferramenta não for sua de confiança.
- Use apenas dados públicos e termos gerais de busca.

## Para negócios e outras situações

- **Fornecedores:** troque "vagas" por "fornecedores de [produto] em [região]" e peça nome, contato público e site.
- **Oportunidades:** peça editais, chamadas públicas ou feiras com data marcada.

## Se a ferramenta não tiver pesquisa na internet ou agendamento

- Repita a busca manualmente uma vez por semana, com o mesmo prompt.
- Use um alerta de busca em um site de vagas, se ele oferecer.
- Mantenha a planilha como fonte única e confira os links antes de se candidatar.

## Limitações e alternativas

- A IA pode errar ou se basear em páginas desatualizadas. Sempre confira o link oficial.
- Automatizar buscas e agendamentos depende de a ferramenta permitir. Verifique os termos de uso.
- Se preferir, use somente os sites de vagas que você já conhece.

## Links oficiais

- Link público deste guia: https://github.com/nataliasousa791-alt/ia-na-vida-real/blob/main/001-busca-de-vagas-ia.md
