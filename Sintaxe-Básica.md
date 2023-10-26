# A sintaxe básica do Markdown

Acima está um titulo de nível 1 (criado utilizando um #)

## Parágrafos

A palavra Parágrafo é um titulo de nível 2 (dois ##)

Os parágrafos
são criados
com pelo menos
uma linha
em branco

## Listas

### Listas não ordenadas

Podem ser criadas utilizando *, +, -

* item 1
* item 2

Pode-se "misturar" símbolos diferentes na mesma lista, mas o mais "comum" é usar símbolos diferentes para níveis diferentes

* item 1
  + subitem 1.1
* item 2
  + subitem 2.1
  + subitem 2.2
    - subsubitem 2.2.1

### Listas ordenadas

1. Cebolas
2. Batatas
3. Ovos
   1. cozidos
   2. crus

## Formatação

* _itálico_, escrevendo o texto entre dois _
* **negrito**, utilizando dois ** no inicio e dois ** no fim
* ~~rasurado~~, é obtido com dois ~~ no inicio e dois ~~ no fim
* ``fonte monoespaçada``

## Citação de texto

> To be or not to be
>
> --William Shakespear

## Código

Caso queiram escrever um "bocado" de código na mesma linha `print("Hello World!")`.

Se for necessário uma listagem de código, deve-se usar três `

```python
if __name__ == '__main__':
    print("Hello World!")
```

## Links

* [UAlg](https://www.ualg.pt)
* Um link para o ficheiro [README](../blob/main/README.md) no mesmo repositório
* Link para outra página do mesmo wiki: **TODO**

#### Links de referencia

O link para a [Universidade do Algarve][ualg], ou para o [Github][1], ou para [google].

[ualg]: https://www.ualg.pt
[google]: https://google.com
[1]: https://github.com

[Voltar ao inicio](#A-sintaxe-básica-do-Markdown)

## Imagens

Imagens é como se fossem links, para com um ! no inicio

![Estudar onde é bom viver](https://www.ualg.pt/sites/default/files/inline-images/estudar_3.png)

![GitHub-Logo](https://github.com/pmguerre-aulas/primeira-wiki/assets/146948000/00423c55-3d66-42c7-a004-b5d6b485e4c7)

