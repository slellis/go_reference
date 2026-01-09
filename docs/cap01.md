
# Tutorial

**Conceito Central:** Go foca em simplicidade e velocidade. Um programa é composto por pacotes, e a execução começa sempre pela função **main**.

## 1. Ferramentas de Linha de Comando (CLI)
Comandos essenciais para o ciclo de desenvolvimento que você usará no seu projeto **Go Reference**:

* **go mod init sigma**: Inicializa o projeto (cria o arquivo `go.mod`).
* **go run main.go**: Compila e executa em um único passo.
* **go build -o sigma**: Gera o executável final (o binário do seu compilador).
* **go fmt ./...**: `Formata todos os arquivos do projeto seguindo o padrão oficial.`
---
## 2. Estrutura Básica do Código
Todo arquivo executável deve seguir esta hierarquia obrigatória:

```go
package main        // Define o pacote como principal (executável)

import (
    "fmt"           // Pacote para formatação e saída de texto
)

func main() {       // Indica onde a execução do programa começa
    fmt.Println("Compilador Sigma") // Exibe mensagem no console
}
```

### 2.1 O conceito de "Pacote" como uma Pasta

Em Go, um pacote é uma pasta física no seu computador. Todos os arquivos .go que estiverem dentro dessa mesma pasta pertencem ao mesmo pacote.

Imagine a seguinte estrutura para o seu projeto Sigma:

```
sigma/
├── go.mod
├── main.go            (package main)
├── parser.go          (package main)
└── verificador.go     (package main)
```

Neste exemplo:

* Os arquivos main.go, parser.go e verificador.go estão na mesma pasta.
* No topo de todos eles, você escreveu package main.
* Isso significa que eles são "irmãos" inseparáveis.

O que significa a Visibilidade?

Se você declarar uma variável no nível de pacote (fora de qualquer função) no arquivo `parser.go`:

```
// Arquivo: parser.go
var VersaoDoCompilador = "1.0" 
```

Você não precisa importar o arquivo parser.go dentro do main.go. Você pode simplesmente usar a variável VersaoDoCompilador diretamente no main.go, como se ela estivesse escrita lá.

Se você quer que seu projeto gere um arquivo executável (um .exe ou um binário que você possa rodar), o arquivo que contém a função func main() deve obrigatoriamente declarar package main, não importa o nome da pasta.

* **Regra**: O compilador de Go só gera um executável se encontrar o package main.
* **A pasta**: Geralmente, deixamos o main.go na raiz do projeto ou em uma pasta chamada cmd/.

Os outros arquivos devem declarar `package sigma`?

Depende da sua organização:

 *   **Opção A (Simples)**: Se você colocar todos os arquivos na mesma pasta que o `main.go`, todos devem declarar `package main`. Eles serão partes de um único programa executável.

 *   **Opção B (Profissional)**: Se você criar uma subpasta chamada `lexer`, os arquivos dentro dela declararão `package lexer`. No seu `main.go`, você faria `import "projeto/lexer"` e usaria as funções de lá como `lexer.Tokenizar()`.

---
## 3. Entrada de Dados (Argumentos)

A forma como o Go recebe parâmetros externos via terminal (Shell):

* **os.Args**: Lista (slice) que armazena os argumentos passados.
* **os.Args[0]**: Nome do programa executável.
* **os.Args[1]**: Captura o primeiro argumento (ex: o arquivo `.sigma`).

```go
// Exemplo: percorrendo argumentos com range
for i, arg := range os.Args[1:] {
    fmt.Printf("Argumento %d: %s\n", i, arg)
}
```

## 4. O Único Loop: for

Diferente de linguagens clássicas, Go eliminou o `while`. O `for` assume todos os papéis:

* **Contador Clássico:** `for i := 0; i < 10; i++ { ... }`
* **Estilo Condicional (While):** `for condicao { ... }`
* **Loop Infinito:** `for { ... }` (saída manual com `break`).

**Nota Técnica sobre o Loop Range:**

* **Underscore (_)**: Identificador em branco. Usado para descartar o índice que não utilizaremos.
* **Slicing [1:]**: Recorta a lista a partir da posição 1 até o fim, ignorando o nome do executável (posição 0).

## 5. Saída Formatada (Pacote fmt)
O `fmt.Printf` funciona de forma similar ao "format" de linguagens clássicas, usando "verbos" (marcadores) para definir como os dados serão exibidos.

**Verbos mais comuns:**

* **%d**: Inteiro decimal.
* **%s**: String.
* **%t**: Booleano (true/false).
* **%v**: Valor "qualquer" (o Go tenta decidir a melhor forma de exibir).
* **%T**: Exibe o **Tipo** da variável (ex: int, string).
* **\n**: Pula para a próxima linha (caractere de escape).

**Exemplo:**
```go
fmt.Printf("O token %s é do tipo %T\n", "IF", 10)
```

## 6. Interação com o Sistema (Pacote os)

O pacote `os` fornece uma interface independente de plataforma para funções do sistema operacional.

### Manipulação de Arquivos

Essencial para o Sigma abrir os fontes `.sigma`:

* **os.Open(nome)**: Abre um arquivo para leitura. Retorna o arquivo e um erro (que deve ser tratado).
* **arquivo.Close()**: Fecha o arquivo, liberando recursos do sistema.

### Saídas de Erro e Sistema

* **os.Stderr**: Saída padrão de erro. É para onde você deve enviar as mensagens de erro de compilação do Sigma.
* **os.Stdout**: Saída padrão (mesmo destino do `fmt.Print`).
* **os.Exit(1)**: Encerra o programa imediatamente com um código de erro.

**Exemplo de Abertura de Arquivo:**

```go
f, err := os.Open("programa.sigma")
if err != nil {
    fmt.Fprintf(os.Stderr, "Erro ao abrir: %v\n", err)
    os.Exit(1)
}
defer f.Close() // Garante que o arquivo feche ao final da função

**Nota sobre o defer:** O comando `defer` adia a execução de uma 
função (como o Close) para o momento exato em que a função atual 
termina. É a forma mais segura de não esquecer arquivos abertos.
```

---

## 7. Regras de Ouro (Gotchas)

* **Chaves:** A chave `{` deve obrigatoriamente estar na mesma linha da declaração.
* **Variáveis não usadas:** O compilador **proíbe** variáveis ou pacotes importados que não são utilizados.
* **Ponto e vírgula:** São inseridos automaticamente pelo lexer; você não deve digitá-los no final das linhas.

Para o seu projeto Sigma, você tem dois caminhos:

**Caminho A (Tudo na mesma pasta):**

*       Pasta: `sigma/`
*       Arquivos: `main.go`, `lex.go`, sintatico.go`.
*       **Todos** declaram: `package main`.
*       Resultado: Um único executável `sigma.exe`.

**Caminho B (Organizado por pastas):**

*       Pasta raiz: `sigma/` (contém main.go como `package main`).
*       Subpasta: `sigma/lexer/` (contém arquivos como `package lexer`).
*       Resultado: O `main` importa o `lexer` para usar suas funções.

### 📝 Dicionário Rápido

* **Package:** Unidade de organização de código em Go.
* **Slice:** Uma lista de tamanho variável (como o `os.Args`).
* **Short Declaration (:=):** Cria e inicializa uma variável inferindo o tipo automaticamente.
