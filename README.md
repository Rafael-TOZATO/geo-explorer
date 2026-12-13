# Geo-Explorer

<p align="center">
  <img src="1795842889707.gif" alt="Geo-Explorer — trilhas de aprendizagem e ferramentas MCP" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-18%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js 18+">
  <img src="https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111827" alt="JavaScript">
  <img src="https://img.shields.io/badge/MCP-stdio-2563EB?style=for-the-badge" alt="MCP stdio">
  <img src="https://img.shields.io/badge/Jest-tests-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Jest">
  <img src="https://img.shields.io/badge/License-MIT-64748B?style=for-the-badge" alt="MIT">
</p>

**Geo-Explorer** é um projeto em Node.js para consulta de trilhas tecnológicas, geração de desafios práticos por nível e organização de registros demonstrativos de conclusão. As funcionalidades estão disponíveis por linha de comando e por um servidor MCP com transporte stdio.

## Funcionalidades

- **Consulta de trilhas:** recupera identificador, nome, descrição e níveis cadastrados.
- **Geração de desafios:** valida a trilha e o nível e retorna uma proposta genérica de exercício.
- **Registro demonstrativo:** formata um texto de conclusão com nome, trilha e data. Não constitui certificação oficial nem comprova aprendizagem.
- **Integração MCP:** expõe as três operações como ferramentas para clientes MCP compatíveis.

## Catálogo atual

| ID | Trilha | Descrição |
|---|---|---|
| `ibm-bob` | IBM Bob | Exploração de trilhas e conceitos de agentes de IA |
| `n8n` | N8N | Automação de fluxos de trabalho |
| `power-bi` | Power BI | Visualização de dados e inteligência de negócios |

Os três níveis disponíveis em cada trilha são **Iniciante**, **Intermediário** e **Avançado**. O catálogo é mantido em `data/trilhas.json` e não representa um currículo completo.

## Requisitos

- Node.js 18 ou superior
- npm

## Instalação e execução

```bash
git clone https://github.com/Rafael-TOZATO/geo-explorer.git
cd geo-explorer
npm install
```

Consultar uma trilha:

```bash
npm run trilha -- power-bi
```

Gerar um desafio:

```bash
npm run desafio -- power-bi Avançado
```

Gerar um registro demonstrativo:

```bash
npm run certificado -- "Nome do estudante" "Power BI"
```

Iniciar o servidor MCP:

```bash
npm run mcp
```

Executar os testes:

```bash
npm test
```

## Ferramentas MCP

| Ferramenta | Entradas | Resultado |
|---|---|---|
| `trilha` | `idTrilha` | Dados da trilha cadastrada |
| `desafio` | `idTrilha`, `nivel` | Desafio genérico validado para a trilha e o nível |
| `certificado` | `nomeUsuario`, `trilha` | Texto fictício de registro de conclusão |

O servidor utiliza `@modelcontextprotocol/sdk` e transporte stdio. A conexão depende de um cliente MCP compatível e de configuração no ambiente do usuário.

## Testes

A suíte Jest cobre os fluxos principais de consulta de trilha, validação de nível, geração de desafio e formatação de registro demonstrativo. Os testes podem ser executados com `npm test`.

## Skill para agentes de IA

Este repositório também disponibiliza a **GEO-EXPLORER — Learning Path & MCP Assistant**, uma habilidade baseada no formato `SKILL.md` para orientar agentes na criação de trilhas de estudo, desafios calibrados por nível e registros de progresso com integridade.

- Arquivo principal: [SKILL.md](SKILL.md)
- Referências: [references/](references/)

A Skill não inicia o servidor MCP automaticamente, não acessa ferramentas locais sem conexão autorizada e não transforma o registro fictício em certificação oficial.

## Estrutura

```text
geo-explorer/
├── commands/
│   ├── certificado.js
│   ├── desafio.js
│   └── trilha.js
├── data/
│   └── trilhas.json
├── mcp/
│   └── server.js
├── references/
│   ├── catalog-and-capabilities.md
│   ├── integrity-and-records.md
│   ├── learning-design.md
│   └── mcp-and-cli-operations.md
├── tests/
│   ├── certificado.test.js
│   ├── desafio.test.js
│   └── trilha.test.js
├── SKILL.md
├── index.js
└── package.json
```

## Governança e limites

- O catálogo atual contém apenas as três trilhas listadas.
- Os desafios retornados pelo código são enunciados genéricos, não avaliações automáticas.
- O registro de certificado é fictício e não possui validação externa.
- A Skill orienta o agente; não substitui o cliente MCP, a execução local ou a avaliação humana.
- Não são solicitadas credenciais, chaves de API ou conexões externas para utilizar a orientação da Skill.

## Autor

**Rafael Ornelas Tozato**  
Engenharia Química | Garantia da Qualidade | Governança 4.0

- [GitHub](https://github.com/Rafael-TOZATO)
- [Hub Profissional](https://rafael-tozato-hub.vercel.app/)
- [Agensi Creator](https://www.agensi.io/creators/rafael-ornelas-tozato)

## Licença

Este projeto é distribuído sob a licença MIT. Consulte o arquivo de licença, se disponibilizado na raiz do repositório.
