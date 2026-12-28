# 🏺 ARA 5874 · Curador · Mitologia das Estrelas

[![CI](https://github.com/allyxzs/ara5874/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5874/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5874/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5874/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5874/)

## Sobre
Agent local-first e trilíngue de céu noturno para **Mitologia das Estrelas** no papel de **Curador**. **Função:** Quiz educativo de mitologia celeste. Cure seleções com critérios, rankings pessoais e anotações locais.

- 🏺 Quiz educativo de mitologia celeste
- 🏺 Mitologia das Estrelas: classifique favoritos com seus próprios critérios
- 🏺 Deixe os olhos se adaptarem ao escuro por 20 minutos
- 🏺 Confira antes data, lugar, fase da Lua e condições do céu

## Print
![ARA 5874 screenshot](docs/screenshot.png)

## Demonstração
![ARA 5874 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador.

## Privacidade, segurança e limites
Tudo roda localmente: os dados ficam no seu navegador (localStorage), sem contas e sem rastreamento. Segurança do céu: nunca olhe direto para o Sol; observação solar apenas com filtro solar certificado. Ferramenta educativa, sem substituir previsões oficiais nem orientação de observatórios.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara5874.cr` with specs in `spec/ara5874_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
