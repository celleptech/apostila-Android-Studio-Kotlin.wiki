## Nível I
>1 - Desenvolva um algoritmo que armazene seu nome em uma variável e imprima a mensagem "Olá, [nome]" utilizando a Concatenação ou Template String
```kotlin
val nome = "Fulano"
println("Olá, $nome")
```

>2 - Desenvolva um algoritmo com duas variáveis do tipo Double e imprima a soma das mesmas
```kotlin
val valor1 = 10.5
val valor2 = 20.5
    
println(valor1 + valor2)
```

>3 - Desenvolva um algoritmo que imprima o valor ao quadrado de um número
```kotlin
val numero = 10
println(numero * numero)
```

>4 - Desenvolva um algoritmo que imprima o dobro de um número
```kotlin
val numero = 4
println(numero * 2)
```

>5 - Desenvolva um algoritmo que utilize os operadores aritméticos e imprima o antecessor e o sucessor de um número
```kotlin
val numero = 50
val sucessor = numero + 1
val antecessor = numero - 1
    
println(antecessor)
println(numero)
println(sucessor)
```

>6 - Desenvolva um algoritmo que calcule e imprima o total de dias em 7 meses, considerando que cada mês tenha 30 dias
```kotlin
println("7 meses de 30 dias terão ${30*7} dias")
```

>7 - Desenvolva um algoritmo que calcule e imprima a média das cinco notas de um aluno
```kotlin
val nota1 = 5.5
val nota2 = 6.0
val nota3 = 8.5
val nota4 = 10.0
val nota5 = 9.0

val media = (nota1 + nota2 + nota3 + nota4 + nota5) / 5

println("Média do aluno: $media")
```

>8 - Desenvolva um algoritmo que converta metros para centímetros e imprima o resultado
```kotlin
val metros = 2.5
val centimetros = metros * 100.0
    
println("$metros m = $centimetros cm")
```

>9 - Desenvolva um algoritmo que calcule o desconto na venda de um produto
```kotlin
// Valor do produto
val produto = 100.0

// Desconto de 10%
val desconto = 10.0 / 100.0

// Valor com desconto
val valorDesconto = produto - (produto * desconto) 

println(valorDesconto)
```

## Nível II

>1 - Crie funções para as 4 operações aritméticas básicas
```kotlin
fun somar(valor1: Int, valor2: Int) {
    println(valor1 + valor2)
}

fun multiplicar(valor1: Int, valor2: Int) {
    println(valor1 * valor2)
}

fun subtrair(valor1: Int, valor2: Int) {
    println(valor1 - valor2)
}

fun dividir(valor1: Int, valor2: Int) {
    println(valor1 / valor2)
}

somar(1, 1)
multiplicar(2, 4)
subtrair(10, 2)
dividir(10, 2)
```

> 2 - Utilizando a estrutura condicional, desenvolva um algoritmo que determine se uma pessoa é maior ou menor de idade
```kotlin
val idade = 17

if (idade >= 18) {
    println("Maior de idade")

} else {
    println("Menor de idade")

}
```

> 3 - Utilizando a estrutura condicional e operadores relacionais, desenvolva um algoritmo que identifique se um determinado número inteiro é par ou ímpar
```kotlin
val numero = 10

if (numero % 2 == 0) {
    println("O número $numero é par")

} else {
    println("O número $numero é ímpar")

}
```

>4 - Utilizando a estrutura condicional e operadores lógicos, desenvolva um algoritmo que simule um sistema de login
```kotlin
val login = "cellep"
val senha = "123"

if (login == "cellep" && senha == "123456") {
    println("Acesso permitido")

} else {
    println("Acesso negado")

}
```

>5 - Desenvolva uma função que calcule o IMC de uma pessoa, imprimir o valor do IMC e sua classificação 
```kotlin
fun calcularIMC(peso: Double, altura: Double) {
    
    val imc = peso / (altura * altura)
    
    println("Seu imc é: $imc")
    
    if (imc < 18.5) {
      println("Abaixo do peso")
        
    } else if (imc >= 18.5 && imc < 25.0) {
        println("Peso Normal")
        
    } else {
        println("Acima do peso")
        
    }
}

calcularIMC(75.3, 1.87)

calcularIMC(75.3, 1.6)
```

>6 - Utilizando o loop de repetição for, desenvolva um algoritmo que imprima qualquer tabuada
```kotlin
val tabuada = 5
    
for (n in 0..10) {

    println("$tabuada x $n = ${tabuada * n}")

}
```

>7 - Utilizando o loop de repetição for, desenvolva um algoritmo que conte a quantidade de vogais em uma String
```kotlin
var vogais = 0
    
for (letra in "paralelepipedo") {

    if (letra == 'a' || letra == 'ã') {
        vogais = vogais + 1

    } else if (letra == 'e') {
        vogais = vogais + 1

    } else if (letra == 'i') {
        vogais = vogais + 1

    } else if (letra == 'o' || letra == 'ó') {
        vogais = vogais + 1

    } else if (letra == 'u' || letra == 'ú') {
        vogais = vogais + 1

    }

}

println("Total de vogais: $vogais")
```