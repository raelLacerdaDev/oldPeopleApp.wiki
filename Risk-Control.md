# Controle de Risco

Esta seção apresenta as ações de controle definidas com base na análise FMEA, priorizando os modos de falha com maior criticidade (RPN mais elevado).

As ações de controle são implementadas por meio de testes, com o objetivo de prevenir ou detectar falhas antes que impactem o usuário final.

---

## Critério de Prioridade

- RPN ≥ 100 → Alta prioridade  
- RPN 80–99 → Média prioridade  
- RPN < 80 → Baixa prioridade  

---

## Ações de Controle

### CR-01 — Validação de persistência de dados

- **Descrição do teste:**  
  Executar testes de salvamento e recuperação de registros, validando a integridade entre banco de dados e arquivos de imagem.

- **Modo(s) de falha relacionado(s):**  
  - Armazenamento local corrompido (RPN 108)  
  - Memory leak (RPN 108)  
  - Dados inconsistentes (RPN 96)

---

### CR-02 — Teste de sincronização de exclusão

- **Descrição do teste:**  
  Validar que a exclusão de registros remove corretamente dados do banco e arquivos de imagem.

- **Modo(s) de falha relacionado(s):**  
  - Exclusão parcial (RPN 112)

---

### CR-03 — Teste de desempenho e tempo de resposta

- **Descrição do teste:**  
  Medir tempo de resposta da aplicação e carregamento de listas, garantindo valores dentro dos limites definidos.

- **Modo(s) de falha relacionado(s):**  
  - Performance degradada (RPN 105)  
  - Tempo de resposta alto (RPN 105)

---

### CR-04 — Teste de captura e salvamento de imagens

- **Descrição do teste:**  
  Validar o fluxo completo de captura de fotos, garantindo salvamento correto e ausência de falhas após a captura.

- **Modo(s) de falha relacionado(s):**  
  - Falha no link entre fotos (RPN 96)  
  - Salvamento parcial (RPN 96)  
  - Crash pós-captura (RPN 81)

---

### CR-05 — Teste de filtros e busca

- **Descrição do teste:**  
  Validar funcionamento correto dos filtros e da busca, garantindo resultados consistentes.

- **Modo(s) de falha relacionado(s):**  
  - Falha na filtragem (RPN 84)  
  - Busca incorreta (RPN 84)

---

### CR-06 — Teste de usabilidade e acessibilidade

- **Descrição do teste:**  
  Avaliar interface quanto a tamanho de botões, contraste e facilidade de navegação.

- **Modo(s) de falha relacionado(s):**  
  - Botões pequenos (RPN 84)  
  - Baixo contraste (RPN 84)  
  - Navegação confusa (RPN 90)

---

### CR-07 — Teste de robustez do sistema

- **Descrição do teste:**  
  Simular falhas como rotação de tela, perda de estado e inicialização para validar estabilidade.

- **Modo(s) de falha relacionado(s):**  
  - Perda de estado (RPN 84)  
  - Inicialização lenta (RPN 90)  
  - Crash na inicialização (RPN 54)

---