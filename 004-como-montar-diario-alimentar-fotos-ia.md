# Como montar um diário alimentar por fotos com IA

**Status:** guia de experimento. Não substitui acompanhamento de nutricionista, médico ou outro profissional de saúde.
**Versão:** 001 · **Data:** 01/12/2026

## Para quem serve

- **Uso pessoal:** registrar refeições sem digitar cada alimento.
- **Uso em casa ou em um pequeno negócio:** por exemplo, uma marmita ou um lanche, para conferir o que foi servido.

## O que você precisa

- Um celular com câmera.
- Uma ferramenta de IA que aceite imagem na conversa. Verifique se é gratuita e quais são os limites de uso.
- Uma planilha ou um caderno para guardar os registros.

**Custos e limitações:** depende da ferramenta escolhida. Verifique preço e limites antes de começar. As estimativas da IA são aproximadas, e a foto nem sempre mostra tudo o que está no prato, como óleo ou molho escondido.

## Passo a passo

1. **Escolha o que vai registrar.** Por exemplo: almoço e jantar, durante uma semana.
2. **Crie uma planilha simples** com as colunas: data, horário, refeição, estimativa de calorias, observação.
3. **Tire a foto do prato** de cima, com boa luz, sem mostrar rosto, documento ou qualquer dado pessoal.
4. **Envie a foto** para a ferramenta de IA com o prompt abaixo.
5. **Confira a resposta.** Corrija o que a IA errou, como porção ou ingrediente que não aparece na foto.
6. **Copie o resultado** para a planilha.
7. **Ao final da semana, reveja.** Veja quais refeições se repetem e o que quer ajustar. Não tire conclusões médicas a partir de estimativas.

## Prompt copiável

```text
Você vai estimar uma refeição a partir de uma foto.

Refeição: [almoço, jantar, lanche]
Porção de referência, se souber: [ex.: prato raso, uma concha de arroz]

Olhe a foto e responda em uma tabela com estas colunas:
| Alimento | Quantidade estimada | Calorias estimadas | Observação |

Regras:
- Liste só o que aparece na foto. Não invente ingredientes.
- Se algo estiver escondido, como óleo ou molho, diga isso na observação.
- No fim, some as calorias e escreva uma frase dizendo que a estimativa é aproximada.
- Se a foto estiver ruim ou faltar informação, peça uma nova foto antes de responder.
```

## Exemplo fictício

**Entrada (exemplo fictício):** foto de um prato com arroz, feijão, frango grelhado e salada, em prato raso. Refeição: almoço.

**Saída (exemplo fictício, valores aproximados):**

| Alimento | Quantidade estimada | Calorias estimadas | Observação |
|---|---|---|---|
| Arroz | 4 colheres de servir | 160 kcal | Porção de referência: colher média |
| Feijão | 1 concha pequena | 90 kcal | Pode variar conforme o preparo |
| Frango grelhado | 1 filé médio | 180 kcal | Sem sinais de molho na foto |
| Salada | 1 xícara | 20 kcal | Sem tempero visível |

Total aproximado: 450 kcal. Estimativa aproximada, não medida.

## Como testar se funcionou

- A tabela tem só o que aparece na foto?
- O total bate com a soma das linhas?
- Você consegue corrigir uma linha sem refazer tudo?

Se a resposta vier com erros, mude a foto (mais perto, com luz melhor) ou ajuste o prompt.

## Cuidados com dados sensíveis

- Não envie fotos com rosto, documentos, cartões ou o interior da casa.
- Não cole dados de saúde pessoais, como exames, no prompt.
- Não compartilhe os registros de outras pessoas sem autorização.

## Adaptações

- **Marmita ou restaurante pequeno:** tire a foto de um prato padrão e use o mesmo prompt para padronizar as estimativas.
- **Acompanhamento pessoal:** registre o que comeu, mas guarde as dúvidas para levar ao profissional de saúde.

## Limitações e alternativas

- As estimativas variam muito com o tipo de prato, a foto e o preparo. Trate como uma referência, não como medida.
- Se a ferramenta não aceitar imagem, descreva a refeição em texto com as quantidades mais próximas possível.
- Se não quiser usar IA, mantenha só a planilha, com o nome do prato e a porção, sem calorias.
