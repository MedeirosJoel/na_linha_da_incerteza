# Na Linha da Incerteza: Zika, Evidência e Risco Indutivo

![HTML5](https://img.shields.io/badge/HTML5-Single--File-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Vanilla-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Zero%20Dependencies-F7DF1E?logo=javascript&logoColor=black)
![Offline First](https://img.shields.io/badge/Execu%C3%A7%C3%A3o-100%25%20Offline-1d6641)
![Público-alvo](https://img.shields.io/badge/P%C3%BAblico--alvo-Ensino%20M%C3%A9dio-145c6b)
![Licença Código](https://img.shields.io/badge/C%C3%B3digo-MIT-blue)
![Licença Conteúdo](https://img.shields.io/badge/Conte%C3%BAdo-CC%20BY%204.0-lightgrey)

Jogo narrativo interativo autossuficiente para o ensino de **Filosofia da Ciência** no Ensino Médio, que operacionaliza a teoria do **risco indutivo** de **Heather Douglas (2000, 2009)** a partir do estudo de caso histórico da descoberta brasileira da relação causal entre o **vírus Zika (ZIKV)** e a **microcefalia** (2015–2016).

Desenvolvido como recurso didático de **Prática como Componente Curricular (PCC)** em Filosofia da Ciência.

---

## Sobre o Projeto

A ciência empírica opera por indução: parte de evidências finitas para sustentar conclusões gerais, o que sempre deixa uma margem de incerteza ao aceitar ou rejeitar uma hipótese. Em crises de saúde pública, decidir *quanta evidência é suficiente para agir* envolve ponderar as consequências sociais e éticas de dois tipos simétricos de erro:

- **Erro Tipo I (Falso Positivo):** afirmar um risco ou nexo causal inexistente — gerando filas de exames, angústia familiar, pressão orçamentária e desgaste de credibilidade.
- **Erro Tipo II (Falso Negativo):** ignorar ou atrasar a resposta a um perigo real — deixando gestantes desprotegidas, ampliando a epidemia e atrasando a estimulação precoce de recém-nascidos.

A partir da proposta normativa de **Heather Douglas**, o simulador ajuda estudantes a distinguir:

- **Papel indireto dos valores (legítimo):** valores éticos e sociais calibram o limiar de exigência probatória diante da gravidade de errar, sem jamais distorcer, ocultar ou fabricar evidências empíricas.
- **Papel direto dos valores (ilegítimo):** medo, pressão midiática, crenças ou interesses econômicos passam a substituir as próprias evidências científicas.

---

## Como Executar

### 1. Localmente (100% Offline)

O jogo não possui dependências externas, bibliotecas de terceiros nem necessidade de servidor local:

1. Baixe ou clone este repositório:
   ```bash
   git clone https://github.com/<seu-usuario>/<seu-repositorio>.git
   ```
2. Abra o arquivo [`na-linha-da-incerteza.html`](./na-linha-da-incerteza.html) diretamente em qualquer navegador moderno (Chrome, Firefox, Edge ou Safari), em computador, projetor escolar ou dispositivo móvel.

### 2. Via GitHub Pages (Opcional)

Caso queira disponibilizar o jogo online para a turma:

1. No repositório do GitHub, acesse **Settings → Pages**.
2. Em **Source**, selecione a branch principal (`main`) e a pasta raiz (`/root`).
3. Após a publicação, o jogo estará acessível em `https://<seu-usuario>.github.io/<seu-repositorio>/na-linha-da-incerteza.html`.

---

## Estrutura do Repositório

| Arquivo | Descrição |
| --- | --- |
| [`na-linha-da-incerteza.html`](./na-linha-da-incerteza.html) | **Jogo narrativo interativo** em arquivo HTML único autossuficiente (HTML5, CSS3, JavaScript vanilla, SVG inline e síntese de áudio via Web Audio API). |
| [`documento-moodle.html`](./documento-moodle.html) | **Fundamentação filosófica, histórica e didática** formatada segundo as normas da ABNT (pronta para leitura em tela ou impressão em PDF). |
| [`PCC_Risco_Indutivo_Zika_Recurso_Didatico.pdf`](./PCC_Risco_Indutivo_Zika_Recurso_Didatico.pdf) | Versão em **PDF** do documento de fundamentação teórica e proposta pedagógica da PCC. |

---

## Os 8 Capítulos e Minijogos

A narrativa percorre uma linha do tempo contínua entre outubro de 2015 e o pós-emergência de 2016, com ramificações reais entre capítulos:

| Capítulo | Contexto Histórico | Atividade Interativa na Mesa | Dilema de Risco Indutivo |
| --- | --- | --- | --- |
| **Cap. 1** | Out/2015 — Recife (PE) | Prontuários neonatais reais (`#014`, `#019`, `#021`) + *Triagem do Plantão PE* (6 casos) | Notificar imediatamente o salto atípico de microcefalia com painel TORCH negativo ou aguardar série estatística fechada? |
| **Cap. 2** | Nov/2015 — Campina Grande (PB) e Fiocruz-RJ | Relatos entre personagens + *Bancada RT-PCR* (pipetagem e 40 ciclos) | Apoiar amniocentese invasiva consentida contra o ceticismo da literatura ou manter protocolo conservador? |
| **Cap. 3** | 11/11/2015 — Brasília (DF) | Carimbos de valores epistêmicos vs. não-epistêmicos + *Cronograma ESPIN* (5 meses) | Decretar Emergência Nacional (ESPIN) antes do verão e de estudos de coorte ou preservar o orçamento até prova definitiva? |
| **Cap. 4** | Nov–Dez/2015 — Maternidades brasileiras | *Fita Métrica Interativa* contínua (29,5 a 34,0 cm) sobre 16 recém-nascidos | Adotar corte `≤ 33 cm` (alta sensibilidade, mais falsos positivos), recalibrar para `≤ 32 cm` / InterGrowth (OMS) ou restringir a `≤ 30 cm`? |
| **Cap. 5** | 28/11/2015 — Instituto Evandro Chagas e Coletiva | Laudo IEC-PA + nota de bastidores + *Coletiva Ao Vivo na TV* (3 repórteres) | Confirmar o elo causal com transparência sobre estudos pendentes em 2016, cravar "caso encerrado" ou silenciar? |
| **Cap. 6** | Fev/2016 — Redes sociais, RS e Brasília | Carimbos de papel direto vs. indireto + *Mesa de Fact-Check* (3 boatos virais) | Suspender o larvicida piriproxifeno e ceder a boatos sobre vacinas ou sustentar evidências com campanha pública? |
| **Cap. 7** | Mar–Jun/2016 — Orçamento 2016 e Rio 2016 | *Orçamento Público 2016* (10 fichas) + *Matriz Climática Rio* (12 meses) | Aprovar pacote focalizado mantendo a Rio 2016 no inverno seco, cortar apoio social ou cancelar os Jogos? |
| **Cap. 8** | Final 2016+ — MERG (PE) e IPESQ (PB) | *Microscópio de Organoides* (luz UV e foco viral) + Carta conjunta do IPESQ | Garantir BPC, Pensão Especial, saneamento e estudos longitudinais ou desmobilizar após o pico midiático? |

---

## Principais Recursos e Mecânicas

- **Quatro indicadores interdependentes:** *Rigor Epistêmico*, *Proteção à Saúde*, *Orçamento* e *Confiança Pública*. Decisões tomadas completamente às cegas (sem consultar nenhuma prova da mesa) aplicam penalidade de `-10` em Rigor Epistêmico e reação crítica do elenco, diferenciando incerteza inevitável de negligência epistêmica.
- **Elenco recorrente e síntese vocal procedural:** 7 personagens — *Dra. Helena*, *Dra. Adriana Melo*, *Dra. Beatriz*, *Prof. Renato*, *Cadu*, *Mariana* e *Dona Lúcia* — com encenação em diálogo de dois personagens, paisagem sonora procedural por cena e sintetizador vocal por formantes paralelos via **Web Audio API** (sem arquivos de áudio externos).
- **Apoio ao estudo e à avaliação docente:**
  - Salvamento automático de progresso, preferências e anotações via `localStorage`.
  - Menu lateral com **Caderno Filosófico** (incluindo glossário diferenciando *estudo de coorte* e *ponto de corte*), **Histórico da Partida** e **Fontes**.
  - **Dossiê Epistêmico Final** imprimível em PDF com identificação do estudante (*Nome*, *Turma* e *Data*), mapa bidimensional de perfil filosófico, tabela de decisões, questão dissertativa guiada e notas do caderno.
- **Acessibilidade e controles:** compatível com mouse, telas sensíveis ao toque (alvos mínimos de `44px` em dispositivos táteis) e atalhos de teclado (setas esquerda/direita, `Espaço` para avançar diálogos e teclas `1` a `3` para decisões).

---

## Proposta de Dinâmica Pedagógica (Aula de 50 min)

1. **Aquecimento conceitual (8 min):** projeção coletiva do *Prólogo Interativo*, manipulando a balança entre Erro Tipo I e Erro Tipo II no debate entre o Prof. Renato e a Dra. Helena.
2. **Investigação em duplas (25 min):** percurso pelos oito capítulos, realizando os minijogos na mesa e registrando reflexões no *Caderno Filosófico*.
3. **Sistematização e avaliação (17 min):** preenchimento da aba *Entrega & Reflexão* no *Dossiê Epistêmico Final*, comparação coletiva dos perfis gerados e exportação em PDF para avaliação docente.

---

## Referências Principais

- **BBC BRASIL.** Relação entre Zika e microcefalia foi uma descoberta brasileira. *BBC News Brasil*, São Paulo, jan. 2016.
- **BRASIL.** Ministério da Saúde. Secretaria de Vigilância em Saúde. *Protocolo de vigilância e resposta à ocorrência de microcefalia e/ou alterações do sistema nervoso central (SNC)*. Brasília, DF: Ministério da Saúde, 2015–2016.
- **BRASIL.** Ministério da Saúde; **PNUD.** *Uma avaliação do impacto socioeconômico do vírus Zika na América Latina e Caribe: Brasil*. Brasília, DF: Ministério da Saúde; PNUD, 2017.
- **DOUGLAS, Heather.** Inductive risk and values in science. *Philosophy of Science*, Chicago, v. 67, n. 4, p. 559–579, dez. 2000.
- **DOUGLAS, Heather.** *Science, policy, and the value-free ideal*. Pittsburgh: University of Pittsburgh Press, 2009.
- **G1 PARAÍBA.** Médica da PB que revelou relação entre Zika vírus e microcefalia relembra bastidores da pesquisa: "me mudou como pessoa". *G1 Paraíba*, Campina Grande, 7 dez. 2024. Entrevista concedida por Adriana Melo.
- **GOIÁS (Estado).** Secretaria de Estado da Saúde de Goiás (SES-GO). *Boatos e verdades sobre o Zika vírus e a microcefalia*. Goiânia: SES-GO, 2016.

---

## Autoria

Desenvolvido por **Joel João Medeiros Filho** como Prática como Componente Curricular (PCC) em Filosofia da Ciência.

---

## Licença

Este projeto utiliza licenciamento duplo (veja o arquivo [`LICENSE`](./LICENSE) para detalhes completos):

- **Código-fonte** (HTML, CSS e JavaScript): licenciado sob a **MIT License**.
- **Conteúdo didático, narrativo e acadêmico** (roteiro, textos, ilustrações e PDF): licenciado sob a **Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)**.

O uso completo — inclusive adaptação e redistribuição — é livremente permitido, desde que mantida a referência ao autor original.
