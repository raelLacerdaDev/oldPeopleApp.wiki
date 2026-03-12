# Plano de Qualidade

Fundamentado no modelo de qualidade do produto definido na **ISO/IEC 25010** (2011).

Este plano define os atributos de qualidade relevantes para o **oldPeopleApp** — aplicativo móvel offline para registro visual de localização de objetos por idosos —, com metas, métricas, ferramentas e metodologia de validação.

---

## 1. Índice Pretendido para os Atributos de Qualidade Relevantes

O índice é calculado em escala de **0 a 100%** por atributo (média ponderada das subcaracterísticas mensuráveis).  
**Meta geral do projeto**: ≥ **85%** de conformidade agregada.

| Atributo de Qualidade (ISO 25010) | Subcaracterísticas Prioritárias                          | Índice Pretendido | Peso no Índice Geral |
|-----------------------------------|-----------------------------------------------------------|-------------------|----------------------|
| Usabilidade                      | Accessibility, Operability, User Error Protection, Learnability | 95%              | 35%                 |
| Functional Suitability           | Functional Completeness, Functional Correctness, Functional Appropriateness | 90%              | 20%                 |
| Performance Efficiency           | Time Behaviour, Resource Utilization                     | 90%              | 15%                 |
| Reliability                      | Availability, Recoverability, Fault Tolerance            | 85%              | 10%                 |
| Security                         | Confidentiality, Integrity                               | 95%              | 10%                 |
| Maintainability                  | Modifiability, Testability                               | 80%              | 5%                  |
| Portability                      | Adaptability, Installability                             | 85%              | 5%                  |

**Índice Geral Pretendido**: ≥ **85%** (média ponderada).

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

## 3. Metas Quantitativas / Critérios Mensuráveis por Atributo

- **Usabilidade**  
  SUS score ≥ **80**; 100% conformidade WCAG AA; tempo médio para registrar objeto ≤ **60s** (BR-17); taxa de erro ≤ **10%**.

- **Functional Suitability**  
  100% das User Stories implementadas e aceitas; **0%** de registros incompletos (BR-09); cobertura funcional 100% via testes manuais.

- **Performance Efficiency**  
  Tempo de listagem ≤ **3s**; uso de memória ≤ **50MB** (com 100 pares); tempo de captura/refazer ≤ **10s**.

- **Reliability**  
  100% de pares preservados após 10 fechamentos/força-quit; recuperação após crash ≤ **5s**.

- **Security**  
  **0%** de dados enviados externamente (verificado por Wireshark); todas exclusões com confirmação dupla (BR-03).

- **Maintainability**  
  Tempo para adicionar nova categoria ≤ **2h**; ≥ **80%** de cobertura de testes unitários.

- **Portability**  
  Instalação e execução sem erro em Android 10+ e iOS 14+ (testado em ≥ **3** dispositivos).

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

- **Usabilidade**: SUS questionnaire (10 perguntas); % conformidade WCAG (contrast ratio, touch target size); tempo de tarefa (cronometrado); taxa de erro (erros de navegação/captura).  
- **Functional Suitability**: % User Stories cobertas; % fluxos pareados completos; % casos de teste passados.  
- **Performance Efficiency**: Tempo de resposta (cronômetro); uso CPU/memória (Android Profiler / Xcode Instruments); throughput de listagem.  
- **Reliability**: % recuperação bem-sucedida em 20 ciclos de crash; taxa de falha em 100 execuções.  
- **Security**: % vazamentos detectados (network inspection); % confirmações duplas aplicadas.  
- **Maintainability**: Tempo de modificação (horas); % cobertura de testes.  
- **Portability**: % dispositivos testados sem erro.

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