# Descrição da Feature - Listagem Inicial em Ordem Cronológica Reversa (UI)

## Descrição
Esta seção cobre o teste End-to-End (E2E) da interface de usuário (UI) do aplicativo (desenvolvido em Kotlin Multiplatform / Jetpack Compose). O foco é validar que a tela inicial (`CreationFlowStep.NONE`) exibe todos os registros salvos (pares de fotos) ordenados do mais recente para o mais antigo, conforme exigido por **RF03 - Listagem Inicial** e fundamentado em **BR-14**.

* **Tecnologia de Teste:** Robot Framework + AppiumLibrary
* **Estado Analisado:** `CreationFlowStep.NONE` (Home), lista (`LazyColumn`) de `MemoryCard`
* **Fonte de Dados:** `MemoryDao.getAllMemoriesOrderedByCreationDateDesc()` — `SELECT * FROM tb_memory ORDER BY creationDate DESC`
* **Elementos Chave (Locators):** `TextView` com o texto da data formatada (`"MM/DD/YYYY at HH:MM"`), exibido em cada `MemoryCard` abaixo do rótulo "Memory saved on:".

# Modelagem de Testes - UI (Listagem Inicial)

## Partições de Equivalência — Ordem de Exibição

Índice | Partição Analisada | Estado dos Dados | Comportamento Esperado
-- | -- | -- | --
P1 | Lista Ordenada Corretamente | Registros com `creationDate` distintos, exibidos do mais recente ao mais antigo | Interface aprovada (ordem cronológica reversa respeitada)
P2 | Lista Desordenada | Algum registro mais antigo aparece antes de um mais recente | Interface reprovada (falha de requisito RF03/BR-14)

## Casos de Teste Derivados

A matriz abaixo descreve o cenário de validação da ordenação na tela inicial.

| ID | Cenário de Teste | Pré-condição | Ação do Usuário (Navegação) | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CT-07** | Listar registros em ordem cronológica reversa | Aplicativo aberto na tela inicial, com 2 ou mais registros salvos com datas de criação distintas. | Nenhuma ação de navegação; apenas leitura da lista renderizada na Home. | Cada card exibe a data "Memory saved on:" e os cards aparecem ordenados do mais recente para o mais antigo (item N ≥ item N+1 cronologicamente). |
