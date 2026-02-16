
# 📘 README — Introdução ao C# (.NET Console)

## 📌 Objetivo

Este projeto tem como objetivo aprender:

* Instalação do .NET
* Criação de projeto C#
* Estrutura básica de um programa
* Compilação e execução via terminal
* Organização de pastas

---

# 🛠️ 1️⃣ Instalação do .NET SDK

## ✅ Passo 1 — Baixar

Acesse o site oficial da Microsoft e baixe:

👉 **.NET SDK (versão mais recente)**

Instale normalmente.

---

## ✅ Passo 2 — Verificar instalação

Abra o terminal (Prompt ou PowerShell) e digite:

```bash
dotnet --version
```

Se aparecer um número (ex: 10.0.103), está instalado corretamente.

---

# 📁 2️⃣ Criando a Pasta do Projeto

No terminal:

```bash
cd C:\Users\SEU_USUARIO\Documentos
```

Criar pasta para estudos:

```bash
mkdir EstudoC#
```

Entrar na pasta:

```bash
cd EstudoC#
```

---

# 🚀 3️⃣ Criando um Projeto C# Console

Dentro da pasta:

```bash
dotnet new console -n Aula1
```

Isso cria:

```
EstudoC#
   └── Aula1
         ├── Aula1.csproj
         └── Program.cs
```

---

## 📂 Entrar na pasta do projeto

```bash
cd Aula1
```

---

# ▶️ 4️⃣ Rodando o Projeto

Para executar:

```bash
dotnet run
```

Saída esperada:

```
Hello, World!
```

---

# 🧠 Estrutura do Projeto

### 📄 Program.cs

Arquivo onde fica o código principal.

### 📄 Aula1.csproj

Arquivo de configuração do projeto.

---

# 🧪 5️⃣ Código de Teste

Abra o arquivo `Program.cs` e substitua por:

```csharp
using System;

class Program
{
    static void Main(string[] args)
    {
        string nome = "Talita";
        int idade = 19;

        Console.WriteLine("Bem-vinda, " + nome);
        Console.WriteLine("Idade: " + idade);

        Console.WriteLine("Sistema iniciado com sucesso.");
        Console.ReadLine();
    }
}
```

Salvar.

Rodar novamente:

```bash
dotnet run
```

---

# 🔄 6️⃣ Comandos Úteis

## Criar novo projeto

```bash
dotnet new console -n NomeDoProjeto
```

## Entrar na pasta

```bash
cd NomeDoProjeto
```

## Rodar projeto

```bash
dotnet run
```

## Compilar apenas

```bash
dotnet build
```

## Limpar arquivos compilados

```bash
dotnet clean
```

---

# 📌 7️⃣ Boas Práticas

✔ Sempre criar projeto com `dotnet new console`
✔ Nunca tentar compilar arquivo `.cs` sozinho
✔ Organizar projetos em pastas separadas
✔ Testar sempre com `dotnet run`

---

# 🧠 O Que Você Está Aprendendo Aqui

* Como funciona um projeto .NET
* Estrutura básica de um programa C#
* Compilação e execução
* Organização profissional

---

# 🎯 Próximo Passo Sugerido

Agora que você sabe:

✔ Criar projeto
✔ Rodar código
✔ Editar código

O próximo passo é aprender:

* Variáveis
* Entrada de dados
* Condições (if / else)

---


