---
layout: remark
title:
---

{::nomarkdown}
template: inverse


# Dicionários

{% include_relative footer.txt %}

---

## Um dicionário é um mapeamento

Um dicionário contém uma coleção de índices, 
que se chamam **chaves** e uma coleção de *valores*. 
- Cada chave é associada com um único valor. 
- A associação de uma chave e um valor chama-se **par chave-valor** ou **item**.

Um dicionário representa um mapeamento de chaves a valores.

---

## Criação

A função **dict** cria um novo dicionário sem itens. 

```python
>>> eng2sp = dict()
>>> eng2sp
{}
```

As chaves '{}' representam um dicionário vazio. 

## Adição de itens

```python
# mapeia da chave ‘one’ ao valor ‘uno’. 
>>> eng2sp['one'] = 'uno'
# mostra o dicionario (pares)
>>> eng2sp
{'one': 'uno'}
```

---

## Criação de um dicionário com três itens

```python
>>> eng2sp = {'one': 'uno', 'two': 'dos', 'three': 'tres'}

>>> eng2sp
{'one': 'uno', 'three': 'tres', 'two': 'dos'}
```

**A ordem dos pares chave-valor pode não ser a mesma**. 

---

## Consulta 

- uso de chaves para procurar os valores correspondentes

```python
>>> eng2sp['two']
'dos'
```

A chave 'two' sempre mapeia ao valor 'dos'.

- E se a chave não estiver no dicionário?

```python
>>> eng2sp['four']
KeyError: 'four'
```

---

## Contagem de pares

A função **len** devolve o número de pares chave-valor

```python
>>> len(eng2sp)
3
```

---

## O operador 'in'


```python
# Testa a ocorrência de uma 'chave'
>>> 'one' in eng2sp
True

# Não testa a ocorrência de um 'valor'
>>> 'uno' in eng2sp
False
```

---

## 'values' seguido por 'in'

Para ver se algo aparece como um valor em um dicionário, 
usar o método **values**, seguido por **in**

```python
>>> vals = eng2sp.values()
>>> 'uno' in vals
True
```

---

## Coleção de contadores usando dicionário

```python
def histogram(s):
# cria dicionario vazio
    d = dict()
    for c in s:
        if c not in d:
            d[c] = 1
        else:
            d[c] += 1
    return d
```
- O nome da função é histogram, um termo estatístico para uma coleção de contadores (ou frequências).

- Se o caractere c não estiver no dicionário, 
cria-se um item com a chave c e o valor inicial 1 
- Se o c já estiver no dicionário, incrementa-se 'd[c]'.

```python
>>> h = histogram('brontosaurus')
>>> h
{'a': 1, 'b': 1, 'o': 2, 'n': 1, 's': 2, 'r': 2, 'u': 2, 't': 1}
```

---

# Método 'get'

O método 'get' toma uma chave e um valor padrão. 
- Se a chave aparecer no dicionário, 
'get' retorna o valor correspondente; 
caso contrário, retorna o valor padrão.

```python
>>> h = histogram('a')
>>> h
{'a': 1}
>>> h.get('a', 0)
1
>>> h.get('b', 0)
0
```

{:/}


