# Conheça o Kotlin
O Kotlin é uma linguagem de programação moderna, concisa e segura, criada pela **JetBrains** (empresa responsável pelo desenvolvimento do Android Studio) para substituir o Java.

O Kotlin não é uma linguagem de programação de uso exclusivo dos desenvolvedores Android, pois trata-se de uma linguagem de múltiplos propósitos que pode ser utilizada para o desenvolvimento de aplicações multi plataforma, cliente-servidor, ciências de dados e até mesmo no front-end web.

## Mas o que é uma linguagem de programação?
É uma linguagem formada por um conjunto de instruções e regras que permitem controlar o comportamento físico e lógico de uma máquina.

Uma linguagem de programação como o Kotlin, foi projetada para estar mais próxima a linguagem de nós seres humanos, por isso é formada por um grupo de palavras reservadas, símbolos, e regida por regras sintáticas e semânticas.
```kotlin
var me = Person()
while (me.awake) {
    me.code()
}
```
Porém a única linguagem que as máquinas realmente compreendem é chamada de instruções binárias ou linguagem de máquina.

`000111010101`

Então para que as máquinas compreendam as instruções escritas em Kotlin é necessário que haja um processo de tradução do código fonte para linguagem de máquina, este processo é chamado de compilação.

|Código fonte| |Linguagem de máquina|
|--|--|--|
| ```println("Hello World!")```|→|`000111010101000011101...`|

## Conhecendo a estrutura básica de um programa
Um programa escrito em Kotlin é basicamente formado por **instruções** e **informações**. As instruções dizem ao computador o que fazer, as informações são os dados manipulados pelas instruções.
```kotlin
/*
 * Kotlin code
*/
fun main() {
    println("Hello World!")
}
```
# Comentários
Os comentários não são interpretados pelo Kotlin, por isso podem ser utilizados para adicionar anotações no código.
```kotlin
// Comentário de linha

/*
Comentário
de
Múltiplas
Linhas
*/
```

# Principais tipos de dados
Os tipos de dados existem para representar de forma programática os diversos tipos de informações.

* Literal (string)
* Numérico (inteiro e real)
* Booleano (true/false)
* Coleção (lista)

```kotlin
fun main() {
    println("Hello, World!")	// String
    println(123)		// Int
    println(3.14)		// Double
    println(false)		// Boolean
}
```

# Variáveis
Uma variável é uma posição na memória do computador referenciada através de um nome. As variáveis permitem armazenar dados de forma temporária durante a execução do programa.

## Variáveis mutáveis
Variáveis mutáveis são declaradas através da palavra reservada **var**, os dados armazenados nessas variáveis podem ser alterados ao longo da execução do programa.
```kotlin
var nome = "Steve"
var idade = 52
var altura = 1.85
var peso = 85.4
var casado = true
```

## Variáveis imutáveis
Variáveis imutáveis são declaradas através da palavra reservada **val**, os dados armazenados nessas variáveis não podem ser alterados ao longo da execução do programa.

```kotlin
val tipoSanguineo = "O+"
```

## Listas
Uma lista é uma coleção ordenada de elementos, acessíveis por meio de um índice numérico (em Kotlin o primeiro item da lista ocupa o índice zero). Listas também são chamadas de **vetores** ou **arrays** e de maneira simples, permitem armazenar diversos dados em uma variável.

```kotlin
val preferencia = arrayListOf("Cinema", "Teatro", "Games", "Arte", "Literatura")

println(preferencia[4])
```

## Regras para nomear variáveis
1. O Kotlin é **case sensitive**, isso significa que a linguagem faz distinção entre nomes escritos com letras maiúsculas e minúsculas

2. O primeiro caractere do nome não deve ser um número ou um caractere especial ex. $%*_@ ..., utilize letras

3. Não são permitidos espaços vazios no nome, utilize o padrão **camelCase** para escrever nomes compostos

## Variáveis e objetos
Na programação, um objeto é basicamente uma entidade virtual composta por métodos(operações) e atributos(valores). Em Kotlin, criamos novos objetos de determinados tipos ao atribuirmos valores em variáveis.

```kotlin
val nome = "Steve" // String
val idade = 52  // Int
val cores = arrayListOf("azul", "amarelo", "vermelho", "roxo") // ArrayList

println(nome.toUpperCase())
println(nome.isEmpty())
println(nome.length)
println(nome.replace("e", "3"))
println(idade.toDouble())
println(cores.random())
```
No exemplo, as variáveis nome, idade e cores recebem uma instância (cópia) dos tipos String, Int e ArrayList. Em Kotlin os métodos e atributos de um objeto são acessados através do ponto `.`

# Template String
Este recurso permite juntar dados em uma única string

