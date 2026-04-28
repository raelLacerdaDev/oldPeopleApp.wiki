# Plano de Qualidade

Fundamentado no modelo de qualidade do produto definido na **ISO/IEC 25010** (2011).

Este plano define os atributos de qualidade relevantes para o **oldPeopleApp** — aplicativo móvel offline para registro visual de localização de objetos por idosos —, com metas, métricas, ferramentas e metodologia de validação.

---

## 1. Índice Pretendido para os Atributos de Qualidade

Os atributos de qualidade são avaliados com base nas suas **subcaracterísticas mensuráveis**, conforme o modelo da :contentReference[oaicite:1]{index=1}.

O índice de cada atributo é calculado como a **média ponderada das suas subcaracterísticas**.  
O índice geral do sistema é obtido pela soma ponderada dos atributos.

**Meta geral do projeto**: ≥ **85%** de conformidade agregada.

| Atributo de Qualidade | Subcaracterísticas Avaliadas                                                                 | Peso no Índice Geral |
|----------------------|----------------------------------------------------------------------------------------------|----------------------|
| Usabilidade          | Accessibility, Operability, User Error Protection, Learnability                              | 35%                 |
| Adequação Funcional  | Functional Completeness, Functional Correctness                                               | 20%                 |
| Eficiência de Desempenho | Time Behaviour, Resource Utilization                                                      | 15%                 |
| Confiabilidade       | Recoverability, Fault Tolerance                                                               | 10%                 |
| Segurança            | Confidentiality                                                                              | 10%                 |
| Manutenibilidade     | Modifiability, Testability                                                                    | 5%                  |
| Portabilidade        | Installability                                                                                | 5%                  |

**Índice Geral Pretendido**: ≥ **85%**

---

## 2. Identificação dos Atributos Relevantes e Justificativa

Selecionados com base no escopo (foco em idosos, operação offline, acessibilidade cognitiva/motora, privacidade LGPD) e nas regras de negócio (BR-01 a BR-20).

- **Usabilidade** (especialmente **Accessibility**)  
  Justificativa: Público-alvo >60 anos com presbiopia e declínio de memória (personas Antônio e Roberta). BR-05 (tipografia ≥18pt, contraste ≥4.5:1 WCAG AA), BR-06 (navegação ≤3 telas, botões ≥48x48dp), BR-08 (textos ≤20 palavras). User Stories 1–5 exigem simplicidade extrema.

- **Functional Suitability**  
  Justificativa: Deve cobrir 100% do fluxo pareado de fotos (BR-09), armazenamento local (BR-13) e filtros por categoria (User Story 2). Falha nisso compromete o objetivo de autonomia.

- **Performance Efficiency**  
  Justificativa: Operação 100% offline (BR-01, BR-13), lista carrega <3s (BR-14), limite de 100 registros (BR-12). Evita frustração em dispositivos mais antigos.

- **Reliability**  
  Justificativa: Dados locais não podem ser perdidos (BR-15, BR-19). App deve recuperar pares de fotos mesmo após fechamento forçado ou crash.

- **Security**  
  Justificativa: Nenhum dado sai do dispositivo (BR-14, BR-15, LGPD). BR-02 proíbe funcionalidades sociais/compartilhamento.

- **Maintainability**  
  Justificativa: BR-19 exige compatibilidade retroativa e adição de features sem complicar a interface.

- **Portability**  
  Justificativa: App móvel seguindo guidelines Android/iOS (BR-05/BR-06). Instalação fácil em smartphones/tablets comuns de idosos.

**Atributos não selecionados** (ex.: Compatibility): irrelevantes por ser app standalone/offline sem integração externa.

---

## 3. Metas Quantitativas por Subcaracterística de Qualidade

As metas abaixo estão definidas no nível das **subcaracterísticas** do modelo de qualidade da :contentReference[oaicite:0]{index=0}, por serem diretamente mensuráveis. As características (ex.: Usabilidade, Confiabilidade) são utilizadas como agrupadores.

### Usabilidade

- **Acessibilidade (Accessibility)**  
  - Taxa de conformidade WCAG AA = **100%** (contraste e alvos de toque)  
  - Tamanho mínimo de tipografia ≥ **18pt**

- **Operabilidade (Operability)**  
  - Taxa de sucesso na execução do fluxo principal ≥ **90%**

- **Proteção contra Erros do Usuário (User Error Protection)**  
  - Taxa de erro do usuário ≤ **10%**  
  - Taxa de exclusões com confirmação dupla = **100%** (BR-03)

- **Capacidade de Aprendizado (Learnability)**  
  - SUS (System Usability Scale) ≥ **80**  
  - Tempo para registro de objeto ≤ **60 segundos** (BR-17)  
  - Tempo para execução do primeiro fluxo sem auxílio ≤ **2 minutos**

---

### Adequação Funcional (Functional Suitability)

- **Completude Funcional (Functional Completeness)**  
  - Taxa de implementação de User Stories = **100%** (conforme Documento de Visão)

- **Correção Funcional (Functional Correctness)**  
  - Taxa de registros incompletos ou órfãos = **0%** (BR-09)

---

### Eficiência de Desempenho (Performance Efficiency)

- **Comportamento em Relação ao Tempo (Time Behaviour)**  
  - Tempo de carregamento da listagem ≤ **3 segundos**  
  - Tempo de captura/refazer ≤ **10 segundos**

