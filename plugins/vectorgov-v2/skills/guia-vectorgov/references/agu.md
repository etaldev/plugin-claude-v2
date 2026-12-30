---
title: Pareceres e orientações da AGU
when: "Em pergunta sobre o que a AGU orienta ou já opinou (parecer, orientação normativa, enunciado da CGU) e antes de citar uma dessas fontes."
---

# Pareceres e orientações da AGU

A base traz duas fontes da Advocacia-Geral da União (AGU) sobre licitações e contratos, cada uma com ferramentas
próprias:

- **Orientações Normativas da AGU e Enunciados da Consultoria-Geral da União (CGU):** textos curtos, de aplicação
  geral, que fixam o entendimento da AGU sobre um ponto. O acervo vem das páginas oficiais da AGU.
- **Pareceres da AGU:** análises longas de um tema ou de um caso, como os pareceres referenciais. Cada parecer diz
  de onde veio (a procedência) e se o texto foi conferido com a fonte.

As duas mostram o entendimento da AGU. Elas não substituem o texto da lei nem a decisão do TCU: na resposta, a norma
vem primeiro, depois o TCU, se houver, e depois a AGU, cada fonte com o seu link.

As ferramentas da AGU não dependem do perfil de acervo da conta. Se elas não aparecem na lista de ferramentas, diga
que essa fonte ainda não está disponível para a conta e responda pela legislação, sem citar a AGU de memória.

## Qual ferramenta

| Pedido | Ferramenta |
|---|---|
| O que a AGU orienta sobre um tema ("a AGU tem orientação sobre…") | `orientacoes_agu_buscar`, a padrão para orientações |
| Termo literal ou dispositivo citado nas orientações ("art. 75", "Lei nº 14.133") | `orientacoes_agu_grep` |
| Ler uma orientação ou um enunciado pelo número e ano, ou saber se ainda vale | `orientacoes_agu_ler` |
| Achar um parecer por assunto, órgão, ano ou NUP | `pareceres_indice` |
| Um tema dentro do texto dos pareceres | `pareceres_buscar` |
| Termo literal, NUP ou artigo citado nos pareceres | `pareceres_grep` |
| A estrutura de um parecer (ementa, seções, parágrafos), ou um NUP com mais de um parecer | `pareceres_navegar` |
| Ler a ementa, parágrafos ou o anexo de um parecer já identificado | `pareceres_ler` |

O texto da pergunta vai num campo próprio: a `pareceres_buscar` recebe o texto da pergunta em `query`; as outras
ferramentas da AGU, em `q`. Trocar um pelo outro faz a chamada falhar; na `pareceres_indice`, em que o `q` é
opcional, o assunto se perde e a lista vem sem esse filtro.

"O que a AGU entende sobre…" pode pedir as duas fontes: comece pelas orientações, que são curtas e gerais, e vá aos
pareceres quando a pergunta pedir a fundamentação ou um caso.

## Orientações normativas e enunciados

- **Ids:** `ON-AGU-<número>-<ano>` e `ENUNCIADO-CGU-<número>-<ano>`. O mesmo número se repete em anos diferentes:
  identifique sempre pelo número e o ano. A `orientacoes_agu_ler` aceita o `id`, até 20 `ids` de uma vez, ou o
  `conjunto` (`on_agu` ou `enunciado_cgu`) com o `numero` e o `ano`.
- **A busca traz só vigentes.** A `orientacoes_agu_buscar` e a `orientacoes_agu_grep` cobrem só vigentes. Uma
  orientação revogada, cancelada ou com nova redação só aparece pela `orientacoes_agu_ler`, que devolve o fato da
  situação e o `link_pagina`, sem texto. A de nova redação traz o `substituida_por`: leia a nova e responda por ela.
  Diga ao usuário a situação, e não reconstrua de memória o texto que saiu do ar.
