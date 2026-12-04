# Arquitetura do Equinox

Guia de uma página para quem chega hoje no projeto. Tudo aqui foi conferido no código; cada afirmação sobre dependências ou pontos de entrada aponta o arquivo que a comprova. Os projetos têm como alvo **`net9.0`** (todos os `.csproj`, ex.: [Equinox.UI.Web.csproj:3](../src/Equinox.UI.Web/Equinox.UI.Web.csproj#L3)), e a CI usa o SDK 9.0.x ([dotnet-core.yml:19](../.github/workflows/dotnet-core.yml#L19)).

## Projetos da solution

Pastas da solution e o projeto em cada uma: [Equinox.sln:20-40](../Equinox.sln#L20-L40) e `NestedProjects` em [Equinox.sln:92-105](../Equinox.sln#L92-L105).

- **Equinox.UI.Web** (1 - Presentation): site ASP.NET Core MVC + Razor Pages do Identity; CRUD de clientes, login e cadastro de usuários.
- **Equinox.Services.Api** (2 - Services): API REST de clientes, com login por JWT e Swagger.
- **Equinox.Application** (3 - Application): `CustomerAppService`, que converte ViewModels em comandos e lê dados para as telas ([CustomerAppService.cs](../src/Equinox.Application/Services/CustomerAppService.cs)).
- **Equinox.Domain** (4 - Domain): entidade `Customer`, comandos, validações FluentValidation, eventos e seus handlers.
- **Equinox.Domain.Core** (4 - Domain): tipos-base de eventos (`StoredEvent`, `IEventStore`); usa o pacote NetDevPack ([Equinox.Domain.Core.csproj:7](../src/Equinox.Domain.Core/Equinox.Domain.Core.csproj#L7)).
- **Equinox.Infra.Data** (5.1 - Data): EF Core: `EquinoxContext` (clientes), `EventStoreSqlContext` (event store), repositórios e migrations.
- **Equinox.Infra.CrossCutting.Bus** (5.2 - CrossCutting): `InMemoryBus`, mediador em memória que envia comandos e publica eventos ([InMemoryBus.cs](../src/Equinox.Infra.CrossCutting.Bus/InMemoryBus.cs)).
- **Equinox.Infra.CrossCutting.Identity** (5.2 - CrossCutting): configuração do ASP.NET Identity, JWT, login social, autorização por claims e `EquinoxIdentityContext`.
- **Equinox.Infra.CrossCutting.IoC** (5.2 - CrossCutting): registra todos os serviços no contêiner de DI ([NativeInjectorBootStrapper.cs](../src/Equinox.Infra.CrossCutting.IoC/NativeInjectorBootStrapper.cs)).
- **Equinox.Tests.Architecture** (6 - Tests): testes de regras de arquitetura com NetArchTest ([Equinox.Tests.Architecture.csproj:19](../tests/Equinox.Tests.Architecture/Equinox.Tests.Architecture.csproj#L19)).

## Quem depende de quem

Cada seta é um `<ProjectReference>`. O projeto de testes referencia todos os outros nove ([Equinox.Tests.Architecture.csproj:27-35](../tests/Equinox.Tests.Architecture/Equinox.Tests.Architecture.csproj#L27-L35)) e ficou fora do diagrama para não poluir.

```mermaid
graph TD
    Web[Equinox.UI.Web]
    Api[Equinox.Services.Api]
    App[Equinox.Application]
    Dom[Equinox.Domain]
    Core[Equinox.Domain.Core]
    Data[Equinox.Infra.Data]
    Bus[Equinox.Infra.CrossCutting.Bus]
    Idt[Equinox.Infra.CrossCutting.Identity]
    IoC[Equinox.Infra.CrossCutting.IoC]

    Web --> App
    Web --> Idt
    Web --> IoC
    Api --> App
    Api --> Bus
    Api --> Idt
    Api --> IoC
    App --> Dom
    App --> Data
    IoC --> App
    IoC --> Dom
    IoC --> Data
    Data --> Dom
    Data --> Idt
    Idt --> Dom
    Dom --> Core
    Dom --> Bus
    Bus --> Core
```

Onde está cada seta:

- Web: [Equinox.UI.Web.csproj:25-27](../src/Equinox.UI.Web/Equinox.UI.Web.csproj#L25-L27)
- Api: [Equinox.Services.Api.csproj:23-26](../src/Equinox.Services.Api/Equinox.Services.Api.csproj#L23-L26)
- Application: [Equinox.Application.csproj:7-8](../src/Equinox.Application/Equinox.Application.csproj#L7-L8)
- IoC: [Equinox.Infra.CrossCutting.IoC.csproj:9-11](../src/Equinox.Infra.CrossCutting.IoC/Equinox.Infra.CrossCutting.IoC.csproj#L9-L11)
- Infra.Data: [Equinox.Infra.Data.csproj:7-8](../src/Equinox.Infra.Data/Equinox.Infra.Data.csproj#L7-L8)
- Identity: [Equinox.Infra.CrossCutting.Identity.csproj:7](../src/Equinox.Infra.CrossCutting.Identity/Equinox.Infra.CrossCutting.Identity.csproj#L7)
- Domain: [Equinox.Domain.csproj:7-8](../src/Equinox.Domain/Equinox.Domain.csproj#L7-L8)
- Bus: [Equinox.Infra.CrossCutting.Bus.csproj:7](../src/Equinox.Infra.CrossCutting.Bus/Equinox.Infra.CrossCutting.Bus.csproj#L7)

Três setas fogem do DDD "de livro" e vale saber o motivo:

- **Application → Infra.Data**: `CustomerAppService` usa `IEventStoreRepository`, que está em Infra.Data ([CustomerAppService.cs:10](../src/Equinox.Application/Services/CustomerAppService.cs#L10)).
- **Infra.Data → Identity**: `SqlEventStore` grava o usuário logado via `IAspNetUser` ([SqlEventStore.cs:2](../src/Equinox.Infra.Data/EventSourcing/SqlEventStore.cs#L2), [SqlEventStore.cs:34](../src/Equinox.Infra.Data/EventSourcing/SqlEventStore.cs#L34)).
- **Domain → Bus**: a referência existe no `.csproj` ([Equinox.Domain.csproj:8](../src/Equinox.Domain/Equinox.Domain.csproj#L8)), mas nenhum `.cs` de Equinox.Domain ou Equinox.Domain.Core usa namespace de outra camada (`Equinox.Infra`, `Application`, `UI`, `Services`). Os `using` externos do domínio são só de pacotes: NetDevPack e FluentValidation. Ou seja, o domínio depende de Infra **no build**, mas não no código.

## Pontos de entrada

Os dois são apps ASP.NET Core com *top-level statements* em `Program.cs` e sobem com `dotnet run` (perfil "Self Hosted") ou IIS Express.

**Site — [src/Equinox.UI.Web/Program.cs](../src/Equinox.UI.Web/Program.cs)**

- Serviços: MVC, DbContexts, Identity "web" e DI ([Program.cs:7-10](../src/Equinox.UI.Web/Program.cs#L7-L10)).
- Pipeline: HTTPS → arquivos estáticos → roteamento → autenticação → autorização ([Program.cs:27-31](../src/Equinox.UI.Web/Program.cs#L27-L31)). Rota padrão `Home/Index` mais Razor Pages ([Program.cs:33-34](../src/Equinox.UI.Web/Program.cs#L33-L34)).
- Antes de `app.Run()`, roda `UseDbSeed()` ([Program.cs:37](../src/Equinox.UI.Web/Program.cs#L37)): em Development ou Docker aplica as migrations dos 3 contextos e cria dados de exemplo ([DbMigrationHelpers.cs:30-36](../src/Equinox.UI.Web/Configurations/DbMigrationHelpers.cs#L30-L36)).
- Banco: em Development usa SQLite (`EquinoxProject.db`); nos outros ambientes usa SQL Server ([DatabaseConfig.cs:12-28](../src/Equinox.UI.Web/Configurations/DatabaseConfig.cs#L12-L28), [appsettings.Development.json:3](../src/Equinox.UI.Web/appsettings.Development.json#L3)).
- Portas: Self Hosted em **https://localhost:61666** e **http://localhost:61093**; IIS Express em http 10262 / SSL 44314 ([launchSettings.json:6-7](../src/Equinox.UI.Web/Properties/launchSettings.json#L6-L7), [launchSettings.json:43](../src/Equinox.UI.Web/Properties/launchSettings.json#L43)).

**API — [src/Equinox.Services.Api/Program.cs](../src/Equinox.Services.Api/Program.cs)**

- Serviços: controllers, DbContexts, Identity "API" + JWT, Swagger e DI ([Program.cs:8-12](../src/Equinox.Services.Api/Program.cs#L8-L12)).
- Pipeline: HTTPS → CORS liberado para qualquer origem → autenticação → autorização ([Program.cs:17-25](../src/Equinox.Services.Api/Program.cs#L17-L25)); mapeia os controllers e também os endpoints prontos do Identity (`MapIdentityApi<IdentityUser>`) ([Program.cs:27-28](../src/Equinox.Services.Api/Program.cs#L27-L28)); Swagger em todos os ambientes ([Program.cs:30](../src/Equinox.Services.Api/Program.cs#L30)).
- Banco: SQL Server sempre, inclusive em Development ([DatabaseConfig.cs:12-16](../src/Equinox.Services.Api/Configurations/DatabaseConfig.cs#L12-L16), [appsettings.Development.json:3](../src/Equinox.Services.Api/appsettings.Development.json#L3)). A API **não** aplica migrations nem seed.
- Portas: Self Hosted em **https://localhost:5001** e **http://localhost:5000**, abrindo `/swagger`; IIS Express em http 59223 / SSL 44389 ([launchSettings.json:6-7](../src/Equinox.Services.Api/Properties/launchSettings.json#L6-L7), [launchSettings.json:37-44](../src/Equinox.Services.Api/Properties/launchSettings.json#L37-L44)).

Os dois chamam o mesmo `NativeInjectorBootStrapper.RegisterServices` ([Web DependencyInjectionConfig.cs:11](../src/Equinox.UI.Web/Configurations/DependencyInjectionConfig.cs#L11), [Api DependencyInjectionConfig.cs:11](../src/Equinox.Services.Api/Configurations/DependencyInjectionConfig.cs#L11)). Por isso, daqui para baixo, o fluxo é igual nos dois.

## Fluxo do site

Cadastro de um cliente (`POST /customer-management/register-new`):

1. **Controller**: `CustomerController.Create` exige login (`[Authorize]`) e a claim `Customers` com valor `Write` ([CustomerController.cs:9](../src/Equinox.UI.Web/Controllers/CustomerController.cs#L9), [CustomerController.cs:41-47](../src/Equinox.UI.Web/Controllers/CustomerController.cs#L41-L47)). O token antiforgery é validado globalmente ([MvcConfig.cs:19](../src/Equinox.UI.Web/Configurations/MvcConfig.cs#L19)).
2. **Application**: `CustomerAppService.Register` transforma o ViewModel em `RegisterNewCustomerCommand` e o envia pelo mediador ([CustomerAppService.cs:34-38](../src/Equinox.Application/Services/CustomerAppService.cs#L34-L38)).
3. **Bus**: `InMemoryBus.SendCommand` repassa o comando ao `IMediator` do NetDevPack ([InMemoryBus.cs:23-26](../src/Equinox.Infra.CrossCutting.Bus/InMemoryBus.cs#L23-L26)), que acha o handler registrado no IoC ([NativeInjectorBootStrapper.cs:38](../src/Equinox.Infra.CrossCutting.IoC/NativeInjectorBootStrapper.cs#L38)).
4. **Domain**: `CustomerCommandHandler` valida o comando, recusa e-mail repetido, cria o `Customer`, anexa o evento `CustomerRegisteredEvent` e chama `Commit` ([CustomerCommandHandler.cs:20-37](../src/Equinox.Domain/Commands/CustomerCommandHandler.cs#L20-L37)).
5. **Infra.Data**: `CustomerRepository.Add` põe a entidade no `EquinoxContext` ([CustomerRepository.cs:40-43](../src/Equinox.Infra.Data/Repository/CustomerRepository.cs#L40-L43)). `EquinoxContext.Commit` publica os eventos de domínio **antes** de chamar `SaveChangesAsync` na tabela `Customers` ([EquinoxContext.cs:41-56](../src/Equinox.Infra.Data/Context/EquinoxContext.cs#L41-L56)).
6. **Event store**: cada evento publicado passa por `InMemoryBus.PublishEvent`, que serializa e grava o evento na tabela `StoredEvent` pelo `EventStoreSqlContext`, com `SaveChanges` próprio ([InMemoryBus.cs:15-21](../src/Equinox.Infra.CrossCutting.Bus/InMemoryBus.cs#L15-L21), [SqlEventStore.cs:20-37](../src/Equinox.Infra.Data/EventSourcing/SqlEventStore.cs#L20-L37), [EventStoreSQLRepository.cs:25-29](../src/Equinox.Infra.Data/Repository/EventSourcing/EventStoreSQLRepository.cs#L25-L29)). Depois, `CustomerEventHandler` recebe o evento, mas hoje não faz nada ([CustomerEventHandler.cs:19-24](../src/Equinox.Domain/Events/CustomerEventHandler.cs#L19-L24)).
7. **Volta**: se o resultado traz erros, eles viram erros de `ModelState` ([BaseController.cs:10-20](../src/Equinox.UI.Web/Controllers/BaseController.cs#L10-L20)); se não, a view mostra "Customer Registered!".

## Fluxo da API

1. **Obter token**: `POST /account/enter` faz login com `SignInManager` e devolve um JWT ([AccountController.cs:55-77](../src/Equinox.Services.Api/Controllers/AccountController.cs#L55-L77)). `POST /account/new` cria o usuário e já devolve o token ([AccountController.cs:27-53](../src/Equinox.Services.Api/Controllers/AccountController.cs#L27-L53)).
2. **Conteúdo do token**: o `JwtBuilder` inclui `sub`, `email`, as **claims do usuário** gravadas no Identity e os papéis (roles) ([JwtBuilder.cs:46-73](../src/Equinox.Infra.CrossCutting.Identity/API/JwtBuilder.cs#L46-L73)). A chave, o emissor, a audiência e a validade (2 h) vêm de `AppSettings` ([appsettings.Development.json:13-19](../src/Equinox.Services.Api/appsettings.Development.json#L13-L19)).
3. **Validação**: JwtBearer é o esquema padrão e confere assinatura, emissor e audiência ([AspNetIdentityConfig.cs:79-104](../src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs#L79-L104)). O cliente envia `Authorization: Bearer {token}` ([SwaggerConfig.cs:24-32](../src/Equinox.Services.Api/Configurations/SwaggerConfig.cs#L24-L32)).
4. **Autorização**: `POST /customer` tem `[CustomAuthorize("Customers", "Write")]` ([CustomerController.cs:34-39](../src/Equinox.Services.Api/Controllers/CustomerController.cs#L34-L39)). O filtro devolve **401** sem login e **403** sem a claim ([RequerimentClaimFilter.cs:16-28](../src/Equinox.Infra.CrossCutting.Identity/Authorization/RequerimentClaimFilter.cs#L16-L28)). O valor da claim aceita lista separada por vírgula, como `"Write,Remove"` ([CustomAuthorizationValidation.cs:8-14](../src/Equinox.Infra.CrossCutting.Identity/Authorization/CustomAuthorizationValidation.cs#L8-L14)). As leituras (`GET /customer`, `GET /customer/{id}`, histórico) são anônimas.
5. **Até o banco**: o controller chama o mesmo `CustomerAppService.Register`, e daí em diante o caminho é igual aos passos 2 a 6 do site. Os erros voltam como `400 ValidationProblemDetails` em `Messages` ([ApiController.cs:12-23](../src/Equinox.Services.Api/Controllers/ApiController.cs#L12-L23)).

## Identity

- **Onde é configurado**: o registro dos serviços (stores, cookies/JWT, login social) está em [AspNetIdentityConfig.cs](../src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs). Fora dele há três outros pontos:
  - O middleware `UseAuthentication()` é ligado em cada `Program.cs` ([Web Program.cs:30](../src/Equinox.UI.Web/Program.cs#L30), [Api Program.cs:24](../src/Equinox.Services.Api/Program.cs#L24)).
  - Os endpoints prontos do Identity são mapeados só na API ([Api Program.cs:28](../src/Equinox.Services.Api/Program.cs#L28)).
  - O site tem um `IdentityHostingStartup` gerado pelo scaffolding, mas vazio ([IdentityHostingStartup.cs:6-10](../src/Equinox.UI.Web/Areas/Identity/IdentityHostingStartup.cs#L6-L10)).

  O `AspNetIdentityConfig.cs` tem duas variantes:
  - Site: `AddWebIdentityConfiguration` usa `AddIdentity` + `AddDefaultUI` (cookies) + login Facebook/Google ([AspNetIdentityConfig.cs:30-38](../src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs#L30-L38), [:69-77](../src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs#L69-L77), [:114-131](../src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs#L114-L131)); chamado em [Web Program.cs:9](../src/Equinox.UI.Web/Program.cs#L9).
  - API: `AddApiIdentityConfiguration` usa `AddIdentityApiEndpoints` + roles + JWT ([AspNetIdentityConfig.cs:20-28](../src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs#L20-L28), [:57-67](../src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs#L57-L67)); chamado em [Api Program.cs:10](../src/Equinox.Services.Api/Program.cs#L10).
- **Telas do site**: as páginas Login, Logout e Register sobrescritas ficam em `src/Equinox.UI.Web/Areas/Identity/Pages/Account/`. As outras vêm do pacote Identity.UI.
- **Onde ficam usuários e permissões**: no `EquinoxIdentityContext` ([EquinoxIdentityContext.cs:10-13](../src/Equinox.Infra.CrossCutting.Identity/Data/EquinoxIdentityContext.cs#L10-L13)), que usa a mesma `DefaultConnection` dos dados de clientes (SQLite em Development, SQL Server nos outros ambientes; [AspNetIdentityConfig.cs:40-55](../src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs#L40-L55)). As tabelas são as padrão `AspNetUsers`, `AspNetRoles`, `AspNetUserClaims` etc. ([migration 20250408033115_SQLite.cs](../src/Equinox.Infra.CrossCutting.Identity/Migrations/20250408033115_SQLite.cs)).
- **Permissões são claims**, não roles: a chave é `Customers`, e os valores são `Write` e/ou `Remove`.
  - Quem se cadastra pelo site recebe só `Customers=Write` ([Register.cshtml.cs:75](../src/Equinox.UI.Web/Areas/Identity/Pages/Account/Register.cshtml.cs#L75)).
  - O seed cria `teste@teste.com` com `Customers=Write,Remove` ([DbMigrationHelpers.cs:49-70](../src/Equinox.UI.Web/Configurations/DbMigrationHelpers.cs#L49-L70)).
  - Quem se cadastra por `POST /account/new` na API não recebe nenhuma claim ([AccountController.cs:33-40](../src/Equinox.Services.Api/Controllers/AccountController.cs#L33-L40)).

## O que eu ainda não sei

- **Senha do usuário de seed**: o seed grava só o hash ([DbMigrationHelpers.cs:58](../src/Equinox.UI.Web/Configurations/DbMigrationHelpers.cs#L58)); a senha em texto não aparece no repositório.
- **Versão do .NET**: o AGENTS.md fala em ".NET 10" ([AGENTS.md:3](../AGENTS.md#L3)), mas manda instalar `dotnet-sdk-9.0` ([AGENTS.md:27](../AGENTS.md#L27)). O README cita "ASP.NET 10 / EF Core 10" ([README.md:29-33](../README.md#L29-L33)). O código é `net9.0` com pacotes 9.0.3. A versão confirmada pelo código é a **9**; não sei se a migração para a 10 está planejada.
- **API em Development**: o Identity da API usa `UseSqlite` em Development ([AspNetIdentityConfig.cs:42-46](../src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs#L42-L46)), mas a connection string da API nesse ambiente é de SQL Server LocalDB, e os outros dois contextos usam SQL Server. Não executei a API para ver se isso falha. E como a API não roda migrations, não sei quem cria o banco dela.
- **Dois caminhos de login na API**: além de `/account/enter` (JWT próprio), `MapIdentityApi` expõe `/login`, `/register` etc., que o Swagger esconde ([SwaggerConfig.cs:50-77](../src/Equinox.Services.Api/Configurations/SwaggerConfig.cs#L50-L77)). Não confirmei se o token emitido por `/login` passa pela validação JwtBearer, nem se esse caminho é intencional.
- **Consistência entre as gravações**: o evento é salvo no `StoredEvent` com `SaveChanges` próprio, antes do `SaveChanges` do cliente. Pelo código, se a gravação do cliente falhar, o evento já estará salvo, mas não testei esse cenário. A classe-base `CommandHandler.Commit` vem do pacote NetDevPack e não está no repositório.
- **Dockerfiles desatualizados**: usam imagens .NET 6.0 e expõem 80/443 ([Web Dockerfile:3-8](../src/Equinox.UI.Web/Dockerfile#L3-L8), [Api Dockerfile:3-8](../src/Equinox.Services.Api/Dockerfile#L3-L8)), e o `COPY` do site usa um caminho diferente do da API. Não sei se ainda funcionam; não há docker-compose no repositório.
- **Código sobrando no site**: `ApplicationDbContext` e `Data/Migrations` não estão registrados no DI ([ApplicationDbContext.cs](../src/Equinox.UI.Web/Data/ApplicationDbContext.cs)); parecem sobra do scaffolding. A referência Domain → Bus também não tem uso visível.
- **[docs/Architecture.dgml](Architecture.dgml)**: não comparei esse diagrama com o estado atual dos `.csproj`.
