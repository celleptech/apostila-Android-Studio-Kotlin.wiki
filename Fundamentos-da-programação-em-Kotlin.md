O Kotlin é uma linguagem moderna, multiplataforma, fortemente tipada, mas com suporte a inferência de tipos, além disso, pode ser utilizada para múltiplos propósitos e possui total interoperabilidade com Java. Criada pela JetBrains, está presente no Android Studio desde outubro de 2017, em maio de 2019 foi anunciada pelo Google como a linguagem preferida no desenvolvimento de Apps para o Android.

`Talk is cheap. Show me the code (Falar é fácil, mostre-me o código)`
**Linux Torvalds**

**Conteúdo:**
1. [Comentários](#Comentários)
1. [Variável](#Variável)
1. [Constante](#Constante)
1. [Saída de dados](#Saída-de-dados)
1. [Template String](#Template-String)
1. [Tipos de Dados](#Tipos-de-Dados)
1. [Inferência de tipo](#Inferência-de-tipo)
1. [Operadores Aritméticos](#Operadores-Aritméticos)
1. [Operador de atribuição](#Operador-de-atribuição)
1. [Operadores compostos de atribuição](#Operadores-compostos-de-atribuição)
1. [Operadores relacionais](#Operadores-relacionais)
1. [Operadores de incremento e decremento](#Operadores-de-incremento-e-decremento)
1. [Operadores lógicos](#Operadores-lógicos)
1. [Estrutura condicional](#Estrutura-condicional)
1. [Estrutura de repetição](#Estrutura-de-repetição)
1. [Listas](#Listas)

## Comentários
Comentários não são interpretados pela linguagem e são utilizados para adicionar anotações no código. 
```kotlin
// Comentário de uma linha

/*
Comentário
Multi-linha
*/
```

## Variável
É uma entidade que possui um nome e referência um valor que pode ser alterado ao longo da execução do código.
```kotlin
// Declarando uma variável
var logradouro = "R. C, nº 1972"

// Alterando seu valor
logradouro = "R. Java, nº 1996"
logradouro = "R. Kotlin, nº 2016"
```

## Constante
Este tipo de variável é de apenas leitura por isso seu valor não pode ser alterado ao longo da execução do código.
```kotlin
val tipoSanguineo = "O+"

// Atribuir um novo valor resultará em erro
tipoSanguineo = "O-"
```

## Saída de dados
As funções `print()` e `println()` permitem escrever dados no console.
```kotlin
// Escreve no console sem quebra de linha
print("Olá, ")
print("Mundo")
// -> Olá, Mundo
```

```kotlin
// Escreve no console com quebra de linha
println("Olá, ")
println("Mundo")
//> Olá, 
// -> Mundo
```

## Template String
Recurso moderno presente na linguagem Kotlin que permite interpolar texto estático com valores dinâmicos, é uma alternativa mais intuitiva a concatenação.

Os valores dinâmicos são referenciados dentro da string (caracteres envoltos por aspas " ... ") pelo caracter $ (dólar/ cifrão).
```kotlin
// Exemplo:
var nome = "Cellia" 
var idade = 31
var peso = 75.8

// Utilizando interpolação
println("Meu nome é $nome, minha idade $idade, meu peso $peso")
// -> Meu nome é Cellia, minha idade 31, meu peso 75.8

// Expressões devem ser envoltas por chaves {}
println("Minha idade é ${idade+1}")

// Utilizando concatenação
println("Meu nome é " +  nome + ", minha idade " + idade + ", meu peso " + peso )
// -> Meu nome é Cellia, minha idade 31, meu peso 75.8
```

## Tipos de Dados
O sistema de tipos do Kotlin nos permite representar dados específico, como, números inteiros, decimais, sequencia de caracteres, booleanos dentre outros.

### Byte
* Números Inteiros de até 1 byte
* -128 a 127

## Short
* Números inteiros de até 2 bytes
* -32768 a 32767

### Int
* Números inteiros de até 4 bytes
* –2147483648 a 2147483647

### Long	
* Números inteiros de até 8 bytes
* Um detalhe no Kotlin é que os números do tipo Long devem terminar com um L maiúsculo.
* –9223372036854775808L a 9223372036854775807L

### Float
* Números decimais de até 4 bytes
* -3.4E+38 a +3.4E+38

### Double
* Números decimais de até 8 bytes
* -1.7E+308 a +1.7E+308

### Boolean	
* Valores true ou false

### String
* Sequência de caracteres envolta por aspas "..."
* "Hello, world!!!"

### Char
* Um único caracter envolto por aspas simples '...'
* 'a'

### Unit
* Representa o tipo vazio. Corresponde ao tipo void no Java

## Inferência de tipo
Kotlin é uma linguagem `fortemente tipada` mas que suporta `inferência de tipo`, isso significa que a linguagem consegue determinar automaticamente o tipo de dado em uma variável.

```kotlin
// O Kotlin consegue determinar que a variável é do tipo String 
var linguagem = "Python"
```

```kotlin
// Definindo o tipo explicitamente
var linguagem: String = "Ruby"
```

## Operadores Aritméticos
São os operadores da matemática.

Adição `+`, Subtração `-`, Multiplicação `*`, Divisão `/`, Módulo (Resto da divisão) `%`
```kotlin
val a = 20
val b = 5
println(a+b)
// -> 25
```

```kotlin
// Parênteses também podem ser usados em expressões para indicar a precedência
println(10+(2*5))
// -> 20
```

```kotlin
println(10/2)
// -> 5

println(10%2)
// -> 0
```

## Operador de atribuição
O operador `=` é utilizado para atribuir valores

```kotlin
var sexo = 'F'
```

## Operadores compostos de atribuição
Estes operadores são na verdade atalhos.

* `+=` equivalente a: x = x + y
* `-=` equivalente a: x = x - y	
* `*=` equivalente a: x = x * y	
* `/=` equivalente a: x = x / y	
* `%=` equivalente a: x = x % y	

```kotlin
var x = 1

x += 1
println(x)
// -> 2
```

## Operadores relacionais
Os operadores relacionais comparam o membro a esquerda com o membro a direita e o resultado da comparação é um valor booleano (true ou false).

* `==`	Igual à
* `!=`	Diferente de
* `>`	Maior que
* `<`	Menor que
* `>=`	Maior ou igual à
* `<=`	Menor ou igual à

```kotlin
println("abacaxi"=="Abacaxi")
// -> false

println(10>5)
// -> true
```

## Operadores de incremento e decremento
Aumenta ou diminui em 1 (uma unidade) o valor da variável.

* `++` Incremento
* `--` Decremento

```kotlin
var y = 1
y++
println(y)
// -> 2
```

```kotlin
var y = 4
y--
println(y)
// -> 3
```

## Operadores lógicos
Estes operadores permitem juntar expressões e submetê-las a operações lógicas, os resultados
das operações lógicas também retornam valores do tipo Boolean (true ou false).

* `&&` Operador and (e)
* `||` Operador or (ou)
* `!` Operador not (não)

```kotlin
true  && true  // -> true
true  && false // -> false
false && true  // -> false
false && false // -> false
```

```kotlin
true  || true  // -> true
true  || false // -> true
false || true  // -> true
false || false // -> false
```

```kotlin
// Faz a inversão do resultado
!true  // -> false
!false // -> true
```

```kotlin
1 > 2 && 'a' == 'a'
// -> false

10 != 1 && 5 <= 5
// -> true

5 == 1 || 10 < 11
// -> true 
```

## Estrutura condicional
Conjunto de instruções `if`,`else if`, `else` presentes na maioria das linguagens de programação, permitem executar certas instruções se uma determinada condição for verdadeira `true` e outras caso seja falsa `false`.

```kotlin
// if simples
val clima = "chuva"

if (clima == "chuva") {
    // Instrução executa se a condição for verdadeira
    println("Leve um guarda-chuva")
}

println("Vai trabalhar")
```

```kotlin
// if/else simples
val clima = "chuva de canivete"

if (clima == "chuva") {
    // Instrução executa se a condição for verdadeira
    println("Leve um guarda-chuva")
} else {
    // Instrução executa se a condição for falsa
    println("Clima desconhecido")
}

println("Vai trabalhar")
```

```kotlin
// if composto
val clima = "neve"

if (clima == "chuva") {
    println("Leve um guarda-chuva")
} else if(clima == "neve") {
    println("Use cachecol")
} else {
    println("Clima desconhecido")
}

println("Vai trabalhar")
```

## Estrutura de repetição
Conjunto de instruções `for`, `while` presentes na maioria das linguagens de programação, permitem executar um bloco de códigos enquanto determinada condições for verdadeira.
```kotlin
println("Espalhe o sabão sobre as mãos")
for (vezes in 1..5) {
  println("Esfregue")
}
println("Enxágue as mãos")
```
[Run](https://pl.kotl.in/sjZsCLPYP)

```kotlin
var maosSujas = true

println("Espalhe o sabão sobre as mãos")
while (maosSujas) {
  println("Esfregue")
  // caso maosSujas nunca seja false entraremos em um loop infinito
}
println("Enxágue as mãos")
```

## Listas
Também conhecidas como `arrays` ou `vetores`, são listas de valores ordenados por um índice numérico iniciado em 0 `zero`. 

```kotlin
// Definindo uma lista
val capital = arrayOf("Distrito Federal", "Paris", "Washington", "Pequim", "Roma")

// Acessando determinado índice na lista
println(capital[1])
// -> Paris

// Imprimindo o conteúdo da lista
println(capital)
// -> [Distrito Federal, Paris, Washington, Pequim, Roma]
``` 