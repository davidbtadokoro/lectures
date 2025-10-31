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
    images:
        backend: auto
---

<!--config:
margins:
  top: auto
-->

# [MAC0110 LM Noturno] Aula do dia 31/10/2025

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

print(f'{nome_aluno} {sobrenome_aluno} tem {idade_aluno} anos')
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

print(f'{nome_aluno} {sobrenome_aluno}')
```

## Adicionando valores em um dicionário que já existe

Igual a modificar valores

```{.python .python-exec}
aluno = { "idade": 15, "nome": "Mac", "sobrenome": "Cento-e-Dez" }

aluno["eh_da_lic"] = True
aluno_eh_da_lic = aluno["eh_da_lic"]

print(f'Aluno é da LM: {aluno_eh_da_lic}')
```

## Comparação com listas

_Listas_: Acesso/modificação de valores usando o **índice**
_Dicionários_: Acesso/modificação de valores usando a **chave**

