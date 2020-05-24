Kotlin é uma linguagem moderna, multiplataforma, estaticamente tipada, múlti propósitos com inferência de tipos criada pela JetBrains, está presente no Android Studio desde outubro de 2017, e em maio de 2019 foi anunciada pela Google como a linguagem preferida no desenvolvimento de Apps para o Android.

**Conteúdo:**
1. [Comentários](#Comentários)
2. [Variável](#Variável)
3. [Constante](#Constante)

## Comentários
```kotlin
// Comentário de uma linha

/*
Comentário
em
bloco
*/
```
[< Playground />](https://pl.kotl.in/u_dTaNpzQ?theme=darcula)

## Variável
Entidade que referência um valor que pode ser alterado ao longo da execução do código.
```kotlin
var nomeDaVariavel = valor

// Exemplo:
var nome = "Cellia"
```

## Constante
Também é uma entidade que referência um valor, porem este valor não pode ser alterado ao longo da execução do código.
```kotlin
val nomeDaConstante = valor

// Exemplo:
val tipoSanguineo = "O+"
```

## Saída de dados
São funções do Kotlin `print()` `println()` responsáveis por escrever dados no console
```kotlin
println("Olá, Mundo")
```

## Template String
Recurso moderno presente na linguagem Kotlin que permite interpolar texto estático com valores dinâmicos (variável ou constante).
Os valores dinâmicos são referenciados dentro da string pelo caracter $ (dólar ou cifrão).
Lembre-se que strings são caracteres envoltos por aspas " ... ".
```kotlin
// Exemplo:
var nome = "Cellia" 
var idade = 31
var peso = 75.8

// Utilizando interpolação
println("Meu nome é $nome, minha idade $idade, meu peso $peso")

// Utilizando concatenação
println("Meu nome é " +  nome + ", minha idade " + idade + ", meu peso " + peso )
```

## Caracteres Especiais
\n	- Quebra de linha

ex.
print("Linha1\n")
print("Linha2\n")
print("Linha3\n")

## Tipos de Dados
Um dos grandes diferenciais da linguagem de programação Kotlin é fato de não trabalha com tipos primitivos
como em linguagem de programação mais antigas (C++ ou Java)

Em Kotlin tudo é um objeto inclusive os tipos de dados.
Em Kotlin os nomes das classes são escritos com a primeira letra maiúscula. 

Int	- Número Inteiro de até 32 bits

Byte	- Número Inteiro de até 8 bits

Long	- Número Inteiro de até 64 bits

Float	- Número decimal de até 32 bits

Double	- Número decimal de até 64 bits

Boolean	- 0 ou 1 true ou false 1 bit >> true / false

String	- Sequência de caracteres >> "********"

Char	- Um único caracter 16bits >> '*'

## Tipagem implícita e explicita
A linguagem Kotlin trabalha com inferência de tipo, isso significa que o compilador consegue
determinar o tipo de dado que estamos trabalhando, podemos dizer que isso se trata
de tipagem implícita ou dinâmica.

ex.
var linguagem = "Python"

No exemplo acima o compilador consegue inferir que a variável *linguagem* referência um dado
do tipo *String*.

No exemplo a seguir será definido explicitamente o tipo de dado a variável.

ex.
var linguagem: String = "Ruby"

## Operadores Aritméticos
São os operadores da matemática.

+	Adição
-	Subtração
*	Multiplicação
/ 	Divisão
%	Módulo (Resto da divisão)

ex.
println(10 / 2)
// 5

ex.
var a = 20
var b = 5
println(a + b)
// 25

## Operadores de atribuição
=	Atribui valor

ex.
var idade = 18


## Operadores de comparação
Estes operadores permitem comparar valores, e o resultado desta comparação
resulta em um valor do tipo Boolean (true ou false)

==	Igual à
!=	Diferente de
>	Maior que
<	Menor que
>=	Maior ou igual à
<=	Menor ou igual à

ex.

println("abacaxi" == "Abacaxi")
// false

println(10 > 5)
// true

Note que o valor a direita é comparado com o valor a esquerda e o resultado desta
comparação resulta em um booleano.

## Operadores compostos de atribuição
Estes operadores são na verdade atalhos.

+=
-=	
*=	
/=	
%=	

ex.
Considere a variável: var y = 1

// equivale a "y = y + 1" e resulta em 2
y += 1

## Operadores de incremento e decremento
Aumenta ou diminui em 1 (uma unidade) o valor da variável.

++
--

ex.
Considere a variável: var y = 1

y++
// 2

y--
// 0

## Operadores lógicos
Estes operadores permitem juntar expressões e submetê-las a operações lógicas, os resultados
das operações lógicas também retornam valores do tipo Boolean (true ou false).

&& AND (E)
|| OR (OU)
! NOT (Não)

true && true = true
true && false = false
false && true = false
false && false = false

true || true = true
true || false = true
false || true = true
false || false = false

!true = false
!false = true

ex.
1 > 2 && 'a' == 'a'
// false

10 != 1 && 5 <= 5
// true

## Estrutura condicional
Conjunto de instruções (if/else) presentes na maioria das linguagens de programação que permitem executar instruções se uma determinada condição for verdadeira (true) e outras se for falsa (false).

if (idade >= 18) {
	// Instrução executa se a condição for verdadeira
	println("Você pode Dirigir")

} else {
	// Instrução executa se a condição for falsa
	println("Você não pode Dirigir")

}

## Estrutura de repetição
Conjunto de instruções (for, while) presentes na maioria das linguagens de programação que permitem executar um bloco de códigos enquanto uma determinada condições for verdadeira.

val action = "Lave as mãos"

for (n in 1..5) {
  println("action - $n")
}