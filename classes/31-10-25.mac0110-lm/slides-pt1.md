---
title: '[Revisão] Dicionários, DataFrames e pandas'
author: David Tadokoro
date: 2025-10-31
abstract: |
    Apresentação da primeira parte da aula de MAC0110 p/ a turma de
    Licenciatura em Matemática Noturno do IME-USP. A primeira parte da aula
    consiste em uma revisão sobre dicionários no Python e manipulação de
    DataFrames com a biblioteca `pandas`, com um foco em dar dicas para o EP3.

patat:
    slidelevel: 1
    margins:
        left: auto
        right: auto
    eval:
        python-exec:
          command: python3
---

# MAC0110 LM Noturno - Aula do dia 31/10/2025 (parte 1)

# Dicionários

## O que é um dicionário?


* Estrutura de dados, ou seja, serve para guardarmos dados
* Objetivo de dar _rótulos_ para os dados
* Se você sabe o _rótulo_ do dado, é fácil recuperá-lo
* O _rótulo_ é chamado de **chave**
* Para nós, **chaves** são strings
* Valores podem ser de qualquer outro tipo

## Criando um dicionário em Python

```python
dict = {
  "chave1": valor1,
  "chave2": valor2,
  "chave3": valor3
}
```

## Criando um dicionário em Python

```{.python .python-exec}
valor1 = 1
valor2 = "sou-uma-string"
valor3 = ["sou", "uma", "lista"]

dict = {
  "chave1": valor1,
  "chave2": valor2,
  "chave3": valor3,
}

print(dict)
```

## Acessando valores de um dicionário

_"Coisa, me dê o valor do **atributo** com esse nome"_

```python
valor = coisa["atributo"]
```

## Acessando valores de um dicionário

```{.python .python-exec}
aluno = { "idade": 15, "nome": "Mac", "sobrenome": "Cento-e-Dez" }

nome_aluno = aluno["nome"]
sobrenome_aluno = aluno["sobrenome"]
idade_aluno = aluno["idade"]

print(f"{nome_aluno} {sobrenome_aluno} tem {idade_aluno} anos")
```

## Modificando valores de um dicionário

_"Coisa, troque o **atributo** com esse nome para esse valor"_

```python
 coisa["atributo"] = valor
```

## Modificando valores de um dicionário

```{.python .python-exec}
aluno = { "idade": 15, "nome": "Mac", "sobrenome": "Cento-e-Dez" }

aluno["nome"] = "Leonhard"
aluno["sobrenome"] = "Euler"
nome_aluno = aluno["nome"]
sobrenome_aluno = aluno["sobrenome"]

print(f"{nome_aluno} {sobrenome_aluno}")
```

## Adicionando valores em um dicionário que já existe

Igual a modificar valores

```{.python .python-exec}
aluno = { "idade": 15, "nome": "Mac", "sobrenome": "Cento-e-Dez" }

aluno["eh_da_lic"] = True
aluno_eh_da_lic = aluno["eh_da_lic"]

print(f"Aluno é da LM: {aluno_eh_da_lic}")
```

## Comparação com listas

_Listas_: Acesso/modificação de valores usando o **índice**
_Dicionários_: Acesso/modificação de valores usando a **chave**


# DataFrames

## Intuição

Uma tabela

| Código  | Nome                                          | Departamento responsável |
| :-----: | :-------------------------------------------: | :----------------------: |
| MAC0110 | Introdução à Ciência da Computação e de Dados | Computação               |
| MAE0227 | Probabilidade II                              | Estatística              |
| MAT2453 | Cálculo Diferencial e Integral I              | Matemática               |

## "Na prática"

Um __dicionário__ de __listas__ com mesmo tamanho

```python
materias = {
    "codigo": ["MAC0110", "MAE0227", "MAT2453"],
    "nome": ["Intro à ...", "Probabi...", "Cálculo ..."],
    "departamento": ["Computação", "Estatística", "Matemática"]
}
```

## Na prática

```{.python .python-exec}
import pandas as pd

materias = {
    "codigo": ["MAC0110", "MAE0227", "MAT2453"],
    "nome": ["Intro à ...", "Probabi...", "Cálculo ..."],
    "departamento": ["Computação", "Estatística", "Matemática"]
}
dataframe_materias = pd.DataFrame(materias)
print(dataframe_materias)
```

## Tem uma ordem (índices)

```python
    codigo         nome departamento
0  MAC0110  Intro à ...   Computação
1  MAE0227   Probabi...  Estatística
2  MAT2453  Cálculo ...   Matemática
```

A primeira entrada (índice 0) da tabela é MAC0110
A segunda entrada (índice 1) da tabela é MAE0227
A terceira entrada (índice 2) da tabela é MAT2453


