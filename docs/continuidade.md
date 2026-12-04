# Continuidade

Atualizado em 04/12/2026, na branch `net10`.

## Onde paramos

- **Migração para o .NET 10:** feita e commitada na branch `net10`. O resumo, os testes e as pendências estão em [migracao-net10.md](migracao-net10.md).
- **Página de erro 500:** commitada em `6cbbcfe`, na branch `estudo/sobre-dotnet10`.

## O que ficou pendente, em ordem de prioridade

1. **Prioridade máxima: a API responde 500 nos endpoints de clientes.** O banco `Equinox` não existe no LocalDB. O sintoma, a causa e os comandos para resolver estão em [melhorias.md, item #13](melhorias.md#13-a-api-responde-500-em-todos-os-endpoints-de-clientes-banco-equinox-não-existe-no-localdb).
2. **Licença do `Microsoft.Identity.Client.NativeInterop`:** é uma dependência indireta nova, com licença proprietária da Microsoft. É preciso decidir se ela fica ou se o projeto passa a referenciar o `Microsoft.Data.SqlClient` 7.1.x direto. Veja [migracao-net10.md](migracao-net10.md).
3. **Página 404:** ficou para depois e ainda mostra o texto original em inglês ("Oops! Page not found."). Falta definir o que ela deve mostrar.
4. **Itens adiados para depois da migração:** #3, #5 e #6 de [melhorias.md](melhorias.md).

## Próximo passo

Resolver o item #13. Com a API parada, rodar os três `dotnet ef database update` documentados e conferir se `GET /customer` responde 200.
