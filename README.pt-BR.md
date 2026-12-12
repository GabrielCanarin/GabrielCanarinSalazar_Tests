# Testes E2E · Supermercado Giassi

[English](README.md) | **Português**

[![Build and Tests](https://github.com/GabrielCanarin/GabrielCanarinSalazar_Tests/actions/workflows/node.js.yml/badge.svg)](https://github.com/GabrielCanarin/GabrielCanarinSalazar_Tests/actions/workflows/node.js.yml)

Testes ponta a ponta da loja online do Giassi, rede de supermercados de Santa Catarina. Feitos com Playwright e TypeScript, seguindo o padrão Page Object Model.

## O que é testado

- Busca de produto pelo nome
- Filtros de categoria e a limpeza deles
- Abertura da página de um produto
- Cadastro para receber ofertas
- Busca pela lista de compra rápida

## Destaques

- **Page Object Model:** seletores, ações das páginas e cenários de teste ficam em camadas separadas
- **Configuração por ambiente:** as URLs vêm de um arquivo YAML, com opções para QA, HML e PRD
- **Qualidade de código:** ESLint (Airbnb) e Prettier rodam antes dos testes
- **CI:** o GitHub Actions roda a suíte a cada push e guarda o relatório HTML
- **Relatórios:** relatório HTML com trace e prints de cada etapa

## Tecnologias

TypeScript · Playwright · Node.js · GitHub Actions · ESLint · Prettier

## Como rodar

Requisito: Node.js 20 ou mais recente.

```bash
npm install
npx playwright install
npm run ci          # limpa, formata, roda o lint e executa toda a suíte
npm run show-report # abre o relatório HTML
```

Os arquivos gerados ficam em `./artifacts`. Para apagar, use `npm run clean`.

## Estrutura

```
src/
├── scenarios/      cenários de teste
└── support/
    ├── elements/   seletores de cada tela
    ├── fixtures/   configuração dos ambientes
    └── pages/      ações usadas pelos testes (Page Objects)
```

## Observações

Os testes rodam no site real, então alguns seletores podem precisar de ajuste quando a loja muda o layout.

## Créditos

Construído a partir de um template de testes E2E de Leandro Ugioni, publicado sob a licença MIT.
