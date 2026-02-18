# 🎵 Screen Sound

Projeto desenvolvido durante o curso **C#: Criando sua primeira aplicação**, da plataforma **Alura**.

Esta é uma aplicação de console interativa que simula um sistema de avaliação de bandas musicais, permitindo registrar bandas, avaliar com notas de 0 a 10 e calcular a média das avaliações recebidas.

---

## 📌 Sobre o projeto

O Screen Sound é uma aplicação console desenvolvida em C# que permite gerenciar um catálogo de bandas musicais e suas avaliações. O sistema oferece um menu interativo onde o usuário pode realizar diversas operações de forma intuitiva e organizada.

---

## 🎮 Funcionalidades

- ✅ Registrar novas bandas no sistema
- ✅ Listar todas as bandas cadastradas
- ✅ Avaliar bandas com notas de 0 a 10
- ✅ Calcular e exibir média de avaliações
- ✅ Menu interativo com navegação por números
- ✅ Validações robustas de entrada
- ✅ Interface visual com ASCII art

---

## 🎯 Como funciona

### Menu Principal
```
Digite 1 para registrar uma banda
Digite 2 para mostrar todas as bandas
Digite 3 para avaliar uma banda
Digite 4 para exibir a média de uma banda
Digite 5 para sair
```

### 1️⃣ Registrar Banda
- Digite o nome da banda desejada
- Sistema verifica se já existe
- Confirma registro com sucesso

### 2️⃣ Mostrar Bandas
- Exibe lista completa de bandas registradas
- Mostra todas as bandas do dicionário

### 3️⃣ Avaliar Banda
- Exibe lista de bandas disponíveis
- Solicita nome da banda
- Pede nota de 0 a 10
- Valida entrada (apenas números no intervalo)
- Registra avaliação

### 4️⃣ Exibir Média
- Mostra bandas disponíveis
- Solicita nome da banda
- Calcula e exibe média das avaliações
- Informa se banda não possui avaliações

### 5️⃣ Sair
- Encerra o programa

---

## 🛡️ Validações implementadas

### ✅ Validações do curso base

| Validação | Descrição |
|-----------|-----------|
| Banda existe | Verifica se banda está cadastrada antes de avaliar |
| Opção inválida | Trata seleção de opção inexistente no menu |

### 🚀 Validações adicionais implementadas

| Validação | Descrição | Exemplo |
|-----------|-----------|---------|
| Banda duplicada | Impede cadastro de banda já existente | "Linkin Park" já registrada → Bloqueado |
| Nota numérica | Aceita apenas números na avaliação | "abc" → "Valor inválido!" |
| Intervalo de nota | Valida notas entre 0 e 10 | Nota 15 → "Nota inválida!" |
| Banda sem avaliações | Informa quando não há notas para calcular | "ainda não possui avaliações" |

### 🎨 Melhorias de UX implementadas

- ✅ **Lista bandas antes de avaliar** - Facilita escolha do usuário
- ✅ **Lista bandas antes de consultar média** - Melhora navegação
- ✅ **Mensagens claras de erro** - Feedback específico para cada validação
- ✅ **Pausas com Thread.Sleep** - Tempo para ler mensagens

---

## 🧠 Conceitos praticados

### Estruturas de dados
- `Dictionary<string, List<int>>` - Armazenar bandas e notas
- `List<int>` - Lista de avaliações por banda
- `List<string>` - (comentado) Lista de bandas

### Manipulação de coleções
- `.Add()` - Adicionar elementos
- `.ContainsKey()` - Verificar existência
- `.Keys` - Acessar chaves do dicionário
- `.Average()` - Calcular média
- `.Count` - Contar elementos
- `foreach` - Iterar sobre coleções

### Controle de fluxo
- `switch/case` - Menu de opções
- `if/else` - Condicionais
- Funções `void` - Modularização

### Entrada e saída
- `Console.WriteLine()` - Exibir texto
- `Console.Write()` - Exibir sem quebra de linha
- `Console.ReadLine()` - Ler entrada
- `Console.ReadKey()` - Esperar tecla
- `Console.Clear()` - Limpar console

