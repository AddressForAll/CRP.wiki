## Conjuntos e conceitos considerados

Sejam *C* e *E* dois conjuntos. O conjunto *C* é bem definido e poderia ser expresso por extensão, listando elemento a elemento, se houvesse espaço nesta página. Os elementos do conjunto *E* são mais difíceis de listar.
    
<img width="840" alt="Conjuntos C e E" src="https://github.com/user-attachments/assets/5394cef6-a509-45c2-b8c1-d8ad8c23b95a" />

*C* é o **conjunto de todos os códigos CRP válidos, em junho de 2026**. A quantidade n de elementos em C, |C|, é n=|C|=1605136. Por tanto da ordem de  1 milhão e 600 mil CRPs. É uma quantidade exata, relativa a um produto mantido pelo Correio do Brasil.
Essa quantidade pode aumentar ou diminuir um pouco ao longo dos meses, pois o Correio atualiza a cada 15 dias, eventualmente incluindo ou removendo CRPs desse conjunto.

*E* é o conjunto de **todos os “endereços de acesso” do Brasil em junho de 2026**.  Endereço de acesso é o endereço sem complemento, sem especificar o domicílio, por exemplo em condomínios.

## Evolução de *C* e *E* neste projeto

Neste repositório Git está sendo registrado apenas o conjunto *C* de todos os CRPs. E tanto quanto for possível, vamos tentar manter esse repositório atualizado, pelo menos quanto ao conjunto *C*. 

Quanto ao conjunto *E*, está sendo considerada apenas uma amostragem dos elementos de *E*, para apenas destacar que foi observada a existência de um endereço utilizando um elemento específico de *C*. 

## Relacionamento entre *C* e *E*
Como percebemos da própria expressão dos elementos do conjunto *E*, a cada elemento de *E* podemos extrair um CRP, portanto podemos sempre relacionar um elemento de *E* com um elemento de *C*.

<img width="840" alt="Relacionamentos entre elementos dos conjuntos C e E" src="https://github.com/user-attachments/assets/39fbb04a-13ad-4d97-9cb0-d713a30a1733" />

Endereços bem formados possuem obrigatoriamente um CRP, e não podem ter mais do que um CRP. E pode acontecer de um elemento de *C* não aparecer em nenhum dos elementos de *E*. Na [visão entidade-relacionamento](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model) dizemos que as entidades *C* e *E* a relação entre os conjuntos pode ter diferentes *cardinalidades*, e nesse caso podemos descrever da seguinte forma:

* *C* pode ter zero, um ou muitos correspondentes em *E*. Simbolizando "0..N".
* *E* tem sempre 1 e somente 1 correspondente em *C*. Simbolizando "1..1" ou "1".

Para simbolizar tudo isso em um diagrama entidade-relacionamento (ou UML de classes), usamos apenas os nomes dos conjuntos e as respectivas cardinalidades:
<img width="620" alt="entidade-relacionamento entre C e E" src="https://github.com/user-attachments/assets/b02a2b88-15cb-4111-897a-a6c610530400" />

Como o CRP está dentro de cada elemento de E, podemos acrescentar uma seta indicando "navegabilidade". 
<img width="620" alt="entidade-relacionamento entre C e E e navegabilidade" src="https://github.com/user-attachments/assets/13374889-0543-44cd-bd93-cf61931e57d5" />

*E* aponta *C* pois existe navegabilidade nesta direção: o endereço *E* conhece e consegue acessar as informações de *C*. Não tem seta contrária pois *C* não conhece os seus endereços em *E*.

