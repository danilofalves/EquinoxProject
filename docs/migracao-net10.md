# Migração do Equinox de .NET 9 para .NET 10

A migração mudou só a versão do .NET: nenhuma biblioteca foi trocada e nada foi melhorado. O trabalho está na branch `net10`, criada a partir de `estudo/sobre-dotnet10` em 2026-12-04, e foi feito com o SDK 10.0.303.

A referência foi a documentação oficial da Microsoft:
- [Migrar do 9 para o 10](https://learn.microsoft.com/aspnet/core/migration/90-to-100)
- [Mudanças incompatíveis do .NET 10](https://learn.microsoft.com/dotnet/core/compatibility/10.0)
- [Mudanças incompatíveis do ASP.NET Core 10](https://learn.microsoft.com/aspnet/core/breaking-changes/10/overview)
- [Mudanças incompatíveis do EF Core 10](https://learn.microsoft.com/ef/core/what-is-new/ef-core-10.0/breaking-changes)

## Regras combinadas
- Só pacotes da Microsoft mudam de versão. Pacotes de terceiros ficam na versão atual.
- Antes de subir um pacote, conferir a licença dele. Se tiver mudado, perguntar antes.
- Se algo de terceiro não compilar, parar e perguntar. Não trocar a versão por conta própria.

## O que mudou
| Onde | Mudança |
|---|---|
| Os 9 `.csproj` (`src/*`, `tests/Equinox.Tests.Architecture`) | `net9.0` → `net10.0` |
| `Microsoft.AspNetCore.*` e `Microsoft.EntityFrameworkCore.*` | `9.0.3` → `10.0.15` |
| `System.Formats.Asn1`, `System.Security.Cryptography.Pkcs` e `.Xml` (Infra.Data) | `9.0.3` → `10.0.15` |
| `Microsoft.VisualStudio.Web.CodeGeneration.Design` (UI.Web) | `9.0.0` → `10.0.3` |
| `Azure.Identity` (Infra.Data e Identity) | `1.13.2` → `1.17.1` (veja abaixo) |
| `.github/workflows/dotnet-core.yml` | `dotnet-version: 9.0.x` → `10.0.x` |
| `src/Equinox.Services.Api/Properties/launchSettings.json` | `"dotnetRunMessages": "true"` → `true` (veja abaixo) |
| `CLAUDE.md` e `docs/arquitetura.md` | A versão citada passou para `net10.0` |

**Licenças:** todos os pacotes atualizados continuam MIT. A conferência foi feita no `.nuspec` de cada versão no nuget.org.

**Azure.Identity:** o EF Core SqlServer 10.0.15 depende do `Microsoft.Data.SqlClient` 6.1.7, que exige `Azure.Identity >= 1.17.1`. Com a versão 1.13.2 fixada, o restore falhava com NU1605 (downgrade de pacote). O usuário autorizou subir só até o mínimo exigido, a 1.17.1, que também é MIT.

## Mudanças incompatíveis avaliadas
- **Login por cookie em endpoints `[ApiController]`:** agora retorna 401/403 em vez de redirecionar. A API usa JWT, e as páginas MVC continuam redirecionando para o login (conferido).
- **Diagnóstico do `IExceptionHandler`:** o projeto não usa `IExceptionHandler`, só `UseExceptionHandler("/error/500")`. Não há impacto.
- **EF Core 10 no SQL Server:** o `Contains()` agora gera vários parâmetros e os nomes dos parâmetros mudaram. Não há impacto funcional. O tipo `json` só é usado com compatibilidade 170 ou `UseAzureSql`, que o projeto não usa.
- **Microsoft.Data.Sqlite 10:** mudou o tratamento de fuso em `DateTime`/`DateTimeOffset`. Uma tentativa de login no SQLite funcionou normalmente.
- **Migrations:** `dotnet ef migrations has-pending-model-changes` não encontrou mudanças em `EquinoxContext`, `EventStoreSqlContext` nem `EquinoxIdentityContext`.
- **APIs obsoletas** (WebHostBuilder, IActionContextAccessor, WithOpenApi, KnownNetworks, `AddRazorRuntimeCompilation`): o código não usa nenhuma. O build não gerou nenhum aviso de obsolescência (ASPDEPR).

## Verificação
- `dotnet build -c Release`: 0 erros. Os avisos estão listados abaixo.
- `dotnet test`: 7 de 7 testes de arquitetura passaram.
- Site com `dotnet watch`, em https://localhost:61666:
  - home, `/sobre` e a lista de clientes respondem 200;
  - `/nao-existe` responde 404;
  - `register-new` sem login redireciona para o login;
  - login com senha errada mostra a mensagem de erro.
- API com `dotnet run` (Development), em https://localhost:5001:
  - `/swagger` e `/swagger/v1/swagger.json` respondem 200;
  - `GET /customer` responde 500 porque o banco `Equinox` não existe no LocalDB desta máquina ("Cannot open database"). A API não aplica migrations, então isso é um problema do ambiente e não da migração. A conexão com o SqlClient 6.1.7 funcionou.
- Não foi possível testar o login real nem o CRUD de clientes no site: a senha de `teste@teste.com` não está documentada, porque o seed grava só o hash.

## Correção necessária: `launchSettings.json` da API
O perfil "Self Hosted" tinha `"dotnetRunMessages": "true"` (string) desde a migração para o .NET 5. O SDK 10 não aceita mais esse valor como string: ignora o perfil inteiro e sobe a API em Production. Sem a seção `AppSettings`, a API caía com `NullReferenceException` em `AspNetIdentityConfig.AddJwtSupport`. O valor foi trocado para o booleano `true`.

## Avisos do build (registrados, não corrigidos)
- `NU1510`: `System.ComponentModel` e `System.Security.Claims` (Domain) e `System.Formats.Asn1` (Infra.Data) não são podados e provavelmente são desnecessários no net10.
- `NU1901`: `NuGet.Packaging`/`NuGet.Protocol` 6.12.1, dependências transitivas da ferramenta de scaffolding, têm uma vulnerabilidade de gravidade baixa (GHSA-g4vj-cjjj-v7hg).
- A ferramenta global `dotnet-ef` está na 9.0.4, e o runtime do EF é o 10.0.15. Ela funciona, mas avisa que está desatualizada.

## Pendências (fora do escopo da migração)
- **Prioridade máxima:** a API responde 500 nos endpoints de clientes porque o banco `Equinox` não existe no LocalDB. O problema e a solução estão em [melhorias.md, item #13](melhorias.md#13-a-api-responde-500-em-todos-os-endpoints-de-clientes-banco-equinox-não-existe-no-localdb).
- A dependência indireta `Microsoft.Identity.Client.NativeInterop` 0.20.6 entrou com o `Microsoft.Data.SqlClient` 6.1.7. Ela tem licença proprietária da Microsoft: é gratuita, mas não é open source. É preciso decidir se ela fica ou se o projeto passa a referenciar o `Microsoft.Data.SqlClient` 7.1.x direto, o que exige adicionar um pacote.
- Os Dockerfiles do site e da API ainda usam as imagens `aspnet:6.0` e `sdk:6.0`. O usuário decidiu não mexer neles agora.
- O pacote `Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation` está obsoleto no .NET 10 (ASPDEPR003). A versão subiu, mas o pacote não foi removido.
- Os pacotes de terceiros ficaram nas versões antigas (NetDevPack 8.0.2, FluentValidation 11.11.0, Swashbuckle 8.1.0, xunit 2.9.3 etc.).
- A CI usa `actions/checkout@v2` e `actions/setup-dotnet@v1`, que são versões antigas.
- Os avisos NU1510 e NU1901 listados acima.