### Validações
- `int.TryParse()` - Conversão segura
- `int.Parse()` - Conversão direta
- Operadores lógicos (`&&`, `>=`, `<=`)

### Strings
- String interpolation (`$"{variavel}"`)
- Verbatim strings (`@"..."`) para ASCII art
- `.Length` - Tamanho da string
- `.PadLeft()` - Preencher à esquerda

### Outros
- `Thread.Sleep()` - Pausar execução
- Null-forgiving operator (`!`) - Garantir não-nulo
- ASCII art - Interface visual

---

## 💻 Estrutura do código
```csharp
// Variáveis globais
Dictionary<string, List<int>> bandasRegistradas

// Funções de interface
void ExibirLogo()
void ExibirOpcoesMenu()
void ExibirTituloDaOpcao()

// Funções de funcionalidade
void RegistrarBandas()
void ListarBandasRegistradas()
void AvaliarBanda()
void ExibirMediaBanda()

// Inicialização
ExibirOpcoesMenu()
```

---

## 🛠️ Tecnologias utilizadas

- **Linguagem:** C# (.NET)
- **IDE:** Visual Studio 2022
- **Tipo de projeto:** Console Application
- **Framework:** .NET 8.0 (ou superior)

---

## 📂 Estrutura do projeto
```text
📁 ScreenSound
 ├── Program.cs
 ├── ScreenSound.csproj
 └── README.md
```

---

## ▶️ Como executar

### Pré-requisitos
- Visual Studio 2022 (ou superior)
- .NET 8.0 SDK

### Passos:

1. **Clone o repositório**
```bash
git clone https://github.com/seu-usuario/screen-sound.git
```

2. **Abra no Visual Studio**
- File → Open → Project/Solution
- Selecione `ScreenSound.sln`

3. **Execute o projeto**
- Pressione `F5` ou clique em "Start"
- Ou use `Ctrl + F5` para executar sem debug

### Alternativa: Via Terminal
```bash
cd ScreenSound
dotnet run
```

---

## 📷 Exemplo de execução
```text
░██████╗░█████╗░██████╗░███████╗███████╗███╗░░██╗  ░██████╗░█████╗░██╗░░░██╗███╗░░██╗██████╗░
██╔════╝██╔══██╗██╔══██╗██╔════╝██╔════╝████╗░██║  ██╔════╝██╔══██╗██║░░░██║████╗░██║██╔══██╗
╚█████╗░██║░░╚═╝██████╔╝█████╗░░█████╗░░██╔██╗██║  ╚█████╗░██║░░██║██║░░░██║██╔██╗██║██║░░██║
░╚═══██╗██║░░██╗██╔══██╗██╔══╝░░██╔══╝░░██║╚████║  ░╚═══██╗██║░░██║██║░░░██║██║╚████║██║░░██║
██████╔╝╚█████╔╝██║░░██║███████╗███████╗██║░╚███║  ██████╔╝╚█████╔╝╚██████╔╝██║░╚███║██████╔╝
╚═════╝░░╚════╝░╚═╝░░╚═╝╚══════╝╚══════╝╚═╝░░╚══╝  ╚═════╝░░╚════╝░░╚═════╝░╚═╝░░╚══╝╚═════╝░

Boas vindas ao Screen Sound

Digite 1 para registrar uma banda
Digite 2 para mostrar todas as bandas
Digite 3 para avaliar uma banda
Digite 4 para exibir a média de uma banda
Digite 5 para sair

Digite a sua opção: 3

******************
Avaliar banda
******************

Bandas disponíveis para avaliar:
- Linkin Park
- The Beatles

Digite o nome da banda que deseja avaliar: Linkin Park
Qual a nota que a banda Linkin Park merece (0 a 10): 9

A nota 9 foi registrada com sucesso para a banda Linkin Park
```

---

## 🎓 Aprendizados do curso

