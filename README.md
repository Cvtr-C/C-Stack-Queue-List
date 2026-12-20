# C-Stack-Queue-List

Implementações simples de três estruturas de dados clássicas em **C**: **Lista**, **Fila** e **Pilha**. Cada uma é um programa independente, de arquivo único, com um **menu interativo no terminal** para testar as operações.

Todas usam um **vetor dinâmico de inteiros** (`int *A`) que cresce e encolhe com `realloc` a cada operação, sem tamanho máximo fixo e sem structs ou ponteiros encadeados.

## Estrutura do repositório

```
C-Stack-Queue-List/
├── List/
│   └── lista.c    # Lista (inserir em qualquer posição, atualizar, excluir)
├── Queue/
│   └── fila.c     # Fila (FIFO)
└── Stack/
    └── pilha.c    # Pilha (LIFO)
```

## Como compilar e executar

É necessário um compilador C, como o `gcc`.

```bash
# Lista
gcc -Wall -Wextra -o lista List/lista.c
./lista

# Fila
gcc -Wall -Wextra -o fila Queue/fila.c
./fila

# Pilha
gcc -Wall -Wextra -o pilha Stack/pilha.c
./pilha
```

Em cada programa, digite o número da opção desejada e pressione Enter.

## Os programas

### Lista (`List/lista.c`)

Uma lista em que se pode mexer em qualquer posição (índices começam em `0`).

| Opção | Ação |
|-------|------|
| `1` Novo | Adiciona um número no **final** da lista |
| `2` Inserir | Insere um número em uma **posição** de `0` a `n`, deslocando os elementos seguintes |
| `3` Atualizar | Substitui o valor de uma posição existente |
| `4` Excluir | Remove o elemento de uma posição e desloca os demais |
| `5` Mostrar | Exibe a lista no formato `A = [10, 15, 20]` |
| `6` Finalizar | Libera a memória e encerra |

Se a posição digitada for inválida, o programa pede novamente.

### Fila (`Queue/fila.c`)

Estrutura **FIFO** (*First In, First Out*): o primeiro a entrar é o primeiro a sair.

| Opção | Ação |
|-------|------|
| `1` Adicionar | Coloca um número no **final** da fila |
| `2` Excluir | Remove o elemento do **início** da fila (o mais antigo) |
| `3` Mostrar | Exibe os elementos, do início ao fim, entre as marcas `Base` e `TOPO` |
| `4` Finalizar | Libera a memória e encerra |

### Pilha (`Stack/pilha.c`)

Estrutura **LIFO** (*Last In, First Out*): o último a entrar é o primeiro a sair.

| Opção | Ação |
|-------|------|
| `1` Adicionar | Empilha um número no **topo** |
| `2` Excluir | Desempilha o número do **topo** |
| `3` Mostrar | Exibe a pilha do topo para a base |
| `4` Finalizar | Libera a memória e encerra |

### Exemplo (pilha)

```
Digite o processo que voce quer:3
------TOPO------
2
1
------BASE------
```

## Conceitos praticados

- Alocação dinâmica de memória com `malloc`/`realloc`/`free`
- Verificação de falha de alocação (`realloc` retornando `NULL`)
- Manipulação de vetores (deslocar elementos ao inserir e remover)
- Menu em laço com `while` e `switch`
- Diferença entre lista, fila (FIFO) e pilha (LIFO)

## Limitações conhecidas

- O programa não valida a leitura do `scanf`: digitar letras onde se espera um número pode causar comportamento inesperado (como repetir o menu sem parar).
- Cada inserção ou remoção chama `realloc`, o que é simples, mas menos eficiente que uma lista encadeada ou um vetor com capacidade reservada.
- Armazena apenas números inteiros (`int`).

## Possíveis melhorias

- Validar a entrada do usuário (verificar o retorno de `scanf`)
- Separar as operações em funções e usar `struct`
- Implementar versões com lista encadeada
- Dividir em arquivos `.h`/`.c` e adicionar um `Makefile`
