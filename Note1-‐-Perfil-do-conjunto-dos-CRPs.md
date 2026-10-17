Conforme foi lembrado na [modelagem dos conjuntos](https://github.com/AddressForAll/CRP/wiki/Modelagem-dos-conjuntos), o único que pode ser analisado item a item, com mais detalhe, é o conjunto *C* de todos dos CRPs, por ser bem definido. 

A tipologia de CRPs também foi definida com precisão, ver ... 

A seguir analisaremos o perfil do conjunto *C* dos CRPs com relação ao tipo e ao prefixo:
* Prefixo: por definição o CRP começa com duas letras, podemos então destacá-las, e definir a cada prefixo um subconjunto de *C* relativo àquele prefixo. Chamaremos esse prefixo de duas letras de *CRP2*.
* Tipo: mapeamos os "tipos de CEP" nos "tipos de CPR", devido à relação direta 1-1 entre eles. Cada CRP foi classificado com um elemento do conjunto de tipos. <br>**tipo_crp**={CAIXA_POSTAL, GRANDE_USUARIO, LOCALIDADE, LOGRADOURO-ABRANGENCIA_NUMERICA, LOGRADOURO-SECCIONADO_EXPLICITO, LOGRADOURO-SIMPLES, UNIDADE_OPERACIONAL}.

## Perfil volumétrico do CRP2 
Total de CRPs por prefixo.
```sql
WITH t AS (
  SELECT COUNT(*) n_tot FROM cep_tipologia
) 
SELECT crp2,
       CASE WHEN n<10 THEN '0%' ELSE round(100.0*n/n_tot,3)::text||'%' END AS n_perc,
       n  
FROM (
  select substring(crp.from_cep(cep),1,2) as crp2,  count(*) n
  from cep_tipologia group by 1, order by 1
) profile, t;
```
Abaixo os "top 7" com mais de 5%.

crp2 | n_perc |   n    
------|--------|--------
SP   | 22.0%  | 353742
 MG   | 9.7%   | 154916
 ZM   | 7.8%   | 125487
 RJ   | 7.4%   | 118557
 PR   | 6.1%   |  98688
 GO   | 6.1%   |  98396
 BA   | 5.5%   |  87792

Abaixo todos, ordenados por crp2:

crp2 | n_perc |   n    
------|--------|--------
AC   | 0.3%   |   4609
 AL   | 0.9%   |  13823
 AM   | 1.3%   |  20273
 AP   | 0.2%   |   3212
 BA   | 5.5%   |  87792
 CE   | 2.7%   |  42561
 DF   | 2.3%   |  37060
 ES   | 2.2%   |  36084
 GO   | 6.1%   |  98396
 MA   | 1.3%   |  20897
 MG   | 9.7%   | 154916
 MS   | 1.7%   |  26725
 MT   | 1.7%   |  27531
 PA   | 2.4%   |  38305
 PB   | 1.2%   |  18499
 PE   | 4.5%   |  72661
 PI   | 0.9%   |  14202
 PR   | 6.1%   |  98688
 RJ   | 7.4%   | 118557
 RN   | 1.1%   |  17302
 RO   | 0.8%   |  12377
 RR   | 0.2%   |   3083
 RS   | 4.5%   |  71978
 SC   | 3.8%   |  60556
 SE   | 0.7%   |  11714
 SP   | 22.0%  | 353742
 TO   | 0.9%   |  14106
 ZM   | 7.8%   | 125487

## Perfil de CRP2 por tipo de CEP
A consulta abaixo permite avaliar a distribuição dos tipos de CEP da base dos correios de 2026. 

```sql
WITH t AS (
  SELECT COUNT(*) n_tot FROM cep_tipologia
) 
SELECT crp2, tipo_cep,
       CASE WHEN n<10 THEN '0%' ELSE round(100.0*n/n_tot,3)::text||'%' END AS n_perc,
       n  
FROM (
  select substring(crp.from_cep(cep),1,2) as crp2, tipo_cep, count(*) n
  from cep_tipologia group by 1,2 order by 1,2
) profile, t;
```

Aqui um resumo dos "top 20 percentuais", todos os superiores a 1%:

crp2 |            tipo_cep             | n_perc  |   n    
------|---------------------------------|---------|--------
SP   | LOGRADOURO-SIMPLES              | 17.896% | 287256
 MG   | LOGRADOURO-SIMPLES              | 7.856%  | 126103
 ZM   | LOGRADOURO-SIMPLES              | 6.982%  | 112070
 RJ   | LOGRADOURO-SIMPLES              | 6.746%  | 108284
 GO   | LOGRADOURO-SIMPLES              | 5.200%  |  83471
 PR   | LOGRADOURO-SIMPLES              | 5.027%  |  80697
 BA   | LOGRADOURO-SIMPLES              | 4.668%  |  74926
 PE   | LOGRADOURO-SIMPLES              | 4.218%  |  67702
 RS   | LOGRADOURO-SIMPLES              | 3.496%  |  56112
 SC   | LOGRADOURO-SIMPLES              | 3.024%  |  48546
 DF   | LOGRADOURO-SIMPLES              | 2.221%  |  35652
 PA   | LOGRADOURO-SIMPLES              | 2.212%  |  35504
 CE   | LOGRADOURO-SIMPLES              | 2.057%  |  33019
 SP   | LOGRADOURO-ABRANGENCIA_NUMERICA | 2.011%  |  32285
 ES   | LOGRADOURO-SIMPLES              | 1.988%  |  31918
 SP   | LOGRADOURO-SECCIONADO_EXPLICITO | 1.829%  |  29355
 MT   | LOGRADOURO-SIMPLES              | 1.289%  |  20693
 MS   | LOGRADOURO-SIMPLES              | 1.229%  |  19724
 AM   | LOGRADOURO-SIMPLES              | 1.178%  |  18915
 MA   | LOGRADOURO-SIMPLES              | 1.118%  |  17938

Abaixo a listagem completa, ordenada por CRP2 e tipo:

crp2 |            tipo_cep             | n_perc  |   n    
------|---------------------------------|---------|--------
AC   | GRANDE_USUARIO                  | 0.002%  |     39
AC   | LOCALIDADE                      | 0.002%  |     32
 AC   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0%      |      4
 AC   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.038%  |    614
 AC   | LOGRADOURO-SIMPLES              | 0.242%  |   3885
 AC   | UNIDADE_OPERACIONAL             | 0.002%  |     35
 AL   | CAIXA_POSTAL                    | 0.001%  |     21
 AL   | GRANDE_USUARIO                  | 0.010%  |    160
 AL   | LOCALIDADE                      | 0.016%  |    255
 AL   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.045%  |    716
 AL   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.043%  |    683
 AL   | LOGRADOURO-SIMPLES              | 0.738%  |  11842
 AL   | UNIDADE_OPERACIONAL             | 0.009%  |    146
 AM   | CAIXA_POSTAL                    | 0.002%  |     26
 AM   | GRANDE_USUARIO                  | 0.009%  |    150
 AM   | LOCALIDADE                      | 0.009%  |    138
 AM   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.008%  |    134
 AM   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.050%  |    805
 AM   | LOGRADOURO-SIMPLES              | 1.178%  |  18915
 AM   | UNIDADE_OPERACIONAL             | 0.007%  |    105
 AP   | CAIXA_POSTAL                    | 0%      |      3
 AP   | GRANDE_USUARIO                  | 0.003%  |     53
 AP   | LOCALIDADE                      | 0.003%  |     45
 AP   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.008%  |    129
 AP   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.017%  |    265
 AP   | LOGRADOURO-SIMPLES              | 0.168%  |   2691
 AP   | UNIDADE_OPERACIONAL             | 0.002%  |     26
 BA   | CAIXA_POSTAL                    | 0.008%  |    135
 BA   | GRANDE_USUARIO                  | 0.070%  |   1121
 BA   | LOCALIDADE                      | 0.055%  |    881
 BA   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.476%  |   7644
 BA   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.143%  |   2298
 BA   | LOGRADOURO-SIMPLES              | 4.668%  |  74926
 BA   | UNIDADE_OPERACIONAL             | 0.049%  |    787
 CE   | CAIXA_POSTAL                    | 0.009%  |    152
 CE   | GRANDE_USUARIO                  | 0.021%  |    344
 CE   | LOCALIDADE                      | 0.051%  |    818
 CE   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.116%  |   1857
 CE   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.351%  |   5640
 CE   | LOGRADOURO-SIMPLES              | 2.057%  |  33019
 CE   | UNIDADE_OPERACIONAL             | 0.046%  |    731
 DF   | CAIXA_POSTAL                    | 0.005%  |     76
 DF   | GRANDE_USUARIO                  | 0.066%  |   1060
 DF   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.001%  |     21
 DF   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.007%  |    118
 DF   | LOGRADOURO-SIMPLES              | 2.221%  |  35652
 DF   | UNIDADE_OPERACIONAL             | 0.008%  |    133
 ES   | CAIXA_POSTAL                    | 0.006%  |    101
 ES   | GRANDE_USUARIO                  | 0.027%  |    437
 ES   | LOCALIDADE                      | 0.015%  |    238
 ES   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.099%  |   1583
 ES   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.088%  |   1416
 ES   | LOGRADOURO-SIMPLES              | 1.988%  |  31918
 ES   | UNIDADE_OPERACIONAL             | 0.024%  |    391
 GO   | CAIXA_POSTAL                    | 0.001%  |     11
 GO   | GRANDE_USUARIO                  | 0.036%  |    581
 GO   | LOCALIDADE                      | 0.023%  |    363
 GO   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.808%  |  12971
 GO   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.035%  |    561
 GO   | LOGRADOURO-SIMPLES              | 5.200%  |  83471
 GO   | UNIDADE_OPERACIONAL             | 0.027%  |    438
 MA   | CAIXA_POSTAL                    | 0.001%  |     19
 MA   | GRANDE_USUARIO                  | 0.057%  |    922
 MA   | LOCALIDADE                      | 0.017%  |    265
 MA   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.084%  |   1351
 MA   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.007%  |    106
 MA   | LOGRADOURO-SIMPLES              | 1.118%  |  17938
 MA   | UNIDADE_OPERACIONAL             | 0.018%  |    296
 MG   | CAIXA_POSTAL                    | 0.007%  |    119
 MG   | GRANDE_USUARIO                  | 0.109%  |   1753
 MG   | LOCALIDADE                      | 0.096%  |   1543
 MG   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.716%  |  11488
 MG   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.726%  |  11651
 MG   | LOGRADOURO-SIMPLES              | 7.856%  | 126103
 MG   | UNIDADE_OPERACIONAL             | 0.141%  |   2259
 MS   | CAIXA_POSTAL                    | 0.002%  |     27
 MS   | GRANDE_USUARIO                  | 0.028%  |    446
 MS   | LOCALIDADE                      | 0.008%  |    133
 MS   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.177%  |   2839
 MS   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.208%  |   3337
 MS   | LOGRADOURO-SIMPLES              | 1.229%  |  19724
 MS   | UNIDADE_OPERACIONAL             | 0.014%  |    219
 MT   | CAIXA_POSTAL                    | 0.002%  |     36
 MT   | GRANDE_USUARIO                  | 0.027%  |    433
 MT   | LOCALIDADE                      | 0.019%  |    297
 MT   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.113%  |   1815
 MT   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.248%  |   3980
 MT   | LOGRADOURO-SIMPLES              | 1.289%  |  20693
 MT   | UNIDADE_OPERACIONAL             | 0.017%  |    277
 PA   | CAIXA_POSTAL                    | 0.001%  |     20
 PA   | GRANDE_USUARIO                  | 0.027%  |    427
 PA   | LOCALIDADE                      | 0.021%  |    340
 PA   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.011%  |    182
 PA   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.100%  |   1606
 PA   | LOGRADOURO-SIMPLES              | 2.212%  |  35504
 PA   | UNIDADE_OPERACIONAL             | 0.014%  |    226
 PB   | CAIXA_POSTAL                    | 0%      |      9
 PB   | GRANDE_USUARIO                  | 0.021%  |    336
 PB   | LOCALIDADE                      | 0.018%  |    284
 PB   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.114%  |   1837
 PB   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.032%  |    508
 PB   | LOGRADOURO-SIMPLES              | 0.943%  |  15131
 PB   | UNIDADE_OPERACIONAL             | 0.025%  |    394
 PE   | CAIXA_POSTAL                    | 0.009%  |    149
 PE   | GRANDE_USUARIO                  | 0.042%  |    673
 PE   | LOCALIDADE                      | 0.027%  |    440
 PE   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.020%  |    321
 PE   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.179%  |   2873
 PE   | LOGRADOURO-SIMPLES              | 4.218%  |  67702
 PE   | UNIDADE_OPERACIONAL             | 0.031%  |    503
 PI   | CAIXA_POSTAL                    | 0.003%  |     43
 PI   | GRANDE_USUARIO                  | 0.027%  |    432
 PI   | LOCALIDADE                      | 0.014%  |    222
 PI   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.069%  |   1114
 PI   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.057%  |    908
 PI   | LOGRADOURO-SIMPLES              | 0.699%  |  11225
 PI   | UNIDADE_OPERACIONAL             | 0.016%  |    258
 PR   | CAIXA_POSTAL                    | 0.020%  |    328
 PR   | GRANDE_USUARIO                  | 0.064%  |   1031
 PR   | LOCALIDADE                      | 0.061%  |    983
 PR   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.242%  |   3882
 PR   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.671%  |  10777
 PR   | LOGRADOURO-SIMPLES              | 5.027%  |  80697
 PR   | UNIDADE_OPERACIONAL             | 0.062%  |    990
 RJ   | CAIXA_POSTAL                    | 0.011%  |    169
 RJ   | GRANDE_USUARIO                  | 0.072%  |   1158
 RJ   | LOCALIDADE                      | 0.011%  |    177
 RJ   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.158%  |   2532
 RJ   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.339%  |   5438
 RJ   | LOGRADOURO-SIMPLES              | 6.746%  | 108284
 RJ   | UNIDADE_OPERACIONAL             | 0.050%  |    799
 RN   | CAIXA_POSTAL                    | 0.005%  |     81
 RN   | GRANDE_USUARIO                  | 0.017%  |    280
 RN   | LOCALIDADE                      | 0.012%  |    191
 RN   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.041%  |    666
 RN   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.026%  |    419
 RN   | LOGRADOURO-SIMPLES              | 0.960%  |  15408
 RN   | UNIDADE_OPERACIONAL             | 0.016%  |    257
 RO   | CAIXA_POSTAL                    | 0.001%  |     19
 RO   | GRANDE_USUARIO                  | 0.006%  |     91
 RO   | LOCALIDADE                      | 0.007%  |    106
 RO   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.005%  |     86
 RO   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.463%  |   7436
 RO   | LOGRADOURO-SIMPLES              | 0.283%  |   4550
 RO   | UNIDADE_OPERACIONAL             | 0.006%  |     89
 RR   | GRANDE_USUARIO                  | 0.001%  |     18
 RR   | LOCALIDADE                      | 0.002%  |     26
 RR   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0%      |      4
 RR   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.031%  |    491
 RR   | LOGRADOURO-SIMPLES              | 0.157%  |   2523
 RR   | UNIDADE_OPERACIONAL             | 0.001%  |     21
 RS   | CAIXA_POSTAL                    | 0.013%  |    211
 RS   | GRANDE_USUARIO                  | 0.048%  |    776
 RS   | LOCALIDADE                      | 0.077%  |   1229
 RS   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.180%  |   2894
 RS   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.612%  |   9818
 RS   | LOGRADOURO-SIMPLES              | 3.496%  |  56112
 RS   | UNIDADE_OPERACIONAL             | 0.058%  |    938
 SC   | CAIXA_POSTAL                    | 0.002%  |     29
 SC   | GRANDE_USUARIO                  | 0.045%  |    728
 SC   | LOCALIDADE                      | 0.024%  |    379
 SC   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.127%  |   2046
 SC   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.514%  |   8245
 SC   | LOGRADOURO-SIMPLES              | 3.024%  |  48546
 SC   | UNIDADE_OPERACIONAL             | 0.036%  |    583
 SE   | CAIXA_POSTAL                    | 0%      |      6
 SE   | GRANDE_USUARIO                  | 0.009%  |    146
 SE   | LOCALIDADE                      | 0.005%  |     77
 SE   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.004%  |     65
 SE   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.051%  |    822
 SE   | LOGRADOURO-SIMPLES              | 0.652%  |  10472
 SE   | UNIDADE_OPERACIONAL             | 0.008%  |    126
 SP   | CAIXA_POSTAL                    | 0.011%  |    176
 SP   | GRANDE_USUARIO                  | 0.196%  |   3141
 SP   | LOCALIDADE                      | 0.005%  |     80
 SP   | LOGRADOURO-ABRANGENCIA_NUMERICA | 2.011%  |  32285
 SP   | LOGRADOURO-SECCIONADO_EXPLICITO | 1.829%  |  29355
 SP   | LOGRADOURO-SIMPLES              | 17.896% | 287256
 SP   | UNIDADE_OPERACIONAL             | 0.090%  |   1449
 TO   | CAIXA_POSTAL                    | 0%      |      3
 TO   | GRANDE_USUARIO                  | 0.012%  |    194
 TO   | LOCALIDADE                      | 0.011%  |    174
 TO   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.001%  |     24
 TO   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.004%  |     59
 TO   | LOGRADOURO-SIMPLES              | 0.839%  |  13467
 TO   | UNIDADE_OPERACIONAL             | 0.012%  |    185
 ZM   | CAIXA_POSTAL                    | 0.005%  |     86
 ZM   | GRANDE_USUARIO                  | 0.301%  |   4831
 ZM   | LOCALIDADE                      | 0.001%  |     10
 ZM   | LOGRADOURO-ABRANGENCIA_NUMERICA | 0.044%  |    709
 ZM   | LOGRADOURO-SECCIONADO_EXPLICITO | 0.433%  |   6945
 ZM   | LOGRADOURO-SIMPLES              | 6.982%  | 112070
 ZM   | UNIDADE_OPERACIONAL             | 0.052%  |    836


