# CleanArch MVC — ASP.NET Core com Clean Architecture

Projeto de estudo desenvolvido com **ASP.NET Core MVC** aplicando os princípios da **Clean Architecture**, com foco em criar uma solução organizada, escalável e fácil de testar e manter.

---

## Sobre o projeto

O objetivo é demonstrar na prática como estruturar uma aplicação ASP.NET Core saindo de uma abordagem monolítica para uma solução com responsabilidades bem definidas em camadas independentes entre si. A regra de dependência é respeitada em toda a solução: as camadas internas nunca conhecem as externas.

---

## Estrutura da solução

```
CleanArch/
├── CleanArch.Domain          # Entidades, interfaces e validações de domínio
├── CleanArch.Application     # Casos de uso, DTOs e serviços de aplicação
├── CleanArch.Infra.Data      # Acesso a dados (EF Core, repositórios, migrations)
├── CleanArch.Infra.IoC       # Injeção de dependência e registro de serviços
├── CleanArch.WebUI           # Apresentação — ASP.NET Core MVC
└── CleanArch.Domain.Tests    # Testes unitários do domínio (xUnit)
```

### Responsabilidades de cada camada

| Camada | Responsabilidade |
|---|---|
| **Domain** | Entidades ricas com validação, interfaces de repositório, sem dependências externas |
| **Application** | Orquestração dos casos de uso, DTOs, mapeamentos |
| **Infra.Data** | Implementação dos repositórios com EF Core, contexto e migrations |
| **Infra.IoC** | Composição da solução via injeção de dependência |
| **WebUI** | Controllers, Views, MVC — única camada que o usuário acessa |
| **Domain.Tests** | Testes unitários das entidades e regras de domínio |

---

## Tecnologias e conceitos aplicados

- **.NET 10 / ASP.NET Core MVC**
- **Entity Framework Core** com Migrations
- **Clean Architecture** — separação de responsabilidades e regra de dependência
- **Domain-Driven Design (DDD)** — entidades ricas com validação de domínio
- **Padrão Repository** — abstração do acesso a dados
- **CQRS** — separação de comandos e consultas
- **Injeção de Dependência** nativa do ASP.NET Core
- **xUnit** — testes unitários do domínio
- Princípios **SOLID**, **DRY**, **YAGNI** e **KISS**

---

## Domínio

As entidades centrais da aplicação são **Category** e **Product**, ambas com validação de domínio encapsulada usando `DomainExceptionValidation`.

```csharp
// Exemplo — criação de produto com validação no domínio
var product = new Product("Notebook", "Notebook i7 16GB", 4500m, 10, "notebook.jpg");
```

Regras de negócio validadas no domínio:
- Nome não pode ser nulo/vazio e deve ter no mínimo 3 caracteres
- Descrição deve ter no mínimo 5 caracteres
- Preço e estoque não podem ser negativos
- Nome da imagem limitado a 100 caracteres

---

## Como executar

### Pré-requisitos

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- SQL Server (ou ajustar a connection string para outro provider)

### Passos

```bash
# Clone o repositório
git clone https://github.com/joaofreittas1/projeto-clean-arch-mvc.git
cd projeto-clean-arch-mvc
```

```bash
# Restaurar dependências
dotnet restore
```

```bash
# Aplicar migrations e criar o banco
dotnet ef database update --project CleanArch.Infra.Data --startup-project CleanArch.WebUI
```

```bash
# Rodar a aplicação
dotnet run --project CleanArch.WebUI
```

### Executar os testes

```bash
dotnet test CleanArch.Domain.Tests
```

---

## Arquitetura — diagrama de dependências

```
WebUI
  └─→ Infra.IoC
        ├─→ Application
        │     └─→ Domain
        └─→ Infra.Data
              └─→ Domain
```

A camada **Domain** não possui nenhuma dependência externa — é o núcleo da aplicação.

---

## Status do projeto

- [x] Domínio — entidades e validações
- [x] Interfaces de repositório
- [x] Testes unitários do domínio
- [ ] Camada Application (CQRS / serviços)
- [ ] Camada Infra.Data (EF Core / repositórios)
- [ ] Camada WebUI (Controllers / Views)
- [ ] Identity / autenticação

---

## Autor

**João Freittas**
