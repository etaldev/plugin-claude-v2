---
title: Legislação
when: "Antes de filtrar por norma, usar o parâmetro assunto, consultar uma tabela de anexo ou ler um anexo de norma, e na dúvida entre legislacao_buscar, legislacao_grep e legislacao_ler."
---

# Legislação

As ferramentas de legislação consultam o **perfil de acervo ativo** da conta. Por padrão, é a legislação federal de
licitações. O resultado diz de que norma veio cada dispositivo.

## `legislacao_buscar`: busca por assunto, a ferramenta padrão

Busca por significado. Serve para pergunta aberta ou temática, quando não se sabe qual artigo responde.

- **Resultados são trechos.** Servem para localizar e sintetizar. Para transcrever, leia o dispositivo inteiro com
  `legislacao_ler`.
- **Tamanho da janela.** O padrão é `top_k=10`, que basta para responder; uma janela maior não melhora a resposta
  direta. Use `top_k=20` só num levantamento exaustivo pedido pelo usuário ("todos os dispositivos sobre…"), e
  organize o resultado por grupos.
- **Filtros** (`tipo`, `ano`, `document_id`): use só quando o usuário pedir o recorte ("só nos decretos", "só de
  2022"). Se ele citar a lei na pergunta, o recorte já é automático.
- **Curadoria.** Procure nos resultados os rótulos "Nota do especialista:" e "Jurisprudência TCU (Acórdão N):" e use
  o que houver, atribuído e separado do texto da norma.
- **Tabelas de anexos.** Um resultado pode ser o cartão de uma tabela normativa (citação no formato "Tabela X do
  Anexo Y do …"). As linhas mostradas são uma amostra: não bastam para dar um valor exato (alíquota, taxa, item por
  código NCM) nem para dizer que um item não consta da tabela. A linha exata vem da `consultar_tabela` (seção
  abaixo).

## `legislacao_ler`: leitura direta de um dispositivo

Para quando a referência é conhecida, ou quando você precisa do texto inteiro para citar.

- **Formato da referência:** legível, como `Art. 75 da Lei 14.133/2021` ou `Art. 3, inciso II, IN 65/2021`.
- **Lote:** até 20 referências numa chamada. "Me mostra os arts. 6, 18 e 75" é uma chamada só, com as três.
- **Contexto:** o dispositivo pai e os irmãos vêm por padrão (`include_parent` e `include_siblings`). Desligue quando
  só o texto do dispositivo interessa.
- **Ambiguidade:** se o usuário disser só "art. 75" e o contexto não deixar claro de qual norma, pergunte. É a
  ambiguidade que vale interromper.
- **Identidade:** confira se a norma e o dispositivo devolvidos são os pedidos. Se vier outra norma ou outro
  dispositivo, não cite como resposta ao pedido.

## `legislacao_ler_anexo`: o texto de um anexo de norma

Muitas normas deixam a regra no anexo, e o artigo só remete a ele ("observado o disposto no Anexo …"). A
`legislacao_ler` lê o artigo, não o anexo.

- **Quando usar:**
  - a pergunta cita o anexo ("Anexo IV da IN 5/2017", "o modelo do anexo");
  - a pergunta cita a norma e o artigo que remete a um anexo, ou o artigo que você leu diz "conforme o Anexo …" ou
    "observado o Anexo …";
  - a busca trouxe um cartão de anexo (id terminado em `-TEXTO`, com a linha "Anexo publicado: <documento>, <anexo>"),
    ou a `legislacao_grep` achou um trecho no bloco "Anexos das normas".
- **Como:** `document_id` como a busca mostra (`IN-05-2017`) e `anexo` (`IV`, `Anexo VI-A` ou `ANEXO-VIII-A`). O anexo
  longo vem em partes: continue com `linha_inicial` e `linha_final`.
- **Citação:** cite o anexo e o item ("Anexo VIII-A da IN 5/2017, item 1"), com a citação que a leitura traz.
- **Pergunta de conceito que não cita anexo:** comece pela `legislacao_buscar`. Se o resultado trouxer um trecho ou um
  cartão de anexo, leia o anexo para citar o item.
- **Anexo revogado ou não publicado:** a leitura diz isso. Não reconstrua o texto.

## `consultar_tabela`: a linha exata de uma tabela de anexo

As normas da reforma tributária deixam boa parte das respostas em tabelas de anexo: os produtos com alíquota zero,
os bens com redução, a cesta básica, os bens de capital com suspensão, as taxas de depreciação. A busca por assunto
acha o artigo, mas raramente a linha da tabela. A `consultar_tabela` lê as tabelas publicadas sem passar pela busca
e devolve a linha exata, com a citação, a vigência e o link de evidência.

- **Quando usar**, mesmo sem código NCM ou NBS e sem número de anexo na pergunta:
  - alíquota zero, redução de alíquota, isenção, suspensão ou regime específico de um bem, produto, insumo ou
    serviço ("o produto X tem alíquota zero de IBS e CBS?");
  - cesta básica, lista de bens ou de serviços de um anexo, "consta do anexo?";
  - taxa de depreciação ou vida útil de um bem;
  - um código NCM ou NBS;
  - a busca trouxe um cartão de tabela, cujas linhas são só amostra.
- **Acervo:** as tabelas da reforma tributária (LC 214/2025, Decreto 12.955/2026 e resoluções do CGIBS) ficam no
  assunto público dela. Passe `assunto` com o código que vem em `menu` ou `situacao_conta`. Sem ele, vale o perfil
  ativo: se a resposta trouxer `tabelas_no_recorte` igual a 0, o acervo consultado não tem tabela. Repita com o
  `assunto` antes de concluir qualquer coisa.
- **Como:** pelo produto, `termo` com a palavra que o nomeia; pelo código, `chave`, que alcança o capítulo e a
  posição por prefixo. Se a palavra não achar, tente um sinônimo, a forma usada na lista oficial ou o código.
- **Ausência:** a busca por palavra não prova que o item não consta. Quem prova é o `nao_consta` da consulta por
  código, que traz as tabelas conferidas.
- **Citação e efeito:** cite o item e a tabela como vieram ("Item 2 do Anexo I da LC 214/2025"), com o link de
  evidência e a vigência. A linha diz que o item está na lista; o efeito (alíquota zero, redução de 60%) está no
  título da tabela e no artigo a que ela serve (campo `serve`). Leia esse artigo com `legislacao_ler` quando a
  resposta depender das condições dele.

## `legislacao_grep`: termo literal

Procura a string exata no **texto oficial**: siglas (ETP, PCA, TR, SRP), expressões ("dispensa eletrônica") e
referências cruzadas ("onde se cita o art. 191").

Quando o texto da norma não contém o termo, a ferramenta pode devolver dispositivos em que o termo está cadastrado
como sinônimo ou citado no resumo curado. Esses resultados vêm marcados (`match_type`) e com o motivo. **Não são
ocorrências literais**: diga isso ao usuário ("o termo não aparece no texto da norma; o dispositivo foi associado a
ele pela curadoria").

## O parâmetro `assunto`

Nas ferramentas `legislacao_buscar`, `legislacao_grep` e `consultar_tabela`, quando elas o oferecem, o parâmetro
opcional `assunto` lê só as normas de um **assunto público** (ex.: reforma tributária), no lugar do perfil ativo. Os códigos disponíveis vêm
em `menu` e `situacao_conta`. Use-o quando a pergunta for desse assunto; sem ele, vale o perfil ativo.

## Identificadores

- O resultado traz o identificador do dispositivo, como `LEI-14.133-2021#ART-075`. Use-o como veio nas consultas
  seguintes.
- O filtro `document_id` usa o identificador da norma, como `LEI-14.133-2021`. Na dúvida sobre o formato, não
  filtre: cite a norma na própria consulta.

## Exemplos

| Pedido | Chamada |
|---|---|
| "Quais são os casos de dispensa de licitação?" | `legislacao_buscar` com "casos de dispensa de licitação" |
| "Me mostra o art. 6º da Lei 14.133" | `legislacao_ler` com "Art. 6 da Lei 14.133/2021" |
| "Preciso do texto dos arts. 6, 18 e 75" | `legislacao_ler` com as três referências numa chamada |
| "Onde aparece a sigla PCA?" | `legislacao_grep` com "PCA" |
| "Fralda tem redução de IBS e CBS?" | `consultar_tabela` com `termo` "fralda" e o `assunto` da reforma tributária |
| "O que diz o Anexo IV da IN 5/2017?" | `legislacao_ler_anexo` com `document_id` "IN-05-2017" e `anexo` "IV" |
| "Qual o limite atual da dispensa por valor?" | `legislacao_ler` do art. 75 e `legislacao_buscar` pelo decreto que atualiza os valores |
| "O que dá para consultar aqui?" | `menu` |
