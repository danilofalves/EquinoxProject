# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Comandos

Rodar a partir da raiz (`Equinox.sln`):

```bash
dotnet build -c Release
dotnet test                                   # só testes de arquitetura (NetArchTest)
dotnet test --filter "FullyQualifiedName~NomeDoTeste"
```

**Site (MVC):** sempre em segundo plano com `dotnet watch` (Bash com `run_in_background`), e acompanhar a saída com Monitor até aparecer `Now listening on`:

```bash
DOTNET_WATCH_SUPPRESS_LAUNCH_BROWSER=1 dotnet watch --project src/Equinox.UI.Web run
```

Usa o perfil "Self Hosted" (Development): https://localhost:61666. Em Development usa SQLite (`src/Equinox.UI.Web/EquinoxProject.db`) e, ao subir, aplica as migrations e cria o usuário `teste@teste.com` (claims `Customers: Write,Remove`).

**API:** `dotnet run --project src/Equinox.Services.Api` → https://localhost:5001/swagger. Clientes e event store usam SQL Server LocalDB (`(localdb)\mssqllocaldb`) mesmo em Development, e a API não aplica migrations.

**Migrations:** três contextos. `EquinoxContext` e `EventStoreSqlContext` ficam em `Infra.Data`, e `EquinoxIdentityContext` em `Infra.CrossCutting.Identity`. Use `--startup-project src/Equinox.UI.Web`:

```bash
dotnet ef migrations add <Nome> --context EquinoxContext --project src/Equinox.Infra.Data --startup-project src/Equinox.UI.Web
```

## Convenções

- Textos da interface (views, mensagens, validações exibidas ao usuário) sempre em português.
- Projetos em `net10.0` (CI usa SDK 10.0.x). Não mudar `TargetFramework` sem pedido explícito. A migração do 9 para o 10 está em `docs/migracao-net10.md`.
- Mapeamento ViewModel ↔ Command é manual (`Application/Extensions`). Não usar AutoMapper nem MediatR, que foram removidos de propósito.
- Handlers de comando e evento são registrados um a um em `NativeInjectorBootStrapper.cs`. Como não há varredura de assembly, um handler que não for registrado nunca é chamado.
- Classes base (`Command`, `Event`, `Entity`, `CommandHandler`) vêm do pacote NetDevPack, não deste repositório.

## Antes de alterar

- Não adicionar pacotes NuGet sem autorização explícita.
- Não fazer commits sem pedido explícito.
- Rodar `dotnet build` e `dotnet test`. Os testes de arquitetura quebram se `Domain` ou `Domain.Core` referenciarem outro projeto `Equinox.*`, se `UI.Web` usar `Infra.Data` fora de `Configurations`, se uma classe `Base*` não for abstrata ou se uma interface não começar com `I`.
- Para mudanças no site, subir com `dotnet watch` (acima) e conferir a página.
- Com o site rodando em segundo plano, não rodar `dotnet build` nem `dotnet run` do site: o `dotnet watch` já compila, e um build concorrente trava arquivos (erro MSB3027).

## Arquitetura

DDD + CQRS + event sourcing em torno do agregado `Customer`. Consulte `docs/arquitetura.md` antes de criar projetos, mover classes entre camadas, mexer em referências entre projetos ou alterar o fluxo comando → handler → evento.
