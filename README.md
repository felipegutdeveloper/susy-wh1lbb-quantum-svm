# Busca por supersimetria com SVM quântico e clássico (ATLAS, canal Wh → 1ℓbb̄)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/felipegutdeveloper/susy-wh1lbb-quantum-svm/blob/main/susy_wh1lbb_quantum_classical_svm.ipynb)

Este projeto compara um classificador com **kernel quântico (QSVC)** e um **SVC clássico** na tarefa de separar eventos de supersimetria (SUSY) do fundo do Modelo Padrão. Os dados são simulações oficiais do experimento ATLAS, lidas direto do CERN Open Data.

**Resultado:** nesta execução, o SVC clássico foi melhor que o QSVC (ROC AUC de 0,796 contra 0,724).

## O problema físico

O sinal é a produção de um par de partículas supersimétricas hipotéticas, um chargino e um neutralino:

$$pp \to \tilde\chi_1^\pm \tilde\chi_2^0 \to (W \tilde\chi_1^0)(h \tilde\chi_1^0), \qquad W \to \ell\nu, \quad h \to b\bar b$$

O detector vê **1 lépton, 2 b-jets e energia transversa perdida**, porque os neutralinos mais leves escapam sem interagir. Processos comuns do Modelo Padrão deixam a mesma assinatura. O bóson de Higgs não é o alvo: ele é um produto intermediário que ajuda a reconhecer o sinal.

| Classe | Rótulo | Processos |
|---|---|---|
| `signal` | 1 | SUSY com 125 < Δm(χ̃₁±, χ̃₁⁰) < 200 GeV |
| `background` | 0 | tt̄, single top, W+jatos e Wh do Modelo Padrão |

## Dados

