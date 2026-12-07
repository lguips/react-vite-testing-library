# react-vite-testing-library

Projeto de estudo para praticar testes em React com Testing Library e automatizar a checagem do código com GitHub Actions.

A aplicação é pequena de propósito: ela busca uma tarefa na API pública [JSONPlaceholder](https://jsonplaceholder.typicode.com/) com axios e mostra o título na tela. O foco do projeto está no que existe em volta dela.

**Demo:** https://lguips.github.io/react-vite-testing-library/

## O que tem aqui

- **Testes** com Jest e Testing Library, com a chamada do axios simulada (mock), em `src/App.spec.tsx`.
- **Husky**, que roda testes e lint antes de cada commit.
- **GitHub Actions**: um workflow roda lint, testes e build a cada push e pull request, e outro publica no GitHub Pages quando algo entra na `main`.
- **ESLint** com as regras do TypeScript e do React Hooks.

## Stack

React 18, TypeScript, Vite, Jest, Testing Library, axios, ESLint e Husky.

## Como rodar

```bash
npm install
npm run dev
```

## Testes e qualidade

```bash
npm run test       # roda os testes
npm run test:cov   # testes com cobertura
npm run lint       # ESLint
npm run build      # checagem de tipos e build de produção
```
