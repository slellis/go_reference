
# Tipos de Dados Básicos

**Conceito Central:** Go é uma linguagem de tipagem estática e rigorosa. Ela divide os tipos básicos em quatro categorias: números, strings, booleanos e constantes. Diferente de linguagens mais antigas, Go não faz conversões automáticas (coerção) de tipos.

## 1. Números Inteiros
Go oferece tipos com tamanhos específicos para garantir portabilidade entre sistemas.

* **int / uint:** Tamanho depende da arquitetura do seu processador (32 ou 64 bits). É o tipo padrão para contadores e índices.
* **int8, int16, int32, int64:** Inteiros com sinal e tamanho fixo.
* **uint8, uint16, uint32, uint64:** Inteiros sem sinal (apenas positivos).
* **byte:** É um sinônimo (*alias*) para `uint8`. Usado para dados brutos de arquivos.
* **rune:** É um sinônimo (*alias*) para `int32`. Representa um caractere Unicode (ponto de código). **Vital para o Lexer do Sigma.**

## 2. Ponto Flutuante (Decimais)
* **float32:** Precisão simples.
* **float64:** Precisão dupla. **Sempre prefira float64**, a menos que tenha um motivo de performance extremo.

## 3. Strings
Em Go, strings são sequências **imutáveis** de bytes, geralmente codificadas em **UTF-8**.

* **Imutabilidade:** Você não pode alterar um caractere dentro de uma string. Deve criar uma nova.
* **Literais:**
    * Com aspas duplas `"..."`: Aceitam sequências de escape como `\n`.
    * Com crases (backticks) `` `...` ``: Strings "puras" (raw). Aceitam múltiplas linhas. Perfeito para embutir código fonte de teste no seu compilador.

## 4. Constantes e o IOTA
Constantes são valores fixos definidos em tempo de compilação. Go possui um gerador de constantes chamado `iota`.

```go
type TokenKind int

const (
    EOF     TokenKind = iota // 0
    VAR                      // 1
    IF                       // 2
    WHILE                    // 3
)
```

*O `iota` incrementa automaticamente a cada linha dentro de um bloco `const`.*

## 5. Regras de Ouro (Gotchas)

* **Sem Conversão Automática:** Você não pode somar um `int` com um `int32`. É necessário converter explicitamente: `int32(minhaVarInt) + outraVarInt32`.
* **Strings vs Bytes:** Lembre-se que `s[i]` acessa o i-ésimo **byte**, não necessariamente o i-ésimo caractere (se houver acentuação). Para caracteres Unicode, use um loop `range` ou converta para um slice de `runes`.

## 6. Aplicação no Projeto Sigma

* **Análise Léxica:** Você usará o tipo `rune` para ler caractere por caractere do arquivo fonte, pois ele lida corretamente com acentos e símbolos especiais.
* **Definição de Tokens:** O `iota` (visto acima) é a ferramenta ideal para criar a lista de identificadores de tokens da linguagem Sigma.

---

### 📝 Dicionário Rápido

* **Rune:** Um valor inteiro que representa um caractere Unicode.
* **Literal:** Um valor escrito diretamente no código (ex: `10`, `"texto"`).
* **Overflow:** Quando um cálculo excede o tamanho máximo do tipo (ex: somar 1 a um `uint8` que já vale 255).