```kotlin
var nome = "Steve"
var idade = 52
var estado = arrayListOf("São Paulo", "Rio de Janeiro", "Bahia")

println("Me chamo $nome, tenho $idade anos e moro em ${estado[2].toLowerCase()}")
```

# Operadores aritméticos
Permitem criar expressões (fórmulas) matemáticas.

* Adição `+`
* Subtração `-`
* Multiplicação `*`
* Divisão `/`
* Resto da divisão `%` (módulo)

```kotlin
val altura = 1.85
val peso = 85.4
val imc = peso / (altura * altura)
println("Meu IMC é: $imc")
```

# Operadores relacionais
Estes operadores permitem realizar comparações **relacionais** entre valores e de acordo com o resultado da avaliação retornam um valor booleano.
* Igual `==`
* Diferente `!=`
* Menor `<`
* Menor ou igual `<=`
* Maior `>`
* Maior ou igual `>=`

```kotlin
val login = "ROOT"
println(login == "root")
```

```kotlin
val idade = 16
println(idade > 18)
```

```kotlin
println(20 != "20")
```

# Operadores lógicos
Estes operadores permitem realizar comparações **lógicas** entre valores e de acordo com o resultado da avaliação retornam um valor booleano.

* And (e) `&&`
* Or (ou) `||`
* Not (não) `!`

## Operador And
Verifica se ambos os valores são verdadeiros, se sim retorna **true**, caso contrário **false**.
```kotlin
println(true && true)
println(false && true)
println(false && false)
```

## Operador Or
Verifica se ao menos um dos valores é verdadeiro, se sim retorna **true**, caso contrário **false**.

```kotlin
println(true || true)
println(false || true)
println(false || false)
```

## Operador Not
Também chamado de operador de negação. Este operador retorna o inverso de um determinado valor booleano.

```kotlin
println(!true)
println(!false)
```

# Estrutura condicional
Um conjunto de instruções que permite quebrar o fluxo de execução linear do código e executar um certo escopo com base em determinada(s) condição(ões).

## Instrução if
Testa determinada condição e executa o escopo do **if** se a condição for **verdadeira**.

```kotlin
val idade = 15
if (idade > 17) {
    println("Você é um adulto")
}
```

## Instrução if/else
Testa determinada condição e executa o escopo do **if** se a condição for **verdadeira**, ou o escopo do **else** se a condição for **falsa**.

```kotlin
val idade = 15
if (idade >= 18) {
    println("Maior de idade")
} else {
    println("Menor de idade")
}
```

## Instrução if/else-if
Testa múltiplas condições e executa o escopo da instrução **if/else-if** na qual a condição for **verdadeira**.

```kotlin
val idade = 15
if (idade < 12) {
    println("Criança")
} else if (idade < 18) {
    println("Adolescente")
} else if (idade < 60) {
    println("Adulto")
}
```

## Instrução if/else-if/else
Testa múltiplas condições e executa o escopo da instrução **if/else-if** na qual a condição for **verdadeira**, caso todas as condições sejam **falsas** executa o escopo da instrução **else**.

```kotlin
val idade = 15
if (idade < 12) {
    println("Criança")
} else if (idade < 18) {
    println("Adolescente")
} else if (idade < 60) {
    println("Adulto")
} else {
    println("Idoso")
}
```

# Estrutura de repetição
Um conjunto de instruções que permite quebrar o fluxo de execução linear do código repetindo a execução de determinado(s) escopo(s).

## Loop for
O loop **for** repete seu escopo de acordo com a quantidade de itens em uma coleção ou conforme um intervalo definido pelo operador de range `..`

```kotlin
val vogais = arrayListOf("a", "e", "i", "o", "u")
for (vagal in vagais){
    println("Letra $vogal")
}
```

Uma **String** é uma lista ordenada de caracteres.
```kotlin
val vogais = "aeiou"
for (vagal in vagais){
    println("Letra $vogal")
}
```

```kotlin
for (n in 1..10){
    println(n)
}
```

```kotlin
for (n in 1..10 step 2){
    println(n)
}
```

```kotlin
for (n in 10 downTo 1){
    println(n)
}
```

# Funções
Uma função é um conjunto de instruções agrupadas com um nome, que pode ou não retornar uma resposta.

```kotlin
fun somar(){
    println(1+1)
}

somar()
```

Funções podem ou não conter parâmetros de entrada. Os parâmetros trabalham como variáveis imutáveis, e existirão apenas dentro do escopo da função que os declarou.
```kotlin
fun somar(valor1: Int, valor2: Int){
    println(valor1 + valor2)
}

somar(1, 1)
```

O Kotlin exige que sejam declarados de forma explicita os tipos de dados dos parâmetros, e o tipo de retorno da função caso a mesma possua a instrução ***return**
```kotlin
fun somar(valor1: Int, valor2: Int): Int{
    return valor1 + valor2
}

println(somar(1, 1) + 2)
```