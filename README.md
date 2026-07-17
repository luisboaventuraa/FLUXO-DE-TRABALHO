# BPMN FlowGrid

Aplicação web para modelagem visual de processos de trabalho em BPMN, organizada em grade e raias.

## Executar localmente

```bash
npm install
npm run dev
```

## Gerar a versão de produção

```bash
npm run build
```

Os arquivos finais serão criados na pasta `dist`.

## Publicar no GitHub Pages

O projeto inclui um workflow em `.github/workflows/deploy-pages.yml`.

1. Crie um repositório no GitHub.
2. Envie todos os arquivos deste projeto para a raiz do repositório.
3. No GitHub, acesse **Settings > Pages**.
4. Em **Build and deployment > Source**, selecione **GitHub Actions**.
5. Faça um novo commit ou execute manualmente o workflow **Deploy to GitHub Pages**.

A configuração `base: './'` permite que os recursos funcionem corretamente em repositórios de projeto do GitHub Pages.
