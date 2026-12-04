# Projeto Atividades Educativas — Importação no Zenly Dev

Este pacote contém a landing page estática pronta para importar no Zenly Dev, sem dependências da plataforma de origem e sem marca d'água.

## Executar localmente

```bash
npm install
npm run dev
```

O projeto usa Vite e o servidor de desenvolvimento escuta na porta 3000.

## Gerar a versão de produção

```bash
npm run build
```

A saída de produção é gerada na pasta `dist/`.

## Estrutura

- `index.html`: landing page completa, estilos e interações.
- `public/assets/`: imagens e demais assets locais.
- `package.json` e `package-lock.json`: configuração e dependências do Vite.

Os checkouts do Kit Básico, do Kit Completo e da oferta exibida no popup já estão configurados nos botões da página.
