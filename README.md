<div align="center">

# Roberto Miranda

### Desenvolvedor Fullstack · React · Next.js · TypeScript · Node.js

Construo sistemas web com IA e automação, do levantamento de requisitos ao deploy.

Recife, PE, Brasil

<a href="https://portifoliorbt.vercel.app"><img alt="Portfólio" src="https://img.shields.io/badge/PORTFÓLIO-111827?style=for-the-badge&logo=vercel&logoColor=white" /></a>
<a href="https://www.linkedin.com/in/roberto-gabriel-ara%C3%BAjo-miranda/"><img alt="LinkedIn" src="https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:rbtgabriel04@gmail.com"><img alt="E-mail" src="https://img.shields.io/badge/E--MAIL-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>

</div>

## Sobre mim

Sou formado em Ciência da Computação e tenho sistemas em produção no setor público e no varejo: uma plataforma de due diligence com IA, um painel de transparência pública e um app de inventário por RFID.

Fui o único desenvolvedor da plataforma e do painel. No app, tratei direto com o cliente, dos requisitos à entrega.

## Projetos em destaque

### Diligência 360

Plataforma fullstack de due diligence de fornecedores, usada na Administração de Suape. Consulta 15 fontes públicas a partir do CNPJ e reduziu o tempo até a nota técnica de 15 a 20 minutos para menos de 5.

- API com 46 endpoints, autenticação, limite de requisições e trilha de auditoria
- Retentativas e controle de tempo para APIs públicas instáveis. Quando uma fonte falha, o relatório declara cobertura parcial
- Achados de IA sem citação às evidências são descartados, com troca automática entre 4 provedores de LLM
- CI com lint, typecheck, testes e build

`React` `TypeScript` `Node.js` `Express` `Firebase Auth` `Docker` `GitHub Actions` `LLMs`

[Tela de acesso](https://diligencia-suape.vercel.app) · sistema interno, com código privado

### Inventário RFID para o Novo Atacarejo

App Android em produção, feito como freelance para a Smartracker Tecnologias. Reduziu o inventário de 3 dias para menos de 1.

- Classifica cada etiqueta em tempo real: no lugar, setor errado, loja errada ou não cadastrada
- Importa planilhas do sistema legado, mesmo com formatos diferentes e registros quebrados
- Gera relatório de auditoria por loja e tem controle de acesso com 3 perfis

`Java` `Android` `SDK RFID UHF` `SQLite`

[Ver código](https://github.com/rbtzinn/RFID-NovoAtacarejo)

### Painel de Contratações Artísticas da EMPETUR

Painel público de transparência com mapa dos 185 municípios de Pernambuco, filtros sincronizados e exportação em CSV, Excel e PDF.

- Extrai artista, município e data do texto livre do e-Fisco, com validação pela lista oficial de municípios
- VLibras, alto contraste e versão em inglês

`React` `Vite` `JavaScript` `Tailwind CSS` `Tremor` `D3-geo`

[Abrir painel](https://empetur-painel.vercel.app) · [Ver código](https://github.com/rbtzinn/EMPETUR_PAINEL)

## Outros projetos

| Projeto | O que é | Stack |
| --- | --- | --- |
| [Escola+](https://github.com/rbtzinn/escola-mais-landing) | Landing e demonstração de uma plataforma de gestão escolar, com testes automatizados | Next.js, TypeScript, Vitest |
| [Respeitável Público](https://github.com/rbtzinn/jogo-coop) | Jogo cooperativo online com servidor de salas próprio | Godot, Node.js, WebSocket, Docker |
| [DevTasks](https://github.com/rbtzinn/devops-devtasks) | Projeto acadêmico de DevOps, com API, banco e pipeline de deploy | Node.js, PostgreSQL, Docker, AWS EC2 |
| [Rolê de Bike](https://roledebike.vercel.app/) | Site publicado, voltado ao público do ciclismo | Web, mobile-first |

## Tecnologias

**Frontend:** React, Next.js, TypeScript, JavaScript, Tailwind CSS, Vite, TanStack Query, Zustand

**Backend e dados:** Node.js, Express, APIs REST, WebSocket, PostgreSQL, SQLite, Firebase

**IA e automação:** integração com LLMs (Groq, Gemini, OpenRouter), Google Apps Script, Google Sheets API

**Mobile:** Java e Kotlin (Android), Flutter

**Testes e entrega:** Vitest, Docker, GitHub Actions, Vercel

## Formação

- Bacharelado em Ciência da Computação, UNINASSAU (2022 a 2025)
- Engenharia Front-end, EBAC (2023 a 2025)
