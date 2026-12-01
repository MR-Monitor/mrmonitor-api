# mrmonitor-api

Especificação OpenAPI da API externa do MR Monitor e a documentação gerada a partir dela com o [Redocly CLI](https://redocly.com/docs/cli/).

## Requisitos

- Node.js 20.19 ou mais novo (ou 22.12+)
- npm 10 ou mais novo

## Instalação

```bash
npm install
```

## Ver a documentação

```bash
npm run build
```

Abra `dist/index.html` no navegador. É um arquivo único, que não precisa de servidor e pode ser enviado por e-mail ou publicado como página estática. Ele carrega o visualizador (Redoc) de `cdn.redocly.com`, então precisa de internet para abrir.

## Comandos

| Comando | O que faz |
|---|---|
| `npm run lint` | Valida a especificação. Também confere se cada exemplo bate com o schema dele. Qualquer aviso conta como erro. |
| `npm run build` | Gera `dist/index.html`, a documentação navegável. |
| `npm run bundle` | Gera `dist/openapi.yaml`, a especificação num arquivo só. |
| `npm run check` | Roda `lint`, `bundle` e `build`, nessa ordem. |
| `npm run docs` | Gera a documentação e abre em `http://localhost:8080`, como o cliente vai ver. |
| `npm run mock` | Sobe uma API de teste em `http://127.0.0.1:4010` que responde às rotas com os exemplos da especificação. |

## Usar a especificação em outras ferramentas

`dist/openapi.yaml` (gerado por `npm run bundle`) pode ser importado em:

- **Postman** ou **Insomnia**: *Import* → arquivo, para ter todas as rotas prontas para testar.
- **Geradores de cliente** (por exemplo, `openapi-generator`), para gerar o cliente da API em outra linguagem.
- **API de teste** (`npm run mock`), para testar a integração com os exemplos da documentação antes da API existir. Ela exige o cabeçalho `Authorization: Bearer <qualquer valor>`, devolve sempre os exemplos (não filtra por data nem por unidade) e aceita `Prefer: example=<nome>` para escolher outro exemplo, como `AlertasAtivosVazio`.

## Estrutura

```
openapi/
  openapi.yaml          arquivo raiz: introdução da documentação, servidores, tags e índice das rotas
  paths/                uma rota por arquivo
  webhooks/             eventos enviados pelo MR Monitor
  components/
    schemas/            formato de cada objeto
    examples/           respostas completas mostradas na documentação
    parameters/         parâmetros reaproveitados entre rotas
    responses/          respostas de erro reaproveitadas
redocly.yaml            regras de validação
dist/                   arquivos gerados (fora do git)
```

## Editar a especificação

1. Ache o arquivo:
   - texto de introdução (primeiros passos, glossário, autenticação etc.): `info.description` em `openapi/openapi.yaml`;
   - uma rota: `openapi/paths/`;
   - um campo: o schema em `openapi/components/schemas/`;
   - uma resposta de exemplo: `openapi/components/examples/`.
2. Faça a mudança. Se criar um exemplo, referencie-o na rota em `examples` com `$ref`.
3. Rode `npm run check` e abra `dist/index.html` para conferir o resultado.

Cuidados que evitam os erros mais comuns:

- **YAML:** descrição de uma linha que tenha `: ` no meio precisa de aspas (`description: 'Ex.: OK'`), senão o arquivo não abre.
- **Nomes de campo** seguem os que o equipamento envia, letra por letra, inclusive grafias antigas como `aknowledged`. Não traduza nem corrija.
- **Exemplos** precisam ter só campos que existem no schema e com o tipo certo: o `lint` recusa o resto.
- Descrições são lidas pelo cliente: não cite banco de dados, coleção, tabela ou serviço interno.
