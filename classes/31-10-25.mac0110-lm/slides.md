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
        top: auto
        left: auto
        right: auto
---

# Dicionários

## O que são dicionários?

* Estrutura de dados, ou seja, serve para guardarmos dados
* Objetivo de dar _nomes/rótulos_ para os dados
* Se você sabe o _nome/rótulo_ do dado, é fácil recuperá-lo
* O _nome/rótulo_ é chamado de **chave** e o dado é chamado de **valor**

## Formato de um dicionário em Python

```python
valor1 = 1
valor2 = "sou-uma-string"
valor3 = ["sou", "uma", "lista"]

dicionario = {
  "chave1": valor1,
  "chave2": valor2,
  "chave3": valor3
}
```

## Como recuperar valores de um dicionário

Considere o dicionário `aluno` abaixo:

```python
aluno = {
  "idade": 15,
  "nome": "Mac",
  "sobrenome": "Cento-e-Dez"
}
```

Sabendo que a **chave** da idade do aluno é `idade`, recuperamos este **valor** com

```python
idade_aluno = aluno["idade"]
print(idade_aluno)
# 15
```

## Comparação com listas

jeij
