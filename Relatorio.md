# Relatorio

## Parte 1 – Escolha da ferramenta**
O assistente escolhido foi o GPT. A conversa foi iniciada dia 1/12/26, na versão gratuita. Link: [https://chatgpt.com/share/6b0ebff5-35ac-83e9-a3dd-392aa4896935](https://chatgpt.com/share/6b0ec854-c738-83ea-998a-169bf25f4750)

## Parte 2 - Explicação Conceitual**
Pedi pro GPT explicar o que é um booleano, e depois melhorei o prompt para que ele fosse mais assertivo. Na primeira resposta (a que eu não especifiquei nada) ele deu diversos exemplos, como se estivesse falando com alguém que não sabe nada sobre o assunto, a resposta foi boa! Já na segunda, pedi pra ele falar de forma objetiva, como se fosse para um estudante que recém entrou no curso, e ele não deu tantos exemplos, e falou de maneira mais "enxuta".

## Parte 3 – Geração de código**
Pedi pra ele fazer um programa de uma calculadora.
Prompt: Faça um programa de uma calculadora

*Código gerado:*
```
print("=== CALCULADORA ===")

numero1 = float(input("Digite o primeiro número: "))
numero2 = float(input("Digite o segundo número: "))

print("\nEscolha uma operação:")
print("1 - Adição (+)")
print("2 - Subtração (-)")
print("3 - Multiplicação (*)")
print("4 - Divisão (/)")

operacao = input("Digite a opção desejada: ")

if operacao == "1":
    resultado = numero1 + numero2
    print("Resultado:", resultado)

elif operacao == "2":
    resultado = numero1 - numero2
    print("Resultado:", resultado)

elif operacao == "3":
    resultado = numero1 * numero2
    print("Resultado:", resultado)

elif operacao == "4":
    if numero2 != 0:
        resultado = numero1 / numero2
        print("Resultado:", resultado)
    else:
        print("Erro: não é possível dividir por zero!")

else:
    print("Opção inválida!")
```

**Explicação do código**
O programa pergunta pro usuário dois números (esses números são convertidos pra float pelo python) e uma operação. De acordo com o dígito dado pelo usuário, o python realiza a operação desejada (ifs ligado ao número daquela operação). Se o dígito não for entre 1 e 4, o python mostra "opção inválida na tela". Um exemplo de execução: o usuario digita 5,10, e escolhe a operação 1. Na tela irá exibir o resultado 15.

**Análise crítica**
É um programa simples, mas que funciona perfeitamente. Talvez isso se dẽ porque eu escolhi uma calculadora e não especifiquei mais nada. Ele fez apenas as operações básicas de soma, subtração, multiplicação e divisão.

**Modificação do prompt**
Eu primeiro fiz um prompt para ele fazer uma calculadora científica, mas modifiquei logo após para ele fazer só a calculadora porque o código ficou muito longo.
Prompt: Faça uma calculadora na linguagem de programação C como um programador experiente. Antes de finalizar o código, verifique se há possíveis brechas para falhas humanas que podem quebrar o programa. Cite 2 possíveis exemplos de entrada e saída.

*Código Gerado:*
```
#include <stdio.h>
#include <stdlib.h>
#include <errno.h>
#include <math.h>
#include <string.h>

#define TAM 100

// Função para ler e validar números
int ler_numero(double *numero) {
    char entrada[TAM];
    char *fim;

    printf("Digite um numero: ");

    if (fgets(entrada, sizeof(entrada), stdin) == NULL) {
        return 0;
    }

    // Verifica se a entrada ultrapassou o limite
    if (strchr(entrada, '\n') == NULL && !feof(stdin)) {
        int c;
        while ((c = getchar()) != '\n' && c != EOF);
        printf("Erro: entrada muito longa.\n");
        return -1;
    }

    errno = 0;
    *numero = strtod(entrada, &fim);

    if (fim == entrada || errno == ERANGE || !isfinite(*numero)) {
        printf("Erro: numero invalido.\n");
        return -1;
    }

    // Verifica caracteres extras
    while (*fim == ' ' || *fim == '\n' || *fim == '\t') {
        fim++;
    }

    if (*fim != '\0') {
        printf("Erro: digite apenas numeros.\n");
        return -1;
    }

    return 1;
}

// Função para realizar os cálculos
void calcular(int opcao, double a, double b) {
    double resultado;

    switch (opcao) {
        case 1:
            resultado = a + b;
            break;

        case 2:
            resultado = a - b;
            break;

        case 3:
            resultado = a * b;
            break;

        case 4:
            if (b == 0) {
                printf("\nErro: divisao por zero!\n");
                return;
            }

            resultado = a / b;
            break;

        default:
            printf("\nOperacao invalida!\n");
            return;
    }

    if (!isfinite(resultado)) {
        printf("\nErro: resultado fora do limite numerico.\n");
        return;
    }

    printf("\nResultado: %.10g\n", resultado);
}

// Função principal
int main(void) {
    int opcao;
    double numero1, numero2;
    int status;
    char entrada[TAM];
    char *fim;

    do {
        printf("\n============================\n");
        printf("       CALCULADORA C\n");
        printf("============================\n");
        printf("1 - Adicao (+)\n");
        printf("2 - Subtracao (-)\n");
        printf("3 - Multiplicacao (*)\n");
        printf("4 - Divisao (/)\n");
        printf("0 - Sair\n");
        printf("============================\n");
        printf("Escolha uma operacao: ");

        if (fgets(entrada, sizeof(entrada), stdin) == NULL) {
            printf("\nEntrada encerrada.\n");
            break;
        }

        errno = 0;
        long escolha = strtol(entrada, &fim, 10);

        while (*fim == ' ' || *fim == '\n' || *fim == '\t') {
            fim++;
        }

        if (fim == entrada || *fim != '\0' ||
            errno == ERANGE || escolha < 0 || escolha > 4) {
            printf("\nOpcao invalida! Tente novamente.\n");
            continue;
        }

        opcao = (int)escolha;

        if (opcao == 0) {
            printf("\nCalculadora encerrada. Ate logo!\n");
            break;
        }

        printf("\nPrimeiro numero:\n");
        status = ler_numero(&numero1);

        if (status == 0) break;
        if (status == -1) continue;

        printf("Segundo numero:\n");
        status = ler_numero(&numero2);

        if (status == 0) break;
        if (status == -1) continue;

        calcular(opcao, numero1, numero2);

    } while (1);

    return 0;
}
```

(1) Como as respostas diferem?  
No primeiro código ele fez de maneira bem simples, na linguagem de programação decidida por ele, sem interagir muito com o usuário e sem fazer verificações. Já no segundo ele fez um programa mais interativo, com análise das entradas. No primeiro prompt que criei, da calculadora científica, ele criou ainda mais comandos e intereação.

(2) O assistente de IA foi fiel ao seu comando?
Nos dois casos o GPT foi fiel aos comandos, sem fugir ou inventar coisas demais. Eu gosto muito da forma como o GPT executa o comando e depois explica pro usuário como utilizá-lo.

(3) Você compreendeu a solução proposta pela IA?
Sim, em partes! Em algoritmos e programação estudamos com a linguagem C. Ainda assim, existem funções as quais não conheço. Por exemplo, a biblioteca <errno.h> e suas funções.

(4) Como você verificou se os programas estavam corretos e adequados?
Verifiquei a execução do programa em C no codeblocks, e o do Python "olhando o código por cima". Aparentemente os dois estão corretos.