### Durante as aulas
- ✅ Criação de aplicação console em C#
- ✅ Uso de Dictionary para armazenar dados
- ✅ Manipulação de listas (List)
- ✅ Estrutura switch/case para menus
- ✅ Funções void e organização de código
- ✅ Entrada e saída no console
- ✅ Iteração com foreach
- ✅ Uso de ASCII art para interface

### Melhorias implementadas além do curso
- ✅ **Validação de banda duplicada** - Impede registros repetidos
- ✅ **Validação de nota numérica** - Usa `TryParse` para segurança
- ✅ **Validação de intervalo (0-10)** - Garante notas válidas
- ✅ **Lista de bandas ao avaliar/consultar** - Melhora UX
- ✅ **Verificação de banda sem notas** - Evita erro ao calcular média vazia

---

## 🔍 Detalhes técnicos

### Dictionary vs List

**Por que Dictionary?**
```csharp
// Dictionary permite associar banda → lista de notas
Dictionary<string, List<int>> bandasRegistradas

// Acesso rápido: O(1)
bandasRegistradas["Linkin Park"] // Retorna List<int> das notas

// List seria apenas uma lista de nomes
List<string> listaBandas // Não associa com notas
```

### Validação com TryParse
```csharp
// ANTES (pode quebrar o programa)
int nota = int.Parse(Console.ReadLine()!);

// DEPOIS (seguro)
if (int.TryParse(inputNota, out int nota))
{
    // Conversão bem-sucedida
}
else
{
    // Conversão falhou - trata erro
}
```

### Null-forgiving operator
```csharp
string nome = Console.ReadLine()!;
//                              ↑
//                   Diz ao compilador:
//              "Confie em mim, não será null"
```

---

## 🚀 Possíveis melhorias futuras

- [ ] Persistência de dados (salvar em arquivo/banco)
- [ ] Remover bandas do sistema
- [ ] Editar nome de banda
- [ ] Remover avaliações específicas
- [ ] Listar todas as notas de uma banda
- [ ] Ordenar bandas por média
- [ ] Validar entrada do menu (aceitar apenas 1-5)
- [ ] Sistema de autenticação de usuários
- [ ] Interface gráfica (WPF/WinForms)
- [ ] API REST para consumo externo

---

## 📚 Curso de referência

- **C#: Criando sua primeira aplicação**
- **Plataforma:** Alura
- **Instrutor:** Guilherme Lima
- **Carga horária:** 8 horas
- **Conclusão:** [Data de conclusão]

---

## 🎨 Créditos

- **Logo ASCII Art:** Gerado em [FSSymbols](https://fsymbols.com/)
- **Fonte do logo:** Style usado - Block

---

## 👨‍💻 Autor

[<img loading="lazy" src="https://github.com/user-attachments/assets/b4f96f4b-542e-4988-9bc1-b1acf22a41a1" width=115><br><sub>Renan Dias Utida</sub>](https://github.com/renan-utida)

**Renan Dias Utida**  
Estudante de Engenharia de Software

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/renan-dias-utida-1b1228225/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/renan-utida)

---

## 📄 Licença

Este projeto foi desenvolvido exclusivamente para fins educacionais durante o curso da Alura.

---

## 📝 .gitignore
```gitignore
# Build results
[Dd]ebug/
[Rr]elease/
x64/
x86/
[Bb]in/
[Oo]bj/

# Visual Studio
.vs/
*.user
*.suo
*.userosscache
*.sln.docstates

# User-specific files
*.rsuser
*.suo
*.user
*.userosscache
*.sln.docstates

# Files built by Visual Studio
*_i.c
*_p.c
*.ilk
*.obj
*.pch
*.pdb
*.pgc
*.pgd
*.rsp
*.sbr
*.tlb
*.tli
*.tlh
*.tmp
*.log
*.vspscc
*.vssscc
.builds

# Visual Studio profiler
*.psess
*.vsp
*.vspx

# ReSharper
_ReSharper*/
*.[Rr]e[Ss]harper
*.DotSettings.user

# Windows
Thumbs.db
ehthumbs.db
Desktop.ini
```
