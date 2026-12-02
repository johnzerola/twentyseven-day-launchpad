# Política de segurança

## Como relatar uma vulnerabilidade

Se você encontrou uma falha de segurança neste projeto, **não abra uma issue pública**. Use o relato privado do GitHub:

1. Abra a aba **Security** deste repositório.
2. Clique em **Report a vulnerability** e descreva o problema (passos para reproduzir, impacto e versão afetada).

Se essa opção não estiver disponível, envie uma mensagem para [John Sabino no LinkedIn](https://www.linkedin.com/in/john-sabino-dev/) pedindo um canal privado, sem detalhar a falha na mensagem inicial.

Costumo responder em alguns dias. Este é um projeto pessoal, sem SLA formal, mas levo os relatos a sério e dou o crédito a quem ajudou, se a pessoa quiser.

## Escopo

Código do app, Edge Functions e migrations. Falhas em serviços de terceiros (Supabase, Stripe, Google) devem ser relatadas aos respectivos fornecedores.

## Boas práticas para quem contribui

- Não faça commit de segredos (`.env`, chaves de API, tokens, certificados). Use `.env.example` com valores fictícios.
- Se achar uma credencial real exposta neste repositório, avise pelo canal acima para que ela seja revogada.
