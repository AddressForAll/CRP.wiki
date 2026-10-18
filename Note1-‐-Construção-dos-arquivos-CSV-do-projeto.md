Na pasta [/data](https://github.com/AddressForAll/CRP/tree/master/data) contendo os dados do repositório git do [projeto CRP](https://git.AddressForAll.org/CRP), temos subpastas relativas às UFs e nelas os  arquivos nomeados conforme respectivos municípios. 

Cada arquivo CSV  contém as colunas `<CRP,idx_confirm,idx_ref>`. São arquivos intencionalmente simples, seu único objetivo é declarar que o CRP existe, foi associado àquele município, e, segundo os mantenedores do projeto, obteve certas evidências de que endereços estão citando aquele CRP.  Basta que uma fonte aberta e fidedigna, tal como OpenStreetMap ou CNEFE, tenham evidenciado isso.

A coluna `idx_confirm` é um "índice de confirmação", uma função das quantidades de ocorrência do CRP nas fontes. O `idx_confirm` só não é um contador direto porque há um desnível muito grande no Brasil entre zonas densamente povoadas e zonas menos povoadas, e o índice quer captar apenas a existência e o grau de confirmação.  A partir de 10 usamos a raíz quadrada da quantidade, SQRT(n), para não criar viés nessa qualificação:<br/> &nbsp; `CASE WHEN n<11 THEN n ELSE round(8+sqrt(n))::int END`.

Por fim o `idx_ref` é a lista de fontes onde a contabilização foi realizada. A lista usa os rótulos mnemônicos para não ocupar muito espaço no CSV (evitamos identificadores numéricos pois são poucas fontes e importante para o humano saber quais).

## Exemplo 1 - Ilustrativo
Usando o CNEFE de 2022 como fonte de evidência dos endereços.

<img width="840" alt="Relacionamentos entre elementos dos conjuntos C e E" src="https://github.com/user-attachments/assets/39fbb04a-13ad-4d97-9cb0-d713a30a1733" />

Por exemplo para AC temos os arquivos [`/data/AC/rio_branco.csv`](https://github.com/AddressForAll/CRP/blob/master/data/AC/rio_branco.csv) e [`/data/AC/mancio_lima.csv`](https://github.com/AddressForAll/CRP/blob/master/data/AC/mancio_lima.csv), e neles registraremos cada um dos relacionamentos da figura. Suponhamos que encontramos mais um endereço para o CRP "AC00-631" e mais 5 endereços para o CRP "AC80-000". Ficaria assim:

CRP|idx_confirm|idx_ref
----|----------|-----
AC00-631  | 1  | DNE02, CNF01
AC80-000  | 5 | DNE02, CNF01

Tabela simplificada dos rótulos de `idx_ref`: 
idx_ref | Descrição bibliográfica do conjunto de dados
--------|--------------
DNE01   | "Diretório Nacional de Endereços" (**DNE**) publicado em janeiro de 2025 pela Empresa Brasileira de Correios e Telégrafos (Correios), https://correios.com.br
DNE02   | "Diretório Nacional de Endereços" (**DNE**) publicado em junho de 2025 pela Empresa Brasileira de Correios e Telégrafos (Correios), https://correios.com.br
CNF01   | "Cadastro Nacional de Endereços para Fins Estatísticos" (**CNEFE**), relativo ao Censo de 2022, publicado em 2024 pelo Instituto Brasileiro de Geografia e Estatística (IBGE).

## Exemplo 2 - Usando SQL

A base do CNEFE possui ~107 milhões de endereços. Depois que removemos complemento e reunimos apenas distintos, são ~55 milhões, e estão na tabela `cnefe2022.enderecos_completos_distintos`. Buscando os CEPs da ilustração diretamente no CNEFE:

```sql
SELECT *,
       CASE WHEN n<11 THEN n
            ELSE round(8+sqrt(n))::int
       END AS idx_confirm
FROM (
 SELECT crp.from_cep(cep) as crp, count(*) n 
 FROM cnefe2022.enderecos_completos_distintos c
 WHERE cep IN (
    select crp.to_cep(x,true)
    from  unnest('{AC00-631,AC80-000,ZM1001-000,ZM1219-010}'::text[]) t(x)
    -- {69900631,69980000,01001000,01219010}
 )
 GROUP BY 1
) t2 ORDER BY 1
;
```

crp     |   n   | idx_confirm 
-----------|-------|-------------
AC80-000   | 22032 |         156
 ZM1001-000 |  3282 |          65
 ZM1219-010 |    43 |          15

&nbsp; Nota. Faltou contabilizar "AC00-631"... O mais próximo, e consistente com a versão vigente do DNE, é<br/> &nbsp; *"R. Alvorada, 152 • Bosque, Rio Branco • CRP AC00-664"*.

Na tabela percebemos que `id_confirm` suaviza a diferença entre os extremos de população. Outro  fator, até mais importante, que acarreta grandes diferença, é o uso, em algumas cidades, do final "000" como "CEP único". 

A contagem efetiva de diversas fontes pode ser realizada pela materialização das fontes. Exemplo:
```sql
CREATE TABLE crp.count_font AS
 SELECT crp, CASE WHEN n_tot<11 THEN n_tot ELSE round(8+sqrt(n_tot))::int END AS idx_confirm, fontes
 FROM (
  SELECT crp, SUM(n) as n_tot, ARRAY_AGG(DISTINCT fonte) AS fontes
  FROM (
   SELECT 'CNF01' as fonte, crp.from_cep(cep) AS crp, COUNT(*) n 
   FROM cnefe2022.enderecos_completos_distintos
   GROUP BY 1,2 ORDER BY 2

   UNION ALL 
   SELECT 'OSM05' as fonte, crp.from_cep(cep) AS crp, COUNT(*) n 
   FROM osm.enderecos_br
   GROUP BY 1,2 ORDER BY 2

   UNION ALL 
   ...
  ) all
  GROUP BY 1
 ) t2
 ORDER BY 1
;
```


