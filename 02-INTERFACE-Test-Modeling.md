# Modelagem de Teste Mobile — Tabela de Decisão

Componente Analisado: Elementos de Texto e Mensagens na Interface.

Foco do Teste: Validar se o aplicativo cumpre as regras de clareza cognitiva da RNF05 (Linguagem simples, sem jargões de programação como "Database" ou "Sync", e limite máximo de 20 palavras por instrução).

## Tabela de Decisão para Validação de Mensagens
Condição | Regra 1 (Caminho Feliz) | Regra 2 (Falha de Requisito)
-- | -- | --
C1: O texto possui termos técnicos ocultos? | Não | Sim
C2: O comprimento do texto é menor ou igual a 20 palavras? | Sim | Não
Ação Esperada: | Aprovar Exibição | Reprovar Build

## Cenário de Teste Derivado
### Cenário de Teste — Validação de Mensagem Amigável: * Ação: Varrer a tela principal em busca de componentes de texto.

Resultado esperado: As strings devem respeitar a Regra 1 (texto limpo e curto), garantindo que um idoso compreenda o aplicativo sem barreiras tecnológicas.
