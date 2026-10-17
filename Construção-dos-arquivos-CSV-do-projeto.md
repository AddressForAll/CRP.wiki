Na pasta [/data](https://github.com/AddressForAll/CRP/tree/master/data) contendo os dados do repositório git do [projeto CRP](https://git.AddressForAll.org/CRP), temos subpastas relativas às UFs e nelas os  arquivos nomeados conforme respectivos municípios. 

Cada arquivo CSV  contém as colunas `<CRP,idx_confirm,idx_ref>`. São arquivos intencionalmente simples, seu único objetivo é declarar que o CRP existe, foi associado àquele município, e, segundo os mantenedores do projeto, obteve certas evidências de que endereços estão citando aquele CRP.  Basta que uma fonte aberta e fidedigna, tal como OpenStreetMap ou CNEFE, tenham evidenciado isso.

A coluna `idx_confirm` é um "índice de confirmação", uma função das quantidades de ocorrência do CRP nas fontes. O `idx_confirm` só não é um contador direto porque há um desnível muito grande no Brasil entre zonas densamente povoadas e zonas menos povoadas, e o índice quer captar apenas a existência e o grau de confirmação.  A partir de um certo patamar usamos a raíz quadrada da quantidade, SQRT(n), para não criar viés nessa qualificação. Por fim o `idx_ref` é a lista de fontes onde a contabilização foi realizada. A lista usa os rótulos mnemônicos para não ocupar muito espaço no CSV (evitamos identificadores numéricos pois são poucas fontes e importante para o humano saber quais).

## Exemplo 1
Usando o CNEFE de 2022 como fonte de evidência dos endereços.

<img width="840" alt="Relacionamentos entre elementos dos conjuntos C e E" src="https://github.com/user-attachments/assets/39fbb04a-13ad-4d97-9cb0-d713a30a1733" />



## Exemplo 2

... OSM... 
