# Estrutura do Programa

**Conceito Central:** Este capítulo define os nomes (identificadores), como as variáveis são criadas, 
onde elas vivem (escopo) e como acessá-las diretamente na memória (ponteiros).

## 1. Nomes e Visibilidade (O Conceito de Pacote)
Diferente de outras linguagens, o Go organiza a visibilidade por **pastas** (pacotes).

* **Visibilidade de Pacote:** Qualquer variável declarada fora de uma função (nível de pacote) é visível em **todos os arquivos .go dentro da mesma pasta**. Não é necessário importar arquivos vizinhos.
* **Exportação (Público):** Se o nome começa com **Maiúscula**, é visível para outros pacotes.
* **Privado:** Se começa com **minúscula**, é visível apenas dentro daquela pasta (pacote).
* **Estilo:** Segue o padrão `camelCase` (ex: `tabelaSimbolos`, `proximoToken`).

As 25 Palavras Reservadas (Keywords)

Estas são as palavras que o Go reserva para si. Elas **não podem** ser usadas como nomes de variáveis ou funções.

| Categoria | Palavras |
| :--- | :--- |
| **Declarações** | `package`, `import`, `func`, `var`, `const`, `type` |
| **Fluxo de Controle** | `if`, `else`, `switch`, `case`, `default`, `for`, `range`, `break`, `continue`, `fallthrough`, `goto` |
| **Tipos Compostos** | `struct`, `interface`, `map` |
| **Concorrência** | `go`, `chan`, `select` |
| **Especiais** | `return`, `defer`, `panic`, `recover` |


####   1. Declarações (As Fundações)

 * **package:** Define a qual pacote o arquivo pertence.
 * **import:** Traz código de outros pacotes para o seu arquivo.
 * **var:** Declara uma variável.
 * **const:** Declara um valor fixo que não muda.
 * **type:** Define um novo tipo (essencial para structs e interfaces).

####    2. Fluxo de Controle (A Lógica)

* **if / else:** Condicional clássica.
* **switch / case / default:** Seleção múltipla (muito mais poderosa que em C).
* **for:** O único laço de repetição da linguagem.
* **range:** Usado com o for para percorrer listas, mapas e strings.
* **break:** Sai de um loop ou switch.
* **continue:** Pula para a próxima iteração do loop.
* **allthrough:** Usado no switch para forçar a execução do próximo caso (raramente usado).
* **goto:** Salto incondicional (evite, mas existe).

####   3. Tipos Compostos

* **struct:** Define uma estrutura de dados (como um registro/record).
* **interface:** Define um conjunto de métodos que um tipo deve ter.
* **map:** Declara uma tabela de chave-valor (hash table).

####    4. Concorrência (O Poder do Go)

* **go:** Inicia uma "Goroutine" (uma tarefa leve que roda em paralelo).
* **chan:** Declara um canal para comunicação entre tarefas paralelas.
* **select:** Como um switch, mas para operações em canais paralelos.

####    5. Mecanismos Especiais

* **return:** Sai da função e, opcionalmente, devolve valores.
* **defer:** Adia a execução de algo para o final da função (ex: fechar arquivo).
* **panic:** Interrompe o programa por um erro irrecuperável.
* **recover:** Tenta recuperar o programa de um panic.

## 2. Declarações
Existem quatro formas principais de declarar entidades:

1.  **var**: Para variáveis.
2.  **const**: Para valores que nunca mudam.
3.  **type**: Para criar novos tipos (ex: `type Token string`).
4.  **func**: Para declarar funções.

## 3. Variáveis e o "Zero Value"
Se você declara uma variável e não dá um valor, o Go atribui o **Valor Zero**:
* Números: `0`
* Booleanos: `false`
* Strings: `""` (vazia)
* Ponteiros e Interfaces: `nil`

### Formas de Declaração:
* **var s string**: Declarada mas vazia.
* **var s = "oi"**: O Go descobre que é string sozinho.
* **s := "oi"**: Declaração Curta (**Apenas dentro de funções**).

## 4. Ponteiros (Pointers)
Um ponteiro é o endereço de memória de um valor. É uma ferramenta poderosa para gerenciar tabelas de símbolos.

* **& (E comercial)**: Pega o endereço de uma variável.
* **\* (Asterisco)**: Acessa o valor que está naquele endereço (desreferenciação).

```go
x := 1
p := &x         // p aponta para o endereço de x
fmt.Println(*p) // Mostra 1 (o valor de x)
*p = 2          // Muda x para 2 através do ponteiro p
```

## 5. A Função new

Você pode criar uma variável "sem nome" usando new(tipo). Ela retorna um ponteiro para um espaço de memória recém-alocado com o valor zero daquele tipo.

## 6. Atribuições e Tuplas

Go permite atribuir valores a várias variáveis de uma vez:
Go
```go
i, j = j, i     // Troca os valores de i e j (muito útil em algoritmos)
```

## 7. Escopo (Scope)

O escopo é a região do código onde um nome é válido.

    Blocos: Delimitados por chaves { }.

    Shadowing (Sombreamento): Se você declarar uma variável com o mesmo nome dentro 
    de um bloco { }, a variável de fora fica "escondida" até que o bloco termine. 
    Cuidado com isso!

---

### 📝 Dicionário Rápido

* **Package:** Unidade de organização de código em Go.
* **Lifetime (Tempo de Vida):** O período durante o qual uma variável existe na memória.

* **Heap vs Stack:** Go decide automaticamente se a variável fica na pilha (rápida) ou 
no monte (permanente), você não precisa se preocupar com isso como no C.

* **Nil:** O equivalente ao NULL de outras linguagens.



