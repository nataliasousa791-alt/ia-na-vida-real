# Como montar um painel no celular só de leitura para acompanhar suas tarefas

**Status:** guia de experimento. Mostra como estruturar uma página simples protegida por senha para conferir rotinas sem dar permissão de edição.
**Versão:** 001 · **Data:** 03/12/2026

## Para quem serve

- **Uso pessoal:** conferir pelo celular se tarefas automáticas, backups ou planilhas rodaram no computador de casa sem precisar abrir o notebook.
- **Pequeno negócio:** acompanhar pedidos do dia, avisos de erro ou status da operação de longe, sem liberar edição para ninguém.

## O que você precisa

- Uma pasta ou arquivo simples onde suas rotinas gravam o último status (por exemplo, um arquivo JSON ou uma tabela).
- Um servidor web local leve (em Python ou Node) que só **lê** esses dados e exige senha antes de abrir a tela.
- Um túnel seguro (como Cloudflare Tunnel ou Tailscale) para acessar a página do celular sem abrir portas do roteador.

**Limitações e custos:** deixar o computador desligado faz o painel parar de atualizar. Túneis gratuitos costumam atender uso pessoal, mas confira os termos e limites antes.

## Passo a passo

1. **Separe leitura de controle.** O painel nunca deve ter botões de apagar, publicar ou mudar configurações — ele serve só para olhar.
2. **Defina os 4 blocos essenciais da tela:** o que está ativo agora, os próximos horários, os alertas do que falhou e a saúde básica do computador (ex.: memória livre).
3. **Crie uma tela de senha antes de tudo.** Guarde apenas o resumo criptografado (*hash*) da senha, bloqueie após várias tentativas erradas e nunca mostre caminhos de pastas ou chaves na tela.
4. **Gere a interface mobile com o prompt abaixo**, em HTML e CSS simples que caiba bem na tela do celular.
5. **Publique via túnel seguro** e teste abrindo no navegador do celular usando os dados de exemplo antes de ligar os seus.

## Prompt copiável

```text
Crie uma página web leve para celular (mobile-first), em modo somente leitura, para acompanhar tarefas automáticas que rodam no computador.

Regras:
- Fundo escuro, alto contraste e leitura confortável no celular.
- Mostre 4 cartões no topo: Tarefas ativas, Concluídas hoje, Alertas e Memória livre do PC.
- Abaixo, liste cada rotina com: nome curto, horário da última execução, próximo horário e um selo de status (Ativo, Concluído ou Atenção).
- Não inclua botões para editar, apagar ou executar tarefas: o painel é apenas para consulta.
- Use dados fictícios de exemplo (como Backup Diário e Planilha de Compras) para eu testar o visual primeiro.
```

## Exemplo fictício

**Saída esperada no celular (dados fictícios):**

| Tarefa | Última execução | Próxima | Status |
|---|---|---|---|
| Backup de fotos | 08:00 | Amanhã 08:00 | Concluído |
| Resumo de gastos | 09:00 | Amanhã 09:00 | Ativo |
| Conferência de estoque | 07:30 | 13:30 | Atenção (sem resposta) |

## Como testar se funcionou

- A página pede senha antes de mostrar qualquer dado?
- Mesmo tentando abrir direto o endereço dos dados (`/api/...`), o acesso é bloqueado sem login?
- Os textos cabem no celular sem cortar números nem exigir zoom?

## Cuidados com dados sensíveis

- Nunca exiba caminhos completos de pastas do computador, senhas, tokens, nomes de clientes ou faturamento real em links públicos.
- Se não quiser expor nada fora da rede doméstica, use o painel apenas no Wi-Fi de casa ou via VPN privada.

## Adaptações e alternativas

- **Loja ou atendimento:** troque a lista de rotinas por status de pedidos separados (em preparo, pronto, aguardando envio).
- **Sem servidor próprio:** use uma planilha na nuvem com link configurado apenas para visualização.

## Links oficiais

- Link público deste guia: https://github.com/nataliasousa791-alt/ia-na-vida-real/blob/main/006-painel-celular-somente-leitura.md
