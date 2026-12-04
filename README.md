# Portfólio de Pedro Meerholz

Portfólio em Astro com habilidades, projetos profissionais e acadêmicos, hackathons, publicações e contato.

## Desenvolvimento local

Use Node.js 22.23.4 ou superior e npm 9.6.5 ou superior. Na raiz do projeto, execute:

```sh
npm ci
npm run dev
```

Abra o endereço exibido no terminal.

## Gerar o site

```sh
npm run build
npm exec astro preview
```

O primeiro comando gera o site estático em `dist/`. O segundo permite conferir essa versão localmente.

## Onde editar

- `src/pages/index.astro` contém a apresentação e reúne as seções do portfólio.
- `src/components/PortfolioTabs.astro` define a ordem das abas e a navegação.
- `src/components/` contém as habilidades, projetos, hackathons, publicações e informações de contato.
- `public/images/tech/` contém os ícones das tecnologias.
