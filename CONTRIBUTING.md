# Contribuir com o Monetiza27

Obrigado pelo interesse! Este é um projeto pessoal e aberto a contribuições: correções, testes, documentação e ideias são bem-vindos.

## Como começar

1. **Abra uma issue** antes de mudanças grandes, descrevendo o problema ou a proposta. Issues marcadas com `good first issue` são boas para quem está começando.
2. **Faça um fork** e crie uma branch curta (por exemplo `fix/nome-do-ajuste`). Prefira uma mudança por pull request.
3. **Prepare o ambiente:**

   ```sh
   cp .env.example .env   # use um projeto Supabase de teste e chaves do Stripe em modo teste
   npm install
   npm run dev            # http://localhost:8080
   ```

4. **Teste antes de enviar:**

   ```sh
   npm run lint
   npm test
   npm run build
   ```

5. **Abra o pull request** com um resumo do que mudou, como testar e os limites do que você validou.

## Onde ajuda mais

- **Testes:** hoje há apenas um teste de exemplo em `src/test` e um smoke e2e em `e2e/`.
- **Documentação:** variáveis de ambiente das Edge Functions, schema do banco, capturas de tela.
- **Acessibilidade e tradução:** revisão de `src/i18n` e dos componentes.
- **Revisão de conteúdo:** textos da landing que fazem afirmações sobre resultados.

## Contribuições assistidas por IA

Pull requests feitos com ChatGPT, Claude, GitHub Copilot, Cursor ou outra ferramenta de IA **são bem-vindos**, com uma condição: quem envia revisa o diff, executa os testes e responde pelo resultado. Antes de pedir uma alteração a um assistente, mostre a ele o [AGENTS.md](AGENTS.md), que traz os comandos do projeto e as regras de segurança.

Não envie código que você não entende nem trechos com licença incompatível com a deste repositório.

## Segurança

- **Nunca** inclua chaves, tokens, senhas, arquivos `.env` ou dados pessoais em commits, issues ou capturas de tela.
- Para relatar uma vulnerabilidade, siga o [SECURITY.md](SECURITY.md) em vez de abrir uma issue pública.

## Licença

Ao contribuir, você concorda que sua contribuição seja distribuída sob a licença do repositório (consulte o arquivo [LICENSE](LICENSE)).
