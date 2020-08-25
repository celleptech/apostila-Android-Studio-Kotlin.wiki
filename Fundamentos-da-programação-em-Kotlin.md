O Kotlin é uma linguagem moderna, multiplataforma, fortemente tipada, mas com suporte a inferência de tipo, além disso, pode ser utilizada para múltiplos propósitos e possui total interoperabilidade com Java. Criada pela JetBrains, está presente no Android Studio desde outubro de 2017, em maio de 2019 foi anunciada pelo Google como a linguagem preferida no desenvolvimento de Apps para o Android.

* Site oficial do [Kotlin](https://kotlinlang.org)
* Teste os exemplos abaixo no [Play Kotlin](https://play.kotlinlang.org/)

**Fundamentos da programação em Kotlin I**
1. [Comentários](#Comentários)
1. [Variáveis](#Variáveis)
1. [Saída de dados](#Saída-de-dados)
1. [Tipos de Dados](#Tipos-de-Dados)
1. [Inferência de tipo](#Inferência-de-tipo)
1. [Concatenação](#Concatenação)
1. [Template String](#Template-String)
1. [Operadores Aritméticos](#Operadores-Aritméticos)

**Fundamentos da programação em Kotlin II**
1. [Funções](#Funções)
1. [Operadores relacionais](#Operadores-relacionais)
1. [Operadores lógicos](#Operadores-lógicos)
1. [Estrutura condicional](#Estrutura-condicional)
1. [Estrutura de repetição for](#Estrutura-de-repetição-for)
1. [Lista](#Lista)

**Fundamentos da programação em Kotlin III**
1. [Orientação a objetos](#Orientação-a-objetos)
1. [Conversão de tipo](#conversão-de-tipo)

## Comentários
Comentários são anotações, por tanto não são interpretados como código
```kotlin
// Este é um comentário de uma linha

/*
Este é um
comentário
de multiplas linhas
*/
```

## Variáveis
São espaços reservados na memória do dispositivo para armazenar valores. Cada variável deve possuir um nome único que será seu identificador. Em Kotlin temos dois tipos de variáveis `mutáveis` e `imutáveis`.

### Mutáveis
São variáveis declaradas com a palavra reservada `var` e podem mudar de valor ao longo da execução do programa.
```kotlin
// Declarando uma variável mutável e atribuindo um valor
var fruta = "pera"

// Alterando seu valor
fruta = "maçã"
```

### Imutáveis
São variáveis declaradas com a palavra reservada `val` e não mudam de valor ao longo da execução do programa.
```kotlin
// Declarando uma variável imutável e atribuindo um valor
val tipoSanguineo = "O+"

// Tentar alterar o valor resultará em um erro
tipoSanguineo = "O-"
```

## Saída de dados
Kotlin fornece duas funções que nos permitem escrever dados no console.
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

## Tipos de Dados
Representam os tipos fundamentais da linguagem e podem ser divididos em categorias. É importante lembrar que os tipos possui limitações quanto ao tamanho da informação que podem armazenar.

### Inteiro
| Tipo | Valores Mínimo | Valor Máximo | Tamanho (bits) |
| - | - | - | - |
| Byte | -128 | 127 | 8 bits |
| Short | -32768 | 32767 | 16 bits |
| Int | –2147483648 | 2147483647 | 32 bits |
| Long | –9223372036854775808L | 9223372036854775807L | 64 bits |

### Decimal
| Tipo | Valores Mínimo | Valor Máximo | Tamanho (bits) |
| - | - | - | - |
| Float | 1.4E-45 | 3.4028235E38 | 32 bits |
| Double | 4.9E-324 | 1.7976931348623157E308 | 64 bits |

### Caractere
| Tipo | Valores Mínimo | Valor Máximo | Tamanho (bits) |
| - | - | - | - |
| Char | -128 | 127 | 8 bits |

### Boolean	
| Tipo | Valores Mínimo | Valor Máximo | Tamanho (bits) |
| - | - | - | - |
| Boolean | true | false | 1 bit |

### String
É um tipo de dado composto por uma sequência de caracteres, por tanto não tem um limite definido.

```kotlin
// Definindo os tipos de forma explícita
val linguagem: String = "Kotlin"
val letra: Char = 'z'
val idade: Byte = 80
val ano: Int = 1998
val distancia: Long = 1000000L
val graus: Float = 45.5f
val altura: Double = 1.80
val gameOver: Boolean = true
```

## Inferência de tipo
Kotlin consegue determinar automaticamente o tipo de dado em uma variável no momento de sua atribuição.

```kotlin
// Utiliza a inferência de tipo para determinar o tipo de dado
val linguagem = "Kotlin" // String
val letra = 'z'          // Char
val idade = 80           // Byte
val ano = 1998           // Int
val distancia = 1000000L // Long
val graus = 45.5f        // Float
val altura = 1.80        // Double
val gameOver = true      // Booelan
```

## Concatenação
Permite combinar strings e valores dinâmicos para formar uma nova string.
```kotlin
// Exemplo:
var nome = "Fulano" 
var idade = 31
var peso = 75.8

println("Meu nome é " +  nome + ", minha idade " + idade + ", meu peso " + peso)
// -> Meu nome é Fulano, minha idade 31, meu peso 75.8
```

## Template String
Recurso moderno que permite combinar strings e valores dinâmicos para formar uma nova string, diferentemente da concatenação os valores dinâmicos são interpolados por meio do caracter "$" cifrão (ou dólar).

```kotlin
var nome = "Fulano" 
var idade = 31
var peso = 75.8

println("Meu nome é $nome, minha idade $idade, meu peso $peso")
// -> Meu nome é Fulano, minha idade 31, meu peso 75.8

// Expressões devem ser envoltas por chaves {}
println("Minha idade é ${idade+1}")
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

## Funções
Funções são muito úteis, pois permitem quebrar o código em pequenos blocos de código reutilizáveis. Em Kotlin as funções são declaradas com a palavra reservada `fun`.

```kotlin
// Exemplo de uma simples função
fun dizerOla() {
	println("Olá")
}

// E para executar a função precisamos realizar uma chamada a mesma
dizerOla()
// -> Olá
```

```kotlin
// Exemplo de uma função que soma dois valores
fun somar(valor1: Int, valor2: Int): Int {
	return valor1 + valor2
}

// E para executar a função precisamos realizar uma chamada a mesma
println(somar(5,3))
// -> 8
```
* As chaves { ... } são importantes e servem para delimitar o escopo (ou bloco de código) da função, ou seja, as instruções que a função deve executar.
* Os elementos dentro dos parênteses são chamados de parâmetros, e são como variáveis que só existem dentro do escopo da função que os declarou. Não há limite de parâmetros que uma função pode ter.
* Os dois pontos após o fechamento do parênteses seguido pelo tipo de dado `: Int` indica o tipo de retorno da função. Em Kotlin funções que retornam valores precisam dizer seu tipo de retorno.
* As funções só devem retornar valores quando necessário, um bom exemplo é a função `dizerOla( )` que não retorna nenhum valor.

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
Conjunto de instruções que nos permite executar instruções se uma determinada condição for verdadeira e outras instruções se for falsa.

```kotlin
// if simples
val clima = "chuva"

if (clima == "chuva") {
    // Instrução executada se a condição for verdadeira
    println("Leve um guarda-chuva")
}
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
```

## Estrutura de repetição for
A instrução `for`  é usada para atravessar uma estrutura de dados iteraveis (que podem ser repetidos). 

```kotlin
// Podemos criar uma estrutura iteravel usando a range expression inicio..fim
for (vezes in 1..5) {
  println("Esfregue $vezes")
}
println("Enxágue as mãos")
```

```kotlin
// Podemos definir o início, o fim e os saltos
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
Uma lista é uma coleção de elementos ordenados por índices, cada elemento na lista ocupa uma posição numérica iniciada pelo índice zero.

```kotlin
// Definindo uma lista
val capitais = arrayListOf("Distrito Federal", "Paris", "Washington", "Pequim", "Roma")

// Acessando o índice 1 na lista
println(capitais[1])
// -> Paris
println(capitais[4])
// -> Roma

// Obtendo o tamanho da lista
println(capitais.size)
// -> 5

// Adicionando itens na lista
capitais.add("Buenos Aires")

// Removendo itens na lista
capitais.removeAt(3)

// Imprimindo o conteúdo da lista
println(capitais)
// -> [Distrito Federal, Paris, Washington, Roma, Buenos Aires]

// Obtendo um elemento aleatório
println(capitais.random())
``` 

```kotlin
// Iterando com os elementos na lista
for (capital in capitais){
    println(capital)
}
```

## Orientação a Objetos
A orientação a objetos é simplesmente um modo de pensar e estruturar programas. Na programação existem outros modos além da orientação a objetos, e são chamados de **paradigmas de programação**.

A programação orientada a objetos foi criada tendo como base a construção de objetos do mundo real, então se pensarmos em um carro, podemos descrevê-lo programaticamente da seguinte forma:

### Classe
A classe seria um protótipo ou molde para construção de objetos do tipo carro.

```kotlin
class Carro {
	// Corpo da classe
}
```

### Atributos e métodos
Um carro realiza algumas ações e também possui características.

```kotlin
// Na orientação a objetos as caracteristicas são chamadas de atributos
// Neste exemplo os atributos estão definidos dentros do construtor da classe (parênteses)
class Carro(var cor: String, var fabricante: String) {
	// E as ações de métodos
	fun buzinar() {
		println("Bi bi")
	} 
}
```
### Instância
Instanciar a classe carro significa transformá-la em um objeto.
```kotlin
// A variável brasilia agora se torna um carro, por tanto tem os atributos e métodos de um.
val brasilia = Carro("Amarelo", "Volkswagen")
brasilia.buzinar()
println("cor: ${brasilia.cor}, fabricante: ${brasilia.fabricante}")

// Outros carros também podem ser construídos a partir do mesmo molde.
val mustang = Carro("Vermelho", "Ford")
mustang.buzinar()
println("cor: ${mustang.cor}, fabricante: ${mustang.fabricante}")
```

### Herança
Agora vamos construir um protótipo de carro diferente, mas sem descartar o atual `Carro`. 
```kotlin
// Em Kotlin usamos a palavra reservada open para indicar que uma classe pode ser herdada por outra
open class Carro(var cor: String, var fabricante: String) {
            
    fun buzinar() {
        println("Bi bi")
    }
    
}

// Dessa forma a classe CarroEletrico herda os atributos e métodos da classe Carro
class CarroEletrico(cor: String, fabricante: String) : Carro(cor, fabricante) {

    fun pilotoAutomatico() {
        println("Piloto automático ligado")
	}
	
}

// A empresa Tesla é conhecida por seus carros elétricos com design futuristico
val cybertruck = CarroEletrico("Práta", "Tesla")
cybertruck.buzinar()
cybertruck.pilotoAutomatico()
println("cor: ${cybertruck.cor}, fabricante: ${cybertruck.fabricante}")
```
### Sobrescrita de métodos
Até agora tudo certo com o novo protótipo, a não ser pelo barulho da buzina que precisa ser diferente.

```kotlin
open class Carro(var cor: String, var fabricante: String) {

	// Para ser sobrescrito este método também precisa ser marcado com a palavra reservada open
	open fun buzinar() {
	    println("Bi bi")
	}

}

class CarroEletrico(cor: String, fabricante: String) : Carro(cor, fabricante) {
	fun pilotoAutomatico() {
	    println("Piloto automático ligado")
	}

	// Vamos sobreescrever (modificar) o método buzinar para que fique da maneira que queremos
	override fun buzinar() {
	    println("Fon Fon")
	}

}

val cybertruck = CarroEletrico("Práta", "Tesla")
cybertruck.buzinar()
cybertruck.pilotoAutomatico()
println("cor: ${cybertruck.cor}, fabricante: ${cybertruck.fabricante}")
```
## Conversão de tipo
É importante destacar que os tipos de dados em Kotlin são objetos com funções e propriedades embutidas, por tanto todos os tipos possuem as seguinte funções para conversão de tipo:

* toByte()
* toShort()
* toInt()
* toLong()
* toFloat()
* toDouble()
* toChar()
* toString()

```kotlin
// Aqui declaramos duas variáveis do tipo String
val a = "10"
val b = "5"

// Aqui convertemos as duas para o tipo Int e realizamos a soma de ambas
println(a.toInt() + b.toInt())
// -> 15

// Sem conversão de tipo
println(a + b)
// -> 105
```