- **Id que não consta do acervo** volta só com esse fato. Diga isso, sem inventar número nem teor.
- **A lei indicada pode ser antiga.** Uma orientação editada antes da Lei 14.133/2021 pode indicar uma lei já
  revogada (como a 8.666/1993). Diga isso ao usuário, busque a regra atual na legislação e confira, pela busca, se a
  AGU editou orientação mais nova sobre o mesmo ponto.
- **Enunciados da CGU** trazem também a referência (os dispositivos de lei indicados), a fonte e a publicação. As
  notas, quando há, explicam retificações e outros fatos da publicação.
- **Cobertura:** a busca por significado devolve uma janela dos melhores; "não apareceu" não prova que não existe.
  A `orientacoes_agu_grep` traz `total` (ocorrências) e `total_orientacoes`; com `cursor`, há mais páginas.

## Pareceres

- **Procedência:** todo resultado traz o campo `procedencia` e o rótulo de fonte.
  - `pagina_oficial`: o parecer da página oficial da AGU, com o texto conferido e o `link_oficial`. É o único caso
    com link.
  - `compilacao_agu`: o parecer veio de uma compilação da AGU, sem conferência com a página oficial. Diga isso ao
    citar.
  - `registro_sem_link`: só a referência, sem texto, e só no índice (`pareceres_indice`). Não afirme o teor de um
    parecer desse tipo.
- **Situação:** vigente, substituído (com o substituto), revogado ou não informada. Diga a situação ao citar.
- **NUP com mais de um parecer:** a `pareceres_navegar` devolve `ambiguo_nup` com a lista de candidatos (órgão,
  data, espécie, procedência e título). Escolha pelo órgão e pela data que o usuário deu, ou mostre a lista e
  pergunte. Nunca escolha um ao acaso.
- **Texto:** a `pareceres_ler` só mostra o texto quando a conferência de integridade passa. Texto longo vem com
  `truncado: true` e `cursor` para continuar. Transcrição pede a leitura do trecho, não só o trecho da busca.

## Como citar

- **Orientação normativa:** pelo título, com o link da página oficial e, quando o resultado traz, o do Diário
  Oficial:

  > Orientação Normativa AGU 77/2023 — [página oficial](link_pagina) · [Diário Oficial](link_dou)

- **Enunciado da CGU:**

  > Enunciado CGU 1/2025 — [página oficial](link_pagina)

  Sem `link_dou` no resultado, cite só o `link_pagina`. Não monte link de memória.
- **Orientação que não vale mais:** a situação, como veio no fato ("consta como revogada na página oficial da AGU"),
  com o `link_pagina`.
- **Parecer:** a identificação que veio no resultado (título curto, número, órgão e ano), a situação e o rótulo de
  fonte. O link é o `link_oficial`, que só existe na procedência `pagina_oficial`; numa compilação, diga que não houve
  conferência com a página oficial.

## Exemplos

| Pedido | Chamada |
|---|---|
| "A AGU tem orientação sobre garantia contratual?" | `orientacoes_agu_buscar` com `q="garantia contratual"` |
| "Quais enunciados da CGU citam o art. 75?" | `orientacoes_agu_grep` com `q="art. 75"` e `conjunto='enunciado_cgu'` |
| "A ON 41/2014 da AGU ainda está valendo?" | `orientacoes_agu_ler` com `conjunto='on_agu'`, `numero=41` e `ano=2014`; com nova redação, leia o `substituida_por` |
| "Há parecer da AGU sobre termo aditivo?" | `pareceres_indice` com `q="termo aditivo"`; depois `pareceres_ler` no parecer escolhido |
| "Como os pareceres da AGU tratam a matriz de riscos?" | `pareceres_buscar` com `query="matriz de riscos"` |
| "Onde os pareceres citam o art. 92?" | `pareceres_grep` com `q="art. 92"` |
| "Me mostra a ementa deste parecer" (com o id de uma busca) | `pareceres_ler` com o `id` e `trecho='#ementa'` |
