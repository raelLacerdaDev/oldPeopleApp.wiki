# Modelagem de Teste Mobile — Particionamento de Equivalência
Componente Analisado: Elementos de Texto da Interface (Títulos, Instruções e Botões).

Foco do Teste: Garantir que o aplicativo cumpre os requisitos de acessibilidade visual para idosos (RNF02 - Fonte mínima de 18pt) e clareza cognitiva (RNF05 - Mensagens simples com menos de 20 palavras e sem jargões técnicos).
### Partições de Equivalência — Tamanho da Fonte (Acessibilidade)

Índice | Partição Analisada | Estado da Interface | Comportamento Esperado
-- | -- | -- | --
P1 | Texto Válido / Acessível | Elementos de texto renderizados com tamanho $\ge$ 18pt | Interface aprovada para leitura do idoso
P2 | Texto Inválido / Inacessível | Elementos de texto renderizados com tamanho < 18pt | Interface reprovada (Falha de acessibilidade)

## Casos de Teste Derivados
### CT01 — Validação de Acessibilidade Visual:

Ação: Validar as propriedades do botão principal "Object Photo".

Resultado esperado: O tamanho da fonte do elemento deve ser igual ou superior a 18pt.

Resultado esperado: Categoria cadastrada com sucesso.