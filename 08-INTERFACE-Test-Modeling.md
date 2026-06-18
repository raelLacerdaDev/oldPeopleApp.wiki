# Descrição da Feature - Navegação Simplificada na Tela Inicial (UI)

## Descrição
Esta seção cobre o teste End-to-End (E2E) da interface de usuário (UI) do aplicativo (desenvolvido em Kotlin Multiplatform / Jetpack Compose). O foco é validar que a tela inicial não expõe mecanismos de navegação ocultos ou complexos — menus "hambúrguer", gavetas de navegação (drawers), abas ou carrosséis de rolagem infinita — conforme exigido por **RNF04 - Simplicidade de Navegação** e fundamentado em **BR-06**.

* **Tecnologia de Teste:** Robot Framework + AppiumLibrary
* **Estado Analisado:** `CreationFlowStep.NONE` (Home)
* **Elementos Verificados (Ausência):** ícone/`content-desc` de menu ou gaveta de navegação, classes `DrawerLayout`, `NavigationView`, `TabLayout`, `ViewPager`, `HorizontalScrollView`
* **Elemento de Controle (Presença):** título "Welcome!" confirmando que a Home foi carregada antes das verificações de ausência.

# Modelagem de Testes - UI (Navegação Simplificada)

## Tabela de Decisão para Validação de Navegação

Condição | Regra 1 (Caminho Feliz) | Regra 2 (Falha de Requisito)
-- | -- | --
C1: A tela inicial possui ícone ou gaveta de menu hambúrguer? | Não | Sim
C2: A tela inicial possui abas (`TabLayout`) ou carrossel de rolagem infinita (`ViewPager`/`HorizontalScrollView`)? | Não | Sim
Ação Esperada: | Aprovar Interface | Reprovar Build

## Casos de Teste Derivados

| ID | Cenário de Teste | Pré-condição | Ação do Usuário (Navegação) | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CT-08** | Validar ausência de menu hambúrguer e navegação simplificada na Home | Aplicativo aberto na tela inicial, carregamento finalizado. | Nenhuma ação de navegação; varredura da árvore de elementos da tela inicial. | Não há ícone/gaveta de menu, nem elementos de `DrawerLayout`, `NavigationView`, `TabLayout`, `ViewPager` ou `HorizontalScrollView` na Home. |