# pandas

## O que dá para fazer com o `pandas`?

. . .

A biblioteca é _gigante_

. . .

Vocês já aprenderam _bastante_ coisa

. . .

Aqui vamos relembrar só _algumas_ coisas


## Acessando entradas de um DataFrame pelo índice

Para acessar a entrada _completa_ com índice `i`, use `loc[i]`

```python
iesima_entrada = dataframe.loc[i]
```

. . .

(você pode usar `iloc[i]` também; nesse caso, tanto faz)

```python
iesima_entrada = dataframe.iloc[i]
```

## Acessando entradas de um DataFrame pelo índice

```{.python .python-exec}
import pandas as pd

notas = {
    "n_usp": [12345678, 87654321, 10100101],
    "nota": [8.7, 10, 7.1],
}
dataframe_notas = pd.DataFrame(notas)

segunda_nota = dataframe_notas.loc[1]
print(segunda_nota)
```

## Uma entrada de um DataFrame parece um dicionário

```{.python .python-exec}
import pandas as pd

notas = {
    "n_usp": [12345678, 87654321, 10100101],
    "nota": [8.7, 10, 7.1],
}
dataframe_notas = pd.DataFrame(notas)

segunda_nota = dataframe_notas.loc[1]
n_usp = segunda_nota["n_usp"]
print(f"N⁰USP: {n_usp}")
```

## Alterando a coluna da i-ésima entrada de um DataFrame

Para alterar a coluna da entrada com índice `i`, use `loc[i, "coluna"]`

```python
 dataframe.loc[i, "coluna"] = novo_valor
```

## Alterando a coluna da i-ésima entrada de um DataFrame

```{.python .python-exec}
import pandas as pd

notas = {
    "n_usp": [12345678, 87654321, 10100101],
    "nota": [8.7, 10, 7.1],
}
dataframe_notas = pd.DataFrame(notas)

dataframe_notas.loc[1, "nota"] = 9
segunda_nota = dataframe_notas.loc[1]
print(segunda_nota)
```

## Filtrando um DataFrame pela coluna

A partir de um DataFrame, você pode gerar outro DataFrame
apenas com as entradas que cumprem um critério

. . .

| Alimento | Preço do kg |
| :------: | :---------: |
| Arroz    | 8.48        |
| Batata   | 4.59        |
| Feijão   | 11.99       |

_"Tabela só com o preço por kg maior que 5"_

. . .

| Alimento | Preço do kg |
| :------: | :---------: |
| Arroz    | 8.48        |
| Feijão   | 11.99       |

## Filtrando um DataFrame pela coluna

```{.python .python-exec}
import pandas as pd

alimentos = {
    "alimento": ["arroz", "batata", "feijao"],
    "preco_kg": [8.48, 4.59, 11.99],
}
dataframe_alimentos = pd.DataFrame(alimentos)

filtro = dataframe_alimentos["preco_kg"] > 5
dataframe_alimentos_filtrado = dataframe_alimentos[filtro]
print(dataframe_alimentos_filtrado)
```

## Adicionando colunas a um DataFrames

```{.python .python-exec}
import pandas as pd

alimentos = {
    "alimento": ["arroz", "batata", "feijao"],
    "preco_kg": [8.48, 4.59, 11.99],
}
dataframe_alimentos = pd.DataFrame(alimentos)

dataframe_alimentos["leguminosa"] = False
print(dataframe_alimentos)
```

## Agregados sobre colunas de um DataFrame

Com tabelas, às vezes queremos coisas como:

- _"A soma total da coluna"_
- _"A média da coluna"_
- _"O valor mínimo da coluna"_
- ...

. . .

No `pandas` fazemos isto da seguinte forma:

```python
dataframe.sum()
dataframe.mean()
dataframe.min()
...
```

## Agregados sobre colunas de um DataFrame

```{.python .python-exec}
import pandas as pd

alimentos = {
    "alimento": ["arroz", "batata", "feijao"],
    "preco_kg": [8.48, 4.59, 11.99],
}
dataframe_alimentos = pd.DataFrame(alimentos)

media_preco_kg = dataframe_alimentos["preco_kg"].mean()
print(media_preco_kg)
```

## Sempre bom lembrar

```python
tamanho = len(dataframe)
primeiras_10_entradas = dataframe.head(10)
copia = dataframe.copy()
lido_de_arquivo = pd.read_csv("caminho/para/arquivo.csv")
lido_de_URL = pd.read_csv("https://url.com.br")
lido_definindo_indice = pd.read_csv("com_indice.csv", index_col="id")
salvo_em_arquivo = pd.read_csv("em_arquivo.csv")
```

# Pausa de 5 minutos!

# Exercício
