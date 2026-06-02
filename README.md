# 📊 Sistema de Notas v4.0

O **Sistema de Notas v4.0** é um programa desenvolvido em C++ para o ambiente de console (Terminal), projetado para auxiliar no gerenciamento, cálculo de médias e classificação de alunos. O sistema permite a entrada de notas de múltiplas disciplinas, calcula a média individual, define a situação do estudante e salva um relatório consolidado em um arquivo de texto local.

## 🚀 Funcionalidades

- **Menu Inicial Interativo:** Opção de iniciar um novo relatório ou carregar o último relatório salvo.
- **Cadastro Limitado e Seguro:** Suporta o cadastro de até 20 alunos e até 5 disciplinas, com validações de entrada para evitar dados inconsistentes.
- **Cálculo Automático de Média:** Processa as notas informadas e gera a média aritmética de cada estudante.
- **Classificação por Status:**
  - 🟢 **Aprovado:** Média maior ou igual a 7.0
  - 🟡 **Recuperação:** Média entre 5.0 e 6.9
  - 🔴 **Reprovado:** Média abaixo de 5.0
- **Estatísticas de Desempenho:** Exibe um resumo com o total de alunos aprovados, em recuperação e reprovados.
- **Persistência de Dados:** Salva automaticamente o relatório final gerado em um arquivo `relatorio.txt` para consultas futuras.
- **Suporte a Caracteres Especiais:** Configurado para exibir corretamente acentos no console do Windows (`UTF-8`).

## 📁 Estrutura do Código

O desenvolvimento do projeto foi estruturado seguindo uma lógica incremental de commits marcada no código:

1. **Commit 1 (Leitura de Alunos):** Estrutura inicial do menu e captura dos nomes dos estudantes.
2. **Commit 2 (Notas e Médias):** Implementação da matriz bidimensional para armazenar notas e cálculo das médias.
3. **Commit 3 (Classificação e Relatório):** Lógica condicional para definir o status dos alunos e exibição do resumo na tela.
4. **Commit 4 (Salvar em Arquivo):** Integração com a biblioteca `fstream` para exportar os dados para `relatorio.txt`.
5. **Commit 5 (Leitura de Arquivo):** Implementação da funcionalidade de leitura e exibição do arquivo previamente salvo.

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** C++
- **Bibliotecas Padrão:** `<iostream>`, `<string>`, `<fstream>`
- **Biblioteca de Sistema:** `<windows.h>` (para codificação de caracteres no terminal Windows)

## 🔧 Como Executar o Projeto

### Pré-requisitos

Você precisará de um compilador de C++ instalado em sua máquina (como o `g++` do GCC) ou de uma IDE como VS Code, Code::Blocks ou Visual Studio.

### Passo a Passo

1. **Clone o repositório:**

   ```bash
   git clone [https://github.com/seu-usuario/sistema-de-notas.git](https://github.com/seu-usuario/sistema-de-notas.git)
   cd sistema-de-notas
   ```

2. **Compile o código:**
   Utilizando o terminal, execute o seguinte comando:

   ```bash
   g++ -o sistema_notas main.cpp
   ```

3. **Execute o programa:**

No Windows:

```bash
sistema_notas.exe
```

No Linux/macOS (removendo a dependência de <windows.h> se necessário):

```bash
./sistema_notas
```

## 📝 Exemplo de Relatório Gerado (relatorio.txt)

Ao finalizar a inserção dos dados, o arquivo gerado seguirá o padrão abaixo:

```plaintext
=== RELATÓRIO ===
João Silva - Média:8.5 - Aprovado
Maria Souza - Média:6.2 - Recuperação
Pedro Santos - Média:4.5 - Reprovado

Resumo: 1 aprovados, 1 em recuperação, 1 reprovados.
```

## 🧑‍💻 Autor

Desenvolvido com o propósito educacional de demonstrar o uso prático de vetores, matrizes, loops de validação e manipulação de arquivos em C++.
