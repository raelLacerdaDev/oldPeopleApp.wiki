A matriz de rastreabilidade deve:

Ter uma linha para cada teste
Ter uma coluna para cada requisito (R#x) e modo de falha (F#x)
Indicar, em cada célula, o estado do teste em relação ao requisito ou modo de falha
Os testes representados na matriz devem incluir:

Testes de aceite (relacionados aos requisitos)
Testes de controle de falha (relacionados aos modos de falha)O grupo deve atribuir índices únicos para:

Cada teste de aceite (ex: T1, T2…)
Cada teste de controle de falha (ex: TF1, TF2…)
Cada requisito (R1, R2…)
Cada modo de falha (F1, F2…)
Estados dos testes:

P: Pendente
C: Em construção
I: Implementado
A: Aprovado
R: Reprovado
-: Não se aplica
Exemplo:
<html>
<body>
<!--StartFragment-->
Teste | R1 | R2 | R3 | F1 | F2 | F3
-- | -- | -- | -- | -- | -- | --
T1 | A | - | - | A | - | -
T2 | - | C | - | - | C | -
TF1 | - | - | - | P | - | P
TF2 | - | - | - | - | - | R

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

A matriz de rastreabilidade deve:

5 testes de aceite por integrante integrante do grupo
5 testes de controle de falha por integrante do grupo