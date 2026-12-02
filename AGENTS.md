# AGENTS.md — instruções para assistentes de código

Projeto: **Monetiza27** (React + TypeScript + Vite + Tailwind + Supabase + Stripe).

## Comandos

```sh
cp .env.example .env     # valores de teste do próprio desenvolvedor; nunca commitar
npm install
npm run dev              # http://localhost:8080 (porta definida em vite.config.ts)
npm run lint
npm test                 # vitest run
npm run build
npx playwright test      # e2e em e2e/ (precisa do dev server rodando; baseURL em playwright.config.ts)
```

## Estrutura

- `src/pages/` páginas e rotas (registradas em `src/App.tsx`); `src/components/`, `src/hooks/`, `src/i18n/`, `src/integrations/supabase/` (cliente e tipos gerados).
- `supabase/functions/` Edge Functions em Deno; `supabase/functions/_shared/` código comum; `supabase/migrations/` SQL.
- Variáveis `VITE_*` vão para o navegador: só chaves públicas/publicáveis. Segredos de servidor ficam nos Secrets do Supabase.

## Convenções

- Alterações pequenas e focadas; rode `npm run lint` e `npm test` antes de propor o PR.
- Não edite `src/integrations/supabase/types.ts` à mão se ele for gerado pelo Supabase.
- Texto de interface e documentação em português do Brasil.

## Regras de segurança (obrigatórias)

- **Nunca** faça commit de segredos: arquivos `.env*`, chaves de API, tokens, certificados ou dados pessoais. Use apenas `.env.example` com valores fictícios.
- Não cole chaves reais em código, README, issues, PRs ou mensagens de commit.
- Se encontrar uma credencial real no repositório, pare e avise a pessoa responsável em vez de reutilizá-la.
- Não adicione dependências nem serviços externos sem uma issue que justifique.
- Não invente funcionalidades na documentação: descreva apenas o que o código faz.
