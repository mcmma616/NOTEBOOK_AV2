# Ataque de Input Manipulation ao detector de phishing (AV2)

Atividade AV2 · CESAR School · Prof. Raphael · Dezembro de 2026

**Grupo:** Maria Clara Miranda, Evandro José e José Victor Moraes

## O que é este projeto

Neste trabalho atacamos o detector de sites de phishing da AV1 com um ataque de **manipulação de entrada** (*Input Manipulation Attack*, OWASP ML01:2023; MITRE ATLAS AML.T0015). O atacante altera de leve as características de um site de phishing para que o modelo o classifique como legítimo, sem mexer no modelo em si.

- **Modelo atacado:** Random Forest da AV1 (150 árvores), com a Regressão Logística como modelo auxiliar.
- **Base de dados:** [UCI Phishing Websites](https://archive.ics.uci.edu/dataset/327/phishing+websites) (11.055 amostras, 30 características), com o mesmo split 70/30 e a mesma semente (33) da AV1.
- **Parâmetro do ataque:** orçamento *k*, o número máximo de características que o atacante pode mudar por site (de 0 a 8).

## O que tem no repositório

| Arquivo | Conteúdo |
|---|---|
| Relatório (`AV2_Relatorio_Maria_Evandro_JoseVictor.pdf`) | Relatório da AV2 com metodologia, resultados e avaliação |
| Notebook (`.ipynb`) | Código do ataque, defesas e experimentos, já executado, com as saídas visíveis |
| `README.md` | Este arquivo |

## Como reproduzir o experimento

1. Abra o notebook no [Google Colab](https://colab.research.google.com/) (*Arquivo → Fazer upload de notebook*) ou no Jupyter.
2. Use **Executar tudo**. O notebook instala a biblioteca `ucimlrepo` e baixa a base da UCI sozinho, então precisa de internet.
3. A execução completa leva alguns minutos. Como a semente é fixa (`RANDOM_SEED = 33`), os resultados devem ser os mesmos do relatório.

Bibliotecas usadas: Python, NumPy, pandas, scikit-learn, matplotlib e ucimlrepo.

## Os quatro ataques

- **Aleatório (controle):** muda *k* características controláveis ao acaso.
- **Caixa-branca na Regressão Logística:** usa os coeficientes do modelo para escolher as *k* melhores mudanças.
- **Transferência (LR para RF):** aplica no Random Forest as mudanças calculadas na regressão logística, sem nunca consultá-lo.
- **Caixa-preta (guloso):** consulta só as probabilidades do Random Forest e escolhe, a cada passo, a mudança que mais reduz a probabilidade de phishing.

Para a entrada continuar válida, separamos as 30 características em **URL**, **página** e **reputação** e só deixamos o atacante mudar o que ele controla de verdade. Definimos três cenários: **A** (só a URL), **B** (URL e página, o atacante realista) e **C** (todas as características, limite teórico).

## Principais resultados (Random Forest, cenário B, k = 3)

| Ataque | ASR (taxa de evasão) | Sites que evadiram | Acurácia | Recall |
|---|---|---|---|---|
| Sem ataque | - | - | 96,9% | 96,2% |
| Aleatório | 35,4% | 500 de 1.414 | 82,0% | 62,7% |
| Transferência | 100% | 1.414 de 1.414 | 54,2% | 0,0% |
| Caixa-preta | 100% | 1.414 de 1.414 | 54,2% | 0,0% |

- Com **2 mudanças** por site, o ataque de caixa-preta já evade 100% dos phishings que o modelo detectava.
- Duas defesas foram testadas: **limiar de decisão menor** (reduz a evasão, mas custa precisão) e **treino adversarial** (evasão com k = 3 cai de 100% para 27%, com custo pequeno).

## Referências

- [OWASP, ML01:2023 Input Manipulation Attack](https://owasp.org/www-project-machine-learning-security-top-10/docs/ML01_2023-Input_Manipulation_Attack.html)
- [MITRE ATLAS](https://atlas.mitre.org/) e a técnica [AML.T0015 Evade AI Model](https://atlas.mitre.org/techniques/AML.T0015)
- [UCI Machine Learning Repository, Phishing Websites (id 327)](https://archive.ics.uci.edu/dataset/327/phishing+websites)
- [ucimlrepo](https://github.com/uci-ml-repo/ucimlrepo)
- [NIST, AI Risk Management Framework (AI RMF 1.0)](https://www.nist.gov/itl/ai-risk-management-framework)
