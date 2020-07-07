O Kotlin é uma linguagem moderna, multiplataforma, fortemente tipada, mas com suporte a inferência de tipo, além disso, pode ser utilizada para múltiplos propósitos e possui total interoperabilidade com Java. Criada pela JetBrains, está presente no Android Studio desde outubro de 2017, em maio de 2019 foi anunciada pelo Google como a linguagem preferida no desenvolvimento de Apps para o Android.

```
Talk is cheap. Show me the code
(Falar é fácil, mostre-me o código)
```
**Linux Torvalds**

# Conteúdo
1. [Comentários](#Comentários)
1. [Variáveis](#Variáveis)
1. [Constantes](#Constantes)
1. [Saída de dados](#Saída-de-dados)
1. [Concatenação](#Concatenação)
1. [Template String](#Template-String)
1. [Tipos de Dados](#Tipos-de-Dados)
1. [Inferência de tipo](#Inferência-de-tipo)
1. [Conversão de tipo](#conversão-de-tipo)
1. [Operadores Aritméticos](#Operadores-Aritméticos)
1. [Operador de atribuição](#Operador-de-atribuição)
1. [Operadores compostos de atribuição](#Operadores-compostos-de-atribuição)
1. [Operadores de incremento e decremento](#Operadores-de-incremento-e-decremento)
1. [Operadores relacionais](#Operadores-relacionais)
1. [Operadores lógicos](#Operadores-lógicos)
1. [Estrutura condicional](#Estrutura-condicional)
1. [Estrutura de repetição](#Estrutura-de-repetição)
1. [Lista](#Lista)

## Comentários
Comentários não são interpretados pela linguagem e são utilizados para adicionar anotações no código. 
```kotlin
// Comentário de uma linha

/*
Comentário
Multi-linha
*/
```

## Variáveis
São espaços de memória reservados para armazenar valores que podem mudar on longo da execução do código.
```kotlin
// Declarando uma variável
var logradouro = "R. C, nº 1972"

// Alterando seu valor
logradouro = "R. Java, nº 1996"
logradouro = "R. Kotlin, nº 2016"
```

## Constantes
São espaços de memória reservados para armazenar valores que não mudam on longo da execução do código.
```kotlin
val tipoSanguineo = "O+"

// Tentar atribuir um novo valor resultará em erro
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

## Concatenação
Permite combinar strings e valores dinâmicos para formar uma nova string.
```kotlin
// Exemplo:
var nome = "Cellia" 
var idade = 31
var peso = 75.8

println("Meu nome é " +  nome + ", minha idade " + idade + ", meu peso " + peso)
// -> Meu nome é Cellia, minha idade 31, meu peso 75.8
```

## Template String
Recurso moderno que permite combinar strings e valores dinâmicos para formar uma nova string, diferentemente da concatenação os valores dinâmicos são interpolados por meio do caracter "$" cifrão (ou dólar).

```kotlin
var nome = "Cellia" 
var idade = 31
var peso = 75.8

println("Meu nome é $nome, minha idade $idade, meu peso $peso")
// -> Meu nome é Cellia, minha idade 31, meu peso 75.8

// Expressões devem ser envoltas por chaves {}
println("Minha idade é ${idade+1}")
```

## Tipos de Dados
O sistema de tipos do Kotlin nos permite representar dados específico, como, números inteiros, decimais, sequencia de caracteres, booleanos dentre outros.

### Byte
* Números Inteiros de até 1 byte
* -128 a 127

### Short
* Números inteiros de até 2 bytes
* -32768 a 32767

### Int
* Números inteiros de até 4 bytes
* –2147483648 a 2147483647

### Long	
* Números inteiros de até 8 bytes
* No Kotlin números do tipo Long devem terminar com um L maiúsculo.
* –9223372036854775808L a 9223372036854775807L

### Float
* Números decimais de até 4 bytes
* No Kotlin números do tipo Long devem terminar com um f minúsculo.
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

## Inferência de tipo
Kotlin é uma linguagem `fortemente tipada` mas que suporta `inferência de tipo`, isso significa que a linguagem consegue determinar automaticamente o tipo de dado em uma variável.

```kotlin
// Utilização da inferência de tipo
val linguagem = "Python" // String
val letra = 'z'          // Char
val idade = 80           // Byte
val ano = 1998           // Int
val distancia = 1000000L // Long
val graus = 45.5f        // Float
val altura = 1.80        // Double
val gameOver = true      // Booelan
```

```kotlin
// Tipagem statica
val linguagem: String = "Python"
val letra: Char = 'z'
val idade: Byte = 80
val ano: Int = 1998
val distancia: Long = 1000000
val graus: Float = 45.5f
val altura: Double = 1.80
val gameOver: Boolean = true
```

## Conversão de tipo
Em alguns casos pode ser necessário ter de converte um determinado tipo de dado para outro tipo, para isso utilize os métodos de conversão presentes nas varáveis através do "." ponto.

```kotlin
val a = "10"
val b = "5"
println(a.toInt() + b.toInt())
// -> 15
```

```kotlin
val a = 50
val b = 50f
println(a.toFloat() == b)
// -> true
```

## Operadores Aritméticos
São os operadores da matemática.

* `+` Adição
* `-` Subtração
* `*` Multiplicação
* `/` Divisão
* `%` Módulo (Resto da divisão)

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

## Operadores de atribuição

* `=`
* `+=` equivalente a: x = x + y
* `-=` equivalente a: x = x - y	
* `*=` equivalente a: x = x * y	
* `/=` equivalente a: x = x / y	
* `%=` equivalente a: x = x % y

```kotlin
var sexo = 'F'
```

```kotlin
var x = 1

x += 1 // equivalente a x = x + 1
println(x)
// -> 2
```

```kotlin
var y = 10

y -= 1 // equivalente a y = y - 1
println(y)
// -> 9
```

## Operadores de incremento e decremento
Aumentam ou diminuem em 1 (uma unidade) o valor da variável, podem ser usados para pré-incremento ou pós-incremento.

* `++` Incremento
* `--` Decremento

```kotlin
var x = 1
println(x++) // pós incremento
println(x)
// -> 1
// -> 2

var x = 1
println(++x) // pré-incremento
println(x)
// -> 2
// -> 2
```

```kotlin
var y = 1
println(y--) // pós decremento
println(y)
// -> 1
// -> 0

var y = 1
println(--y) // pré-decremento
println(y)
// -> 0
// -> 0
```

## Operadores relacionais
Os operadores relacionais comparam o membro a esquerda com o membro a direita, e o resultado da comparação é um valor booleano (true ou false).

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

## Operadores lógicos
Estes operadores permitem juntar expressões e submetê-las a operações lógicas, os resultados das operações lógicas também retornam valores Booleanos (true ou false).

* `&&` Operador and (e)
* `||` Operador or (ou)
* `!` Operador not (não)

```kotlin
// O operador AND retorna true apenas se ambas expressões retornarem true.
true  && true  // -> true
true  && false // -> false
false && true  // -> false
false && false // -> false
```

```kotlin
// O operador OR retorna true se qualquer uma das expressões retornar true.
true  || true  // -> true
true  || false // -> true
false || true  // -> true
false || false // -> false
```

```kotlin
// O operador NOT faz a inversão do resultado.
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
Conjunto de instruções `if`,`else if`, `else` presentes na maioria das linguagens de programação, permitem executar instruções se a condição for verdadeira e outra se for falsa.

```kotlin
// if simples
val clima = "chuva"

if (clima == "chuva") {
    // Instrução executada se a condição for verdadeira
    println("Leve um guarda-chuva")
}

println("Vai trabalhar")
```

```kotlin
// if/else simples
val clima = "chuva de canivete"

if (clima == "chuva") {
    // Instrução executada se a condição for verdadeira
    println("Leve um guarda-chuva")
} else {
    // Instrução executada se a condição for falsa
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
A instrução `for` executa um bloco de código determinado número de vezes.

```kotlin
// Repetição com range expression 1..5
for (vezes in 1..5) {
  println("Esfregue")
}
println("Enxágue as mãos")
```

```kotlin
// Definindo os saltos
for (vezes in 1 until 10 step 2) {
  println(vezes)
}
// -> 1 3 5 7 9
```

```kotlin
// Contagem regressiva
for (vezes in 10 downTo 1) {
  println(vezes)
}
// -> 10 9 8 7 6 5 4 3 2 1
```

## Lista
Coleção de itens ordenados, cada item na lista ocupa uma posição numérica iniciada em 0.

```kotlin
// Definindo uma lista
val capital = arrayListOf("Distrito Federal", "Paris", "Washington", "Pequim", "Roma")

// Acessando o índice 1 na lista
println(capital[1])
// -> Paris

// Obtendo o tamanho da lista
println(capital.size)
// -> 5

// Adicionando itens na lista
capital.add("Buenos Aires")

// Removendo itens na lista
capital.removeAt(3)

// Imprimindo o conteúdo da lista
println(capital)
// -> [Distrito Federal, Paris, Washington, Roma, Buenos Aires]
``` 