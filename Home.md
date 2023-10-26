# A sintaxe básica do Markdown

Acima está um titulo de nível 1 (criado utilizando um #)

## Parágrafos

A palavra parágrafo é um titulo de nivel 2 (##)

Os parágrafos
são criados
com pelo menos
uma linha
em branco

## Listas

### Listas não ordenadaas

Podem ser criadas utilizando *, +, -

* item 1
* item 2

Pode-se "Mistrar" simbolos diferentes na mesma lista, mas o mais "comum" é usar simbolos diferentes para niveis diferentes 

* item 1
  + subtiem 1.1
* item2
  + subitem 2.1
  + subitem 2.2
    - subsubitem 2.2.1

### Listas ordenadas

1. Cebolas
2. Batatas
3. Ovos 
  1. Cozidos
  2. Crus

### Listas Ordenadas 

## Formatação 

* italico, escrevendo entre dois _
* *negrito*, utilizando dois ** 
* ~rasurado~ é obitido entre dois ~
* `fonte monoespaçaca`

## Citação de texto 
> To be or not to be 
> 
> --William Shakespear 

## Código 

Caso queiram escrever um "bocado" de código na mesma linha print("Hello World")

Se for necessário uma listagem de código, deve-se usar três `
python
if __name__ == '__main__': 
    print("Hello World!") 

## Links 
  
* [UAlg](https://ualg.pt)
* Um link para o ficheiro [README](../blob/main/READ.md) no mesmo repositório
* Link para outra página do mesmo wiki: **TODO**

#### Links de referencia

O link para a [Universidade do Algarve][ualg], ou para o [Github][1], ou para o [Google][google].

[ualg]: https://ualg.pt
[google]: https://google.com
[1]: https://github.com

[Voltar ao inicio](#A-sintaxe-básica-do-Markdown)

## Imagens

Imagens é como se fossem links, para com um ! no inicio

![](https://www.ualg.pt/sites/default/files/inline-images/estudar_3.png)

