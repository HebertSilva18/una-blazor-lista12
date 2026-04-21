# 🌍 EcoMonitor

Aplicação web desenvolvida com **Blazor Server (.NET 10)** para monitoramento de ações sustentáveis. O usuário registra atividades ecológicas e acompanha seu progresso em tempo real.

## Funcionalidades

- Registro de ações sustentáveis (reciclagem, plantio de árvores, descarte eletrônico, etc.)
- Acumulação de pontos por atividade registrada
- Barra de progresso visual por ação
- Indicação de meta atingida ao alcançar 100 pontos
- Interface responsiva e clean

## Tecnologias Utilizadas

- [.NET 10](https://dotnet.microsoft.com/)
- [Blazor Server](https://learn.microsoft.com/aspnet/core/blazor/)
- [Bootstrap 5](https://getbootstrap.com/)
- C#

## Como Executar

### Pré-requisitos

- [.NET 10 SDK](https://dotnet.microsoft.com/download)

### Passos

```bash
# Clone o repositório
git clone https://github.com/HebertSilva18/una-blazor-lista12.git

# Entre na pasta do projeto
cd una-blazor-lista12

# Execute a aplicação
dotnet run
```

Acesse no navegador: `https://localhost:5001`

## Estrutura do Projeto

```
EcoMonitor/
├── Components/
│   ├── Layout/          # Layout principal, menu lateral e modal de reconexão
│   ├── Pages/           # Páginas da aplicação (Home, Counter, Weather)
│   ├── EcoStatus.razor  # Componente de card de ação sustentável
│   └── App.razor        # Componente raiz
├── wwwroot/
│   └── app.css          # Estilos globais
├── Program.cs           # Configuração e inicialização da aplicação
└── EcoMonitor.csproj    # Arquivo de projeto .NET
```

## Autor

Hebert Silva — Universidade UNA
