# Monetiza27

Protótipo de plataforma web que ajuda criadores de canais do YouTube a seguir um plano de 27 dias rumo à monetização. O app reúne análise de canal e de nicho, geração de roteiros e títulos com IA, acompanhamento do plano e um painel de tendências.

> **Status:** projeto em desenvolvimento, com apoio de ferramentas de IA. Funcionalidades, textos de marketing e números exibidos na landing page ainda precisam de revisão. Veja as [issues abertas](../../issues).

![Demonstração do AutoPilot e do orquestrador de agentes do Monetiza27](docs/demo.gif)

*Prévia do AutoPilot, do orquestrador de 12 agentes e da tela de canais. O app ainda está em desenvolvimento; números e textos da interface podem mudar.*

## O que tem no código

- **Interface** em React + TypeScript (rotas em `src/App.tsx`): landing, login, onboarding, dashboard, canais, busca de canais, explorador de nichos, roteiros, títulos, banco de vídeos virais, acompanhamento de 30 dias (`/tracker`), ferramentas de crescimento, tendências de Shorts, calendário e página de preços.
- **Backend** em Supabase: banco Postgres com migrations em `supabase/migrations` e cerca de 120 Edge Functions (Deno) em `supabase/functions`, que chamam APIs de IA e do YouTube.
- **Pagamentos** com Stripe (checkout e retorno em `/checkout/return`).
- **Internacionalização** simples em `src/i18n`.

## Stack

React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query, React Router, Supabase (Postgres + Edge Functions), Stripe, Vitest e Playwright.

## Como rodar

Requer Node.js 18+ e npm.

```sh
git clone https://github.com/johnzerola/twentyseven-day-launchpad.git
cd twentyseven-day-launchpad
cp .env.example .env     # preencha com as chaves do SEU projeto Supabase e Stripe (modo teste)
npm install
npm run dev              # servidor em http://localhost:8080
```

Outros comandos:

```sh
npm run build            # build de produção
npm run lint             # ESLint
npm test                 # testes unitários (Vitest)
npx playwright test      # testes e2e em e2e/ (ajuste baseURL em playwright.config.ts para a porta do dev server)
```

As Edge Functions precisam de segredos de servidor (chaves de IA, YouTube, Stripe etc.). Eles **não** ficam no repositório: veja a lista de nomes em [`.env.example`](.env.example) e cadastre-os no painel do Supabase.

## Capturas de tela

Há uma demonstração animada no início deste README (`docs/demo.gif`). Capturas estáticas da landing, do dashboard e do tracker de 27 dias ainda podem ser acrescentadas.

## Contribuir

Contribuições são bem-vindas, inclusive feitas com assistentes de IA, desde que revisadas e testadas por quem envia. Leia o [CONTRIBUTING.md](CONTRIBUTING.md) e, se usar um assistente, aponte o [AGENTS.md](AGENTS.md). Para relatar vulnerabilidades, veja o [SECURITY.md](SECURITY.md).

## Licença

[MIT](LICENSE)
