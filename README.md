# VectorGov para o Claude

Plugin do VectorGov para o Claude Code e o Cowork. Ele conecta o VectorGov e instala o **Guia das ferramentas do VectorGov**, a skill que mostra ao Claude qual ferramenta usar em cada pedido e como citar a fonte.

O que o VectorGov consulta:
- a legislação de licitações e contratações públicas (Lei 14.133/2021 e normas correlatas), na redação vigente;
- a jurisprudência do TCU sobre licitações e contratos, com as súmulas vigentes;
- os pareceres da AGU, as Orientações Normativas da AGU e os Enunciados da CGU sobre licitações e contratos;
- o catálogo oficial de compras (CATMAT/CATSER).

A leitura de um artigo, parágrafo ou inciso traz o link para o trecho destacado na norma e para o PDF original, e a busca por assunto traz o link para conferir cada dispositivo.

## Instalação

No Claude Code:

```
/plugin marketplace add etaldev/plugin-claude-v2
/plugin install vectorgov-v2@vectorgov-v2
```

Na primeira consulta, entre com a sua conta do [vectorgov.io](https://vectorgov.io).

## Atualização

```
/plugin marketplace update vectorgov-v2
/plugin update vectorgov-v2@vectorgov-v2
```

Depois de atualizar, reinicie a sessão.

## Licença

MIT. O texto está no arquivo `LICENSE`.