- **Fonte:** [ATLAS SUSY Searches in Wh1Lbb Channel Open Data Set](https://opendata.cern.ch/record/28100), DOI [10.7483/OPENDATA.ATLAS.KG0B.XX5J](http://doi.org/10.7483/OPENDATA.ATLAS.KG0B.XX5J), licença CC0.
- **Amostra:** 2.000 eventos simulados, sendo 1.000 de sinal e 250 de cada processo de fundo. O conjunto completo tem 576 GiB; o notebook lê só as colunas necessárias, por streaming.
- **Árvore:** só a nominal (`CollectionTree_PFlow_`). As demais são variações sistemáticas.
- **Pré-seleção**, igual à do treino do BDT do ATLAS ([arXiv:2310.08171](https://arxiv.org/abs/2310.08171)): 1 lépton com pT > 27 GeV, 2 a 3 jatos, 2 b-jets, E_T^miss > 50 GeV, significância de E_T^miss > 5 e 50 < m_bb < 200 GeV.

**Variáveis de entrada (30):**

| Grupo | Variáveis |
|---|---|
| Objetos (17) | pT, η e φ do lépton, dos dois b-jets e do 3º jato; quantis de b-tagging |
| Evento (13) | `mbb`, `mct`, `mt`, `amt2`, `met`, `met_phi`, `met_sig`, `n_jets`, `mb1l`, `mb2l`, `dr_b1b2`, `dr_lb1`, `dr_lb2` |

Os arquivos também trazem escores de BDT, pesos e números de amostra. Eles **não entram no modelo**, porque revelariam o rótulo.

## Pipeline

```mermaid
flowchart TD
    A[Arquivos ROOT no CERN] --> B[Leitura e pré-seleção<br/>2.000 eventos, 30 variáveis]
    B --> C[EDA e PCA em 2D e 3D]
    C --> D[LightGBM<br/>importância das variáveis]
    D --> E[VIF e correlação<br/>30 para 27 variáveis]
    E --> F[SelectKBest<br/>8 variáveis = 8 qubits]
    F --> G[Treino 70% e teste 30%]
    G --> H[QSVC<br/>ZZFeatureMap]
    G --> I[SVC<br/>kernel RBF]
    H --> J[Comparação<br/>AUC, F1, acurácia]
    I --> J
```

1. **Leitura.** O `uproot` abre os arquivos por XRootD, com HTTPS como alternativa. A amostra fica salva em `wh1lbb_amostra.csv` para as próximas execuções.
2. **Limpeza.** Eventos com 2 jatos não têm 3º jato. O valor −99 que marca essa ausência vira 0.
3. **Importância.** Um LightGBM ajustado por busca aleatória (50 combinações, validação cruzada com 3 partes) ordena as variáveis.
4. **Redundância.** O VIF mede a multicolinearidade. Em cada par com correlação acima de 0,8, fica a variável mais importante.
5. **Seleção para os qubits.** O `SelectKBest` (teste F) escolhe 8 variáveis, uma por qubit.
6. **QSVC.** Cada evento é normalizado para [−1, 1] e codificado em um estado de 8 qubits pelo `ZZFeatureMap` (1 repetição). O kernel é a fidelidade entre estados, K(x, y) = |⟨φ(x)|φ(y)⟩|².
7. **SVC.** `RobustScaler` e kernel RBF, com `C` e `gamma` ajustados por busca em grade.

O circuito quântico é **simulado** em computador clássico, sem ruído. Nenhum hardware quântico foi usado.

## Resultados

Teste com 600 eventos:

| Métrica | QSVC (quântico) | SVC (clássico) |
|---|---|---|
| ROC AUC | 0,724 | **0,796** |
| Acurácia | 0,655 | **0,698** |
| F1 | 0,628 | **0,676** |
| Precisão | 0,663 | **0,711** |
| Recall | 0,597 | **0,645** |
| Tempo de treino | 33,2 s | **7,9 s** |

Como referência, o LightGBM com as 30 variáveis chegou a 0,745 de acurácia.

**Variáveis nos qubits:** `met_sig`, `mt`, `lep_pt`, `j3_pt`, `b1_quantile`, `j1_quantile`, `b2_quantile`, `j3_quantile`.

**A massa do Higgs ficou de fora.** O LightGBM apontou `mbb` como a variável mais importante, mas o `SelectKBest` a descartou. O teste F compara só as médias das classes, enquanto o sinal em `mbb` é um pico perto de 125 GeV. É provável que os 8 qubits tenham perdido informação útil por isso.

## Limitações

- Os números vêm de **uma única divisão** treino/teste. A estabilidade da diferença ainda não foi medida.
- O SVC teve os hiperparâmetros ajustados; o QSVC usou os valores padrão.
- O `SelectKBest`, o VIF e a correlação usam a tabela inteira, antes da divisão. As métricas podem estar um pouco otimistas.
- As classes estão balanceadas, e os pesos de Monte Carlo não são usados. Os resultados comparam modelos e **não medem a sensibilidade física** a SUSY.

## Como executar

**No Colab:** abra o notebook e use *Executar tudo*. Leva de 10 a 15 minutos em CPU.

**Localmente:**

```bash
git clone https://github.com/felipegutdeveloper/susy-wh1lbb-quantum-svm.git
cd susy-wh1lbb-quantum-svm
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook susy_wh1lbb_quantum_classical_svm.ipynb
```

É preciso ter acesso à internet para ler os dados do CERN. No Windows, use o Colab ou o WSL.

Parâmetros principais, no início do notebook:

| Parâmetro | Padrão | Função |
|---|---|---|
| `N_TOTAL` | 2000 | Total de eventos, metade de cada classe |
| `DELTA_M` | (125, 200) | Faixa de diferença de massa do sinal, em GeV |
| `MAX_QUBITS` | 8 | Número de qubits |
| `KERNEL` | `statevector` | `fidelity` calcula um circuito por par de eventos: mesmo resultado, bem mais lento |

## Estrutura

```
├── susy_wh1lbb_quantum_classical_svm.ipynb   # pipeline completo
├── requirements.txt
└── README.md
```

## Origem e referências

O pipeline foi adaptado do notebook *Hybrid Quantum-Classical SVM: An Approach for Breast Cancer Classification*, que classifica expressão gênica (GSE70947). As mudanças foram a fonte de dados, as variáveis, a normalização por coluna e o cálculo do kernel por vetor de estado.

- ATLAS Collaboration (2024). *ATLAS SUSY Searches in Wh1Lbb Channel Open Data Set*. CERN Open Data Portal. DOI: 10.7483/OPENDATA.ATLAS.KG0B.XX5J
- ATLAS Collaboration (2023). *Search for direct production of electroweakinos in final states with one lepton, jets and missing transverse momentum in pp collisions at √s = 13 TeV with the ATLAS detector*. JHEP 12 (2023) 167. [arXiv:2310.08171](https://arxiv.org/abs/2310.08171)

Nem o ATLAS nem o CERN endossam este trabalho.

## Autor

**Felipe Guterres** · [@felipegutdeveloper](https://github.com/felipegutdeveloper)
