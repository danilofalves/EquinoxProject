# Continuidade

Atualizado em 03/12/2026, na branch `estudo/sobre-dotnet10`.

## Onde paramos

A página de erro 500 do site (`Views/Shared/Error.cshtml`) foi traduzida e redesenhada:

- cartão "Algo deu errado";
- mensagem "Não conseguimos concluir a sua solicitação. Tente de novo em instantes.";
- "Código da requisição";
- botão azul "Voltar para a página inicial".

As páginas 403 e 404 ficaram como eram, de propósito: a mudança foi pedida só para a 500.

## O que ficou pendente

1. **Commit da página 500**: as mudanças estão prontas, mas ainda não foram commitadas. Arquivos:
   - `src/Equinox.UI.Web/Controllers/HomeController.cs`
   - `src/Equinox.UI.Web/Models/ErrorViewModel.cs`
   - `src/Equinox.UI.Web/Views/Shared/Error.cshtml`
2. **Página 404**: ficou para depois. Ainda mostra o texto original em inglês ("Oops! Page not found."). Falta definir o que se quer dela.
3. **Outros itens fora de commit** (no `git status`):
   - `AGENTS.md` removido e já no stage;
   - `CLAUDE.md`, `docs/arquitetura.md` e a pasta `.claude/` ainda não rastreados;
   - `src/Equinox.UI.Web/EquinoxProject.db` (banco SQLite de Development) não rastreado. Avaliar se ele deve ir para o `.gitignore`.

## Próximo passo

Revisar e commitar a página 500, num commit só com os três arquivos acima. Depois disso, definir o que a página 404 deve mostrar e implementar no mesmo padrão visual da 500.
