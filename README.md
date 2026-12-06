# Um Transformer para o abM

**Nome:** Sophia Hochman<br>
**Matrícula:** A2025.1A.0158

Este repositório implementa, do zero, um Transformer pequeno para a tarefa abM. Em cada sequência há um `M`; a classe correta é o símbolo que aparece `gap` posições antes dele. A matrícula define o `gap`, a quantidade de símbolos e a semente dos dados.

O objetivo não é só chegar a uma acurácia alta. Os experimentos também verificam o efeito da posição, testam se o modelo acompanha uma troca no símbolo relevante e comparam o Transformer com uma RNN e uma LSTM sob configurações controladas.

## Estrutura

| Arquivo | Papel |
| --- | --- |
| `modelo.py` | Codificação posicional, atenção multi-cabeça, bloco encoder e modelo completo. |
| `analise.py` | Regra da maioria, teste de troca e funções para analisar atenção. |
| `abm.py` | Geração dos dados, treinamento e modelos recorrentes de comparação. Não foi alterado. |
| `ponderada.ipynb` | Experimentos fixos da atividade; grava `resultados.json`. |
| `testes/` | Testes de corretude e de restrições da implementação. |
| `resultados.json` | Métricas da execução com a matrícula abaixo. |
| `caderno.pdf` | Caderno preenchido no formato pedido para a entrega. |

## Como executar

É recomendável criar um ambiente virtual e instalar as dependências:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pytest testes -q
```

Depois, abra `ponderada.ipynb` e execute todas as células em ordem, sem mudar os hiperparâmetros. A matrícula já está na primeira célula. O notebook cria `resultados.json`; esse arquivo e as saídas salvas no notebook são a fonte dos números abaixo.

## Implementação

A codificação posicional usa seno nas dimensões pares e cosseno nas ímpares. Assim, tokens iguais em lugares diferentes deixam de ter a mesma representação. Na atenção, `Q`, `K` e `V` são projetados, divididos em cabeças, comparados por produto escalar escalado e normalizados por softmax. O bloco do encoder usa pré-normalização, conexões residuais e uma rede feed-forward.

Sem posição, o Transformer não distingue permutações da mesma sequência. Por isso ele não pode recuperar uma regra que depende de distância: ele tende a explorar apenas a composição dos símbolos. A regra da maioria serve como referência explícita para esse limite.

O teste de troca complementa os mapas de atenção. Se trocar o símbolo-alvo faz a previsão passar para o novo símbolo, e trocar a posição de controle não a muda, há evidência de que a previsão depende do símbolo que a regra pede. Um mapa concentrado, sozinho, não prova causalidade.

## Resultados da minha execução

Execução em CPU com Python 3.12.10 e PyTorch 2.15.0. A função `variante` usa todos os dígitos da matrícula, inclusive os do ano: `A2025.1A.0158` vira `202510158`. Isso gerou `gap = 5`, `k = 2` (`a` e `b`) e semente `509552`. As acurácias abaixo estão na escala de 0 a 1.

| Medida | Meu resultado | Onde encontrar |
| --- | ---: | --- |
| Acaso / regra da maioria | 0.5 / 0.6125 | `dados` |
| Fração do teste idêntica ao treino | 0.022 | `dados.fracao_teste_no_treino` |
| Transformer completo / sem posição | 1.0 / 0.609 | `completo.acc`, `sem_posicao.acc` |
| Concordância sem posição / maioria | 0.8105 | `sem_posicao.concordancia_com_maioria` |
| Escalas de posição 0.1 / 0.3 / 1.0 / 3.0 | 0.728 / 1.0 / 1.0 / 1.0 | `escala` |
| Posições vistas / não vistas | 1.0 / 0.5255 | `posicoes_nao_vistas` |
| Troca do alvo / troca do controle, modelo completo | 1.0 / 0.0 | `troca.completo` |

Na camada 0, cabeça 0, a consulta do `M` deu peso médio de 0.6033 à letra pedida; a atenção uniforme seria 0.0625. O teste de troca é mais informativo: a resposta acompanhou a nova letra-alvo em todos os casos, enquanto trocar a vizinha não mudou nenhuma previsão. A atenção isolada não demonstra todo o mecanismo interno.

| Comprimento | Transformer | RNN simples | LSTM | Maioria |
| --- | ---: | ---: | ---: | ---: |
| 16 símbolos | 1.0 | 1.0 | 1.0 | 0.6125 |
| 40 símbolos | 1.0 | 0.483 | 1.0 | 0.573 |

Os modelos têm, respectivamente, 17.314, 12.770 e 15.938 parâmetros treináveis. Nos 40 símbolos, a RNN simples acertou 0.5088 quando a letra pedida estava a 0–9 passos do fim e 0.4686 quando estava a 30 passos ou mais.

## Um Transformer resolve o abM melhor que uma RNN?

Nesta execução, **o Transformer resolveu melhor que a RNN simples as sequências de 40 símbolos**: 1.0 contra 0.483. Nos 16 símbolos, os dois chegaram a 1.0. A LSTM também chegou a 1.0 nos dois comprimentos; portanto, os números não mostram vantagem do Transformer sobre toda arquitetura recorrente. A RNN simples ficou próxima do acaso (0.5) nas faixas de distância do teste longo.

Essa comparação usa uma matrícula, uma inicialização por modelo e hiperparâmetros fixos. Os números de parâmetros também diferem. Não dá para concluir que Transformers são superiores a RNNs em geral, nem isolar a arquitetura como causa única. O teste de posições não vistas reforça o limite: mesmo com 1.0 no teste comum, o Transformer treinado apenas com o `M` antes da posição 11 caiu para 0.5255 nas posições 11 a 15. Para uma conclusão mais ampla, eu repetiria com várias seeds, capacidades e orçamento de ajuste comparáveis, outros gaps e comprimentos, e testes de posições novas.

## O que aprendi

Aprendi que a codificação posicional não é um detalhe decorativo: sem ela, a autoatenção é insensível à ordem e não resolve uma tarefa definida por posição. Também aprendi a separar três perguntas que parecem iguais, mas não são: acertar o conjunto de teste, generalizar para uma condição nova e usar o mecanismo correto. A comparação com a regra da maioria tornou visível o que um modelo sem posição consegue explorar; o teste de troca tornou a análise mais forte do que apenas observar mapas de atenção.

Na minha variante, a RNN simples acertou todas as sequências curtas, mas ficou em 0.483 nas longas. A LSTM manteve 1.0, o que mudou minha leitura: o resultado ruim da RNN simples não vale automaticamente para qualquer modelo recorrente.

## Dificuldades encontradas

A parte mais delicada foi manter as dimensões corretas na atenção: a entrada passa de `(lote, T, d_modelo)` para `(lote, cabeças, T, d_cabeça)` antes do produto entre consultas e chaves e volta à forma original antes da projeção final. Outra dificuldade foi interpretar métricas sem extrapolar: atenção alta no alvo é uma pista, enquanto a troca controlada testa uma consequência observável da hipótese.

## Registro de execução

| Etapa | Estado |
| --- | --- |
| Implementação da codificação posicional | concluída |
| Implementação da atenção multi-cabeça | concluída |
| Implementação do bloco encoder | concluída |
| Implementação das análises | concluída |
| Testes automatizados | 20 passaram |
| Notebook com matrícula | 14 células de código executadas, sem erro |
| `resultados.json` | gerado pela execução completa |
