# Melhorias do Equinox: triagem

Revisão do projeto inteiro feita em 04/12/2026, no branch `estudo/sobre-dotnet10`. A migração de .NET ficou fora. Os números (#) são os da revisão original e foram mantidos em todas as seções.

A coluna **Padrão** marca o que mexe em CQRS, no bus ou no Identity (ver [CLAUDE.md](../CLAUDE.md) e [arquitetura.md](arquitetura.md)).

## Resumo

| Situação | Itens |
|---|---|
| **Prioridade máxima na próxima leva** | **#13** |
| Aceitas e aplicadas | #1, #2 |
| Adiadas para depois da migração de .NET | #3, #5, #6 |
| Adiadas sem prazo | #4, #7, #8, #9 |
| Recusadas | #10, #11, #12 |

## Prioridade máxima: próxima leva de correções

Este item vem **antes de todos os outros** na próxima leva.

### #13: a API responde 500 em todos os endpoints de clientes (banco `Equinox` não existe no LocalDB)

Encontrado em 04/12/2026, na branch `net10`, ao testar a API depois da [migração para o .NET 10](migracao-net10.md).

**Sintoma.** A API sobe e o Swagger abre (https://localhost:5001/swagger), mas `GET /customer` responde **500**. No log:

```
fail: Microsoft.EntityFrameworkCore.Database.Connection[20004]
      An error occurred using the connection to database 'Equinox' on server '(localdb)\mssqllocaldb'.
System.InvalidOperationException: An exception has been raised that is likely due to a transient failure.
      Consider enabling transient error resiliency by adding 'EnableRetryOnFailure' to the 'UseSqlServer' call.
 ---> Microsoft.Data.SqlClient.SqlException (0x80131904): Cannot open database "Equinox" requested by the login. The login failed.
   at Equinox.Infra.Data.Repository.CustomerRepository.GetAll() in CustomerRepository.cs:line 32
   at Equinox.Application.Services.CustomerAppService.GetAll() in CustomerAppService.cs:line 26
   at Equinox.Services.Api.Controllers.CustomerController.Get() in CustomerController.cs:line 24
```

**Causa.** O LocalDB `(localdb)\mssqllocaldb` está rodando e aceita a conexão, mas **o banco `Equinox` não existe nele**:
- A API usa SQL Server LocalDB para clientes e event store mesmo em Development, e **não aplica migrations ao subir**. O site faz isso, mas no SQLite dele.
- Por isso o banco só existe se alguém tiver rodado `dotnet ef database update` antes.
- Não tem relação com a migração para o .NET 10: o erro é de banco inexistente ("Cannot open database"), não de conexão nem de driver.

**O que não resolve.** O `EnableRetryOnFailure` sugerido pelo EF não resolve: a falha não é passageira, então as tentativas extras falham do mesmo jeito.

**Como resolver.** Aplicar as migrations no LocalDB usando a API como projeto de inicialização, porque é ela que tem a connection string do LocalDB. **Pare a API antes**, senão o build do EF trava arquivos (MSB3027).

```bash
dotnet ef database update --context EquinoxContext         --project src/Equinox.Infra.Data                   --startup-project src/Equinox.Services.Api
dotnet ef database update --context EventStoreSqlContext   --project src/Equinox.Infra.Data                   --startup-project src/Equinox.Services.Api
dotnet ef database update --context EquinoxIdentityContext --project src/Equinox.Infra.CrossCutting.Identity --startup-project src/Equinox.Services.Api
```

**Como conferir.** Subir a API de novo (`dotnet run --project src/Equinox.Services.Api`) e chamar `GET /customer`. Deve responder 200 com uma lista vazia, porque o seed de clientes só existe no site.

**Pontos em aberto para a correção:**
- Decidir se basta documentar o passo acima (no README ou no CLAUDE.md) ou se a API deve aplicar as migrations ao subir em Development, como o site faz. A segunda opção muda código e precisa de aprovação.
- A ferramenta global `dotnet-ef` está na 9.0.4, e o runtime do EF é o 10.0.15. Ela funciona com um aviso, mas atualizar evita surpresas.

| Risco | Ganho | Padrão |
|---|---|---|
| Baixo: só cria bancos locais, sem mudar código | Alto: sem isso, nenhum endpoint de clientes da API funciona e a API não pode ser testada | — |

## Aceitas

| # | Arquivo:linha | Problema | O que fazer | Risco | Ganho | Padrão |
|---|---|---|---|---|---|---|
| 1 | [Views/Customer/Index.cshtml:118-128](../src/Equinox.UI.Web/Views/Customer/Index.cshtml#L118-L128) | **XSS armazenado.** O modal de histórico monta o HTML juntando textos e usa `.html()` com `name`, `email` e `who` do jeito que vieram. Um nome como `<img src=x onerror=...>` roda no navegador de quem abrir o histórico. | Montar as linhas com `$("<td>").text(...)` ou escapar cada valor antes de inserir. **Aplicada em 04/12/2026.** | Baixo | Alto: fecha uma falha explorável por qualquer usuário cadastrado | — |
| 2 | [CustomerHistory.cs:11,15](../src/Equinox.Application/EventSourcedNormalizers/CustomerHistory.cs#L11) | `HistoryData` é uma propriedade `static` que muda a cada requisição. Duas requisições de histórico ao mesmo tempo misturam ou perdem eventos, e a lista pode lançar exceção de coleção alterada durante a leitura. | Trocar por uma lista local passada ao `CustomerHistoryDeserializer`. **Aplicada em 04/12/2026.** | Baixo | Médio: o histórico fica correto quando há acessos simultâneos | — |

## Adiadas para depois da migração de .NET

| # | Arquivo:linha | Problema | O que fazer | Risco | Ganho | Padrão |
|---|---|---|---|---|---|---|
| 3 | [CustomerValidation.cs:25-27](../src/Equinox.Domain/Commands/Validations/CustomerValidation.cs#L25-L27) · [CustomerViewModel.cs:18-21](../src/Equinox.Application/ViewModels/CustomerViewModel.cs#L18-L21) | O e-mail não tem tamanho máximo, mas a coluna é `varchar(100)` ([CustomerMap.cs:19-22](../src/Equinox.Infra.Data/Mappings/CustomerMap.cs#L19-L22)). No SQL Server, um e-mail longo dá erro de truncamento e a página cai em 500. O nome aceita 150 caracteres na validação e 100 no banco. | Usar `MaximumLength(100)` no e-mail e no nome, e `[MaxLength(100)]` no ViewModel. | Baixo | Médio: o usuário vê um erro de validação claro em vez de um 500 | — |
| 5 | [CustomerValidation.cs:11-20](../src/Equinox.Domain/Commands/Validations/CustomerValidation.cs#L11-L20) · [CustomerCommandHandler.cs:28,50,70](../src/Equinox.Domain/Commands/CustomerCommandHandler.cs#L28) · [CustomerController.cs:50,79,104](../src/Equinox.UI.Web/Controllers/CustomerController.cs#L50) · `Views/Customer/*` | Mensagens de validação, avisos de sucesso e telas estão em inglês, o que viola a convenção do CLAUDE.md. As telas 404 e 403 já estão anotadas como pendência. | Traduzir aos poucos, começando pelas mensagens de validação e do handler. | Baixo | Médio: segue a convenção e deixa a experiência consistente | — |
| 6 | [Login.cshtml.cs:84](../src/Equinox.UI.Web/Areas/Identity/Pages/Account/Login.cshtml.cs#L84) | O login do site usa `lockoutOnFailure: false`, então dá para tentar senhas sem limite. A API já usa `true` ([AccountController.cs:61](../src/Equinox.Services.Api/Controllers/AccountController.cs#L61)). | Passar para `true`. O usuário seed tem `LockoutEnabled = false` e não é afetado. | Baixo | Alto: bloqueia ataque de força bruta à senha | Identity |

## Adiadas sem prazo

| # | Arquivo:linha | Problema | O que fazer | Risco | Ganho | Padrão |
|---|---|---|---|---|---|---|
| 4 | [ApplicationDbContext.cs:6](../src/Equinox.UI.Web/Data/ApplicationDbContext.cs#L6) · [IdentityHostingStartup.cs:8](../src/Equinox.UI.Web/Areas/Identity/IdentityHostingStartup.cs#L8) · [BaseController.cs:22-30](../src/Equinox.UI.Web/Controllers/BaseController.cs#L22-L30) · [CustomerExtensions.cs:29](../src/Equinox.Application/Extensions/CustomerExtensions.cs#L29) · [ScaffoldingReadMe.txt](../src/Equinox.UI.Web/ScaffoldingReadMe.txt) | Código morto: um contexto que nunca é registrado, um startup vazio, `AddProcessError`/`IsValidOperation` e `ToEntity` sem uso, e o leia-me gerado pelo scaffolding. | Remover esses arquivos e métodos. **Adiada em 04/12/2026:** a tentativa quebrou o build (CS0246), porque as migrations de `src/Equinox.UI.Web/Data/Migrations` (`00000000000000_CreateIdentitySchema.Designer.cs` e `ApplicationDbContextModelSnapshot.cs`) usam `ApplicationDbContext`. Para aplicar, é preciso incluir essa pasta no escopo do item. | Baixo | Baixo: menos coisa para quem chega entender | — |
| 7 | [JwtBuilder.cs:38,61,69](../src/Equinox.Infra.CrossCutting.Identity/API/JwtBuilder.cs#L38) | O código chama `.Result` em métodos assíncronos do `UserManager` (síncrono sobre assíncrono). Sob carga, isso esgota as threads do servidor. | Criar versões assíncronas (`WithEmailAsync`/`BuildTokenAsync`) e fazer `await` em `AccountController.GetFullJwt`. | Baixo-médio | Médio: o login da API aguenta mais carga | Identity |
| 8 | [Api appsettings.Staging.json:15](../src/Equinox.Services.Api/appsettings.Staging.json#L15) · [Api appsettings.Development.json:15](../src/Equinox.Services.Api/appsettings.Development.json#L15) · [AspNetIdentityConfig.cs:84-85](../src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs#L84-L85) | A chave JWT está versionada no repositório, inclusive a de Staging. Sem a seção `AppSettings`, que falta no `appsettings.json` de produção, a API sobe com `NullReferenceException` e não diz o que falta. | Ler a chave de user-secrets ou de variável de ambiente, e falhar ao subir com uma mensagem clara. Trocar a chave atual. | Médio: os deploys passam a precisar da variável | Alto: quem tem a chave consegue forjar tokens | Identity |
| 9 | [Api Program.cs:18-23](../src/Equinox.Services.Api/Program.cs#L18-L23) | O CORS aceita qualquer origem, método e header. | Ler a lista de origens permitidas do arquivo de configuração. | Médio: pode quebrar front-ends que já consomem a API | Médio: diminui a superfície de ataque da API | — |

## Recusadas

| # | Arquivo:linha | Problema | O que fazer | Risco | Ganho | Padrão |
|---|---|---|---|---|---|---|
| 10 | [CustomerCommandHandler.cs:43-57](../src/Equinox.Domain/Commands/CustomerCommandHandler.cs#L43-L57) | O `Update` monta um `Customer` novo sem conferir se ele existe. Com um Id inexistente, o `SaveChanges` lança `DbUpdateConcurrencyException`, a resposta é 500 e um evento "Updated" fica gravado mesmo assim (ver #12). O `!existingCustomer.Equals(customer)` da linha 48 sempre dá `true`, então é código morto. | Carregar o cliente com `GetById` e devolver "O cliente não existe" se não houver, como o `Remove` já faz. Tirar o `Equals`. | Médio | Médio: a resposta vira um erro de validação, sem 500 e sem evento falso | CQRS |
| 11 | [Web CustomerController.cs:14,21,108](../src/Equinox.UI.Web/Controllers/CustomerController.cs#L14) · [Api CustomerController.cs:20,27,55](../src/Equinox.Services.Api/Controllers/CustomerController.cs#L20) · [Register.cshtml.cs:75](../src/Equinox.UI.Web/Areas/Identity/Pages/Account/Register.cshtml.cs#L75) | Listagem, detalhes e histórico estão abertos sem login (`AllowAnonymous`), então qualquer um vê e-mail, data de nascimento e o e-mail de quem alterou cada cliente. Além disso, todo cadastro feito no site ganha a claim `Customers: Write`. | Exigir login para ler. Dar a claim de escrita só por uma ação de um administrador. | Médio-alto: muda o comportamento da demo, e usuário recém-cadastrado deixa de poder criar clientes | Alto: protege dados pessoais (LGPD) e permissões | Identity |
| 12 | [InMemoryBus.cs:17-18](../src/Equinox.Infra.CrossCutting.Bus/InMemoryBus.cs#L17-L18) · [EquinoxContext.cs:49-53](../src/Equinox.Infra.Data/Context/EquinoxContext.cs#L49-L53) · [EventStoreSQLRepository.cs:28](../src/Equinox.Infra.Data/Repository/EventSourcing/EventStoreSQLRepository.cs#L28) | O evento é gravado no event store com o `SaveChanges` do outro contexto **antes** de salvar o cliente, e as duas gravações não estão na mesma transação. Se a gravação do cliente falhar, o histórico mostra uma ação que não aconteceu. | Gravar os eventos depois que o cliente foi salvo, ou fazer os dois contextos usarem a mesma conexão e transação. | Alto: mexe no fluxo comando → handler → evento | Alto: o histórico passa a refletir só o que foi gravado | Bus / CQRS |

## Fora da triagem

Estes pontos apareceram na revisão, mas não entraram na lista das 12:

- **Índice único no e-mail** ([CustomerMap.cs](../src/Equinox.Infra.Data/Mappings/CustomerMap.cs)): hoje a regra de e-mail único é só conferida no handler e pode falhar se dois cadastros chegarem juntos. A correção exige uma migration, que quebra se já houver e-mails duplicados no banco.
- **Testes de unidade** dos handlers e das validações: criar um projeto de testes exige adicionar pacotes NuGet, o que precisa de autorização.
- **Página de erro**: os problemas apontados na revisão de código da página 500 não foram repetidos aqui.
