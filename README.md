# 🌍 EcoMonitor

Aplicação web desenvolvida com **Blazor Server (.NET 10)** para monitoramento de ações sustentáveis. O usuário registra atividades ecológicas e acompanha seu progresso em tempo real.

---

## Identificação

- **Nome:** Herbert Silva de Freitas
- **Curso:** Análise e Desenvolvimento de Sistemas
- **Universidade:** UNA

---

## Funcionalidades

- Registro de ações sustentáveis (reciclagem, plantio de árvores, descarte eletrônico, etc.)
- Acumulação de pontos por atividade registrada
- Barra de progresso visual por ação
- Indicação de meta atingida ao alcançar 100 pontos
- Interface responsiva e clean

---

## Heurísticas de Nielsen Aplicadas

### 1. Visibilidade do Status do Sistema
O componente `EcoStatus` exibe em tempo real o total de pontos acumulados e uma barra de progresso que avança a cada clique no botão "Registrar Atividade". O usuário sempre sabe exatamente em que ponto está sem precisar recarregar a página.

### 2. Feedback Visível e Reconhecimento de Conquista
Quando o usuário atinge 100 pontos, o card muda de cor (borda verde) e exibe a mensagem *"Parabéns! Você fez a DIFERENÇA, o Planeta AGRADECE!"*. Esse retorno imediato informa claramente que a meta foi atingida, reforçando a ação do usuário.

---

## Guia de Execução

### Pré-requisitos

- [.NET 10 SDK](https://dotnet.microsoft.com/download) instalado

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

---

## Explicação Técnica — Uso do `[Parameter]`

O componente `EcoStatus.razor` foi projetado para ser **reutilizável** através do recurso `[Parameter]` do Blazor. Em vez de criar um componente diferente para cada tipo de ação sustentável, dois parâmetros tornam o componente genérico:

```csharp
[Parameter] public string NomeAcao { get; set; } = "Ação";
[Parameter] public int PesoAcao { get; set; } = 1;
```

- **`NomeAcao`** — define o título exibido no card (ex: "Reciclagem de Plástico")
- **`PesoAcao`** — define quantos pontos cada clique adiciona ao total

Na página principal (`Home.razor`), o mesmo componente é instanciado três vezes com valores diferentes, sem duplicar nenhum código:

```razor
<EcoStatus NomeAcao="Reciclagem de Plástico" PesoAcao="1" />
<EcoStatus NomeAcao="Descarte de Eletrônicos" PesoAcao="5" />
<EcoStatus NomeAcao="Plantio de Árvores"      PesoAcao="10" />
```

Cada instância mantém seu próprio estado interno (`Total`), funcionando de forma independente. Isso demonstra o conceito de **componentização**: escrever uma vez e reutilizar quantas vezes for necessário.

---

## Tecnologias Utilizadas

- [.NET 10](https://dotnet.microsoft.com/)
- [Blazor Server](https://learn.microsoft.com/aspnet/core/blazor/)
- [Bootstrap 5](https://getbootstrap.com/)
- C#

---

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