- **Utilização de Recursos (Resource Utilization)**  
  - Uso de memória RAM ≤ **50 MB** (com até 100 pares de fotos — BR-12)

---

### Confiabilidade (Reliability)

- **Recuperabilidade (Recoverability)**  
  - Taxa de preservação de pares de fotos após fechamento forçado = **100%** (em 10 ciclos)

- **Tolerância a Falhas (Fault Tolerance)**  
  - Tempo de recuperação após falha (crash) ≤ **5 segundos**

---

### Segurança (Security)

- **Confidencialidade (Confidentiality)**  
  - Volume de dados enviados externamente = **0%** (BR-16)

---

### Manutenibilidade (Maintainability)

- **Modificabilidade (Modifiability)**  
  - Tempo médio para adição de nova categoria ≤ **2 horas**

- **Testabilidade (Testability)**  
  - Cobertura de testes unitários ≥ **80%** (lógica de persistência local)

---

### Portabilidade (Portability)

- **Instalabilidade (Installability)**  
  - Taxa de sucesso na instalação e execução = **100%**  
  - Dispositivos alvo: Android 10+ e iOS 14+

---

## 4. Metodologia para Validação do Índice Obtido

1. Coleta de dados via testes (manuais + ferramentas automáticas simples).  
2. Cálculo por subcaracterística (ex.: % de itens WCAG atendidos).  
3. Média ponderada por atributo.  
4. Índice geral = soma (índice_atributo × peso).  
5. Validação final: relatório com evidências (screenshots, logs, planilhas) entregue no final da disciplina. Se <85%, iterar a interface (BR-17 e User Stories).  
6. Revisão por pares do grupo + professor.

### Métodos profissionais recomendados, mas inviáveis na disciplina (e como seriam em cenário real)

<details>
<summary>Clique para expandir métodos profissionais (não executados no projeto acadêmico)</summary>

- **Testes automatizados em escala com 50+ idosos + eye-tracking** (ex.: Tobii)  
  Inviável: falta de laboratório e recrutamento.  
  **Em real**: contratar empresa de UX especializada (ex.: UserZoom ou Lab de Acessibilidade) com painel de idosos reais.

- **Auditoria de segurança enterprise** (OWASP ZAP full + pentest externo)  
  Inviável: custo e ambiente acadêmico.  
  **Em real**: contratar auditoria certificada LGPD + relatório de vulnerabilidades.

- **Testes de performance em dispositivos variados** (JMeter/Appium em CI/CD)  
  Inviável: sem pipeline pago.  
  **Em real**: integrar no GitHub Actions + farm de dispositivos físicos.

- **Análise estática avançada** (SonarQube Enterprise + dívida técnica)  
  Inviável na disciplina.  
  **Em real**: configurar SonarCloud (gratuito) com regras padrão + checklist manual WCAG.

</details>

---

## 5. Descrição das Métricas Utilizadas

- **Acessibilidade**:  
  Percentual de conformidade com diretrizes WCAG (razão de contraste, tamanho de alvos de toque em dp).

- **Operabilidade**:  
  Taxa de sucesso na execução do fluxo principal; tempo de execução da tarefa (cronometrado).

- **Proteção contra Erros do Usuário**:  
  Taxa de erro em tarefas; frequência de acionamento de confirmações.

- **Capacidade de Aprendizado**:  
  Resultado do questionário SUS (10 perguntas); tempo para execução sem auxílio.

- **Completude Funcional**:  
  Percentual de User Stories implementadas em relação ao planejado.

- **Correção Funcional**:  
  Percentual de registros válidos no banco local; taxa de casos de teste aprovados.

- **Comportamento em Relação ao Tempo**:  
  Tempo de resposta da interface (cronômetro / profiler).

- **Utilização de Recursos**:  
  Monitoramento de uso de CPU e memória (Android Profiler / Xcode Instruments).

- **Recuperabilidade**:  
  Percentual de integridade dos dados após interrupções forçadas.

- **Confidencialidade**:  
  Volume de tráfego de saída detectado (inspeção de rede / Wireshark).

- **Modificabilidade**:  
  Tempo técnico necessário para implementação de alterações (horas).

- **Testabilidade**:  
  Percentual de cobertura de código por testes automatizados.

- **Instalabilidade**:  
  Taxa de sucesso na instalação do aplicativo (.apk / .ipa) em diferentes dispositivos.

---

## 6. Ferramentas ou Procedimentos de Medição

- **Usabilidade/Acessibilidade**: Google Accessibility Scanner, WAVE, Contrast Checker (WebAIM), testes manuais com ≥5 idosos (BR-17), cronômetro.  
- **Performance**: Android Studio Profiler, Xcode Instruments, Appium (automação básica de tempo).  
- **Functional Suitability/Reliability**: Testes manuais + planilha de casos (Google Sheets/Excel); queries SQLite para integridade.  
- **Security**: Wireshark (inspeção de tráfego), verificação manual de código (sem Firebase/Cloud).  
- **Maintainability/Portability**: Git diff + testes em emuladores (Android Studio) e dispositivos reais (ex.: iPhone 16, Galaxy S series).  
- **Geral**: Relatório consolidado em Markdown + screenshots no repositório (pasta `/docs/qualidade/`).

Todos os dados de medição serão armazenados no repositório GitHub.  
O plano será revisado após cada iteração de testes com usuários reais.

**Referência**: [ISO/IEC 25010](https://iso25000.com/index.php/en/iso-25000-standards/iso-25010)

---