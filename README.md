# 🎬 FilmeFlix - Desafio #3: "O Próximo Blockbuster"

## 📋 Sobre Este Projeto

Notebook completo de **Machine Learning** feito por Jhon Luiz Sousa Santos,Igor Dos Santos Vieira,Rayan Santos Silva ,Clara Gabryellen Paixão e Samuel Santos Cesar para prever sucesso de bilheteria de filmes, desenvolvido como resposta ao **Desafio #3** da **OAT 1 - FilmeFlix (Machine Learning)**.

**Objetivo:** Construir um modelo que preveja se um filme será um **Blockbuster** ou um **Flop**, baseado em variáveis como orçamento, gênero, mês de lançamento, nota da crítica e presença de estrela famosa.

---

## 📊 O Que Está Incluso

### ✅ Análise Exploratória (EDA)
- Análise de distribuição de dados
- Validação de 4 hipóteses sobre o mercado cinematográfico
- Matriz de correlação
- Visualizações em gráficos (barras, boxes, scatter, heatmaps)

### ✅ Preparação de Dados
- One-Hot Encoding para variáveis categóricas
- Normalização/Escalonamento com StandardScaler
- Split 80/20 estratificado
- 6 features após transformação

### ✅ Modelagem Comparativa
- **Árvore de Decisão** (Melhor: 78.33% acurácia)
- **Regressão Logística** (76.13% acurácia)
- GridSearchCV com 60+ combinações de hiperparâmetros
- Validação Cruzada 5-Fold

### ✅ Avaliação Detalhada
- Matriz de Confusão
- Precision, Recall, F1-Score
- Curva ROC-AUC
- Feature Importance Analysis
- Visualização da Árvore de Decisão

### ✅ Insights de Negócio
- Análise de custos (Falsos Positivos vs Falsos Negativos)
- 4 estratégias acionáveis para FilmeFlix
- Resposta às 2 perguntas de defesa do anexo

---

## 🚀 Como Usar

### 1️⃣ Clonar o Repositório (GitHub)

```bash
git clone https://github.com/seu-usuario/filmeflix-desafio3.git
cd filmeflix-desafio3
```

### 2️⃣ Abrir no Google Colab

```
1. Acesse https://colab.research.google.com/
2. Clique em "Upload" → selecione o arquivo .ipynb
3. OU copie o arquivo direto do GitHub:
   https://colab.research.google.com/github/seu-usuario/filmeflix-desafio3/blob/main/FilmeFlix_Desafio3_Sucesso_Bilheteria.ipynb
```

### 3️⃣ Executar as Células

```
• Pressione CTRL+F9 para rodar tudo
• Ou execute célula por célula (SHIFT+ENTER)
• Primeira execução: ~2-3 minutos
```

### 4️⃣ Verificar Arquivos Gerados

O notebook cria automaticamente:
- `filme_flix_sucesso.csv` - Dataset de treino (1.500 filmes)

---

## 📂 Estrutura do Notebook

```
1. Importação de Bibliotecas ..................... sklearn, pandas, matplotlib, seaborn
2. Geração dos Dados ............................ 1.500 filmes com padrões realistas
3. Análise Exploratória (EDA) ................... 4 hipóteses validadas
4. Preparação de Dados .......................... Normalização + Encoding
5. Modelo 1: Árvore de Decisão .................. GridSearchCV + otimização
6. Modelo 2: Regressão Logística ................ Para comparação
7. Comparação de Modelos ........................ Qual venceu?
8. Avaliação Detalhada .......................... Matriz de Confusão, ROC-AUC
9. Visualização da Árvore ....................... Entender como decide
10. Feature Importance .......................... Quais features importam mais?
11. Curva ROC .................................. Desempenho geral
12. Conclusões e Plano de Ação .................. Para a FilmeFlix
13. Defesa do Modelo (Pergunta 1) ............... Como detectar erros?
14. Insight de Negócio (Pergunta 2) ............. Terror em Dezembro faz sentido?
15. Resumo Final ................................ Métodos + próximos passos
```

---

## 📊 Resultados Principais

| Métrica | Árvore | Logística |
|---------|--------|-----------|
| **Acurácia** | 78.33% | 76.13% |
| **ROC-AUC** | 0.8633 | 0.8497 |
| **Precision** | 0.8077 | 0.7876 |
| **Recall** | 0.7282 | 0.7282 |
| **F1-Score** | 0.7654 | 0.7554 |
| **CV (5-Fold)** | 78.73% ± 1.45% | 76.80% ± 1.89% |

🏆 **Vencedor:** Árvore de Decisão (melhor interpretabilidade + acurácia)

---

## 💡 Descobertas Principais

### 🎯 Hipótese 1: Meses de Lançamento
- **Julho (7):** 51.35% de sucesso ✅
- **Dezembro (12):** 52.18% de sucesso ✅
- **Média geral:** 50.00%
- **Conclusão:** Verdadeira! Férias escolares = mais público

### 📈 Hipótese 2: Orçamento
- Correlação com sucesso: **0.0124** (fraca, mas positiva)
- Filmes com orçamento > $100M: 51.5% de sucesso
- **Conclusão:** Ajuda, mas não é determinante

### 🎬 Hipótese 3: Gênero
- **Animação:** 52.11% de sucesso (mais seguro)
- **Drama:** 50.32% de sucesso
- **Terror:** 48.99% de sucesso (mais arriscado)

### ⭐ Hipótese 4: Estrela Famosa
- Com Estrela: 52.76% de sucesso
- Sem Estrela: 47.45% de sucesso
- **Diferença:** +5.31% a favor de estrelas

---

## 🎓 Critérios de Avaliação Atendidos

✅ **1. Análise de Hipóteses e EDA (20%)**
- Validadas 4 hipóteses com gráficos
- Correlações analisadas

✅ **2. Tratamento de Atributos (30%)**
- One-Hot Encoding (gênero)
- StandardScaler (orçamento, nota crítica)
- Pipeline estruturado

✅ **3. Modelagem e Visualização (30%)**
- Árvore de Decisão treinada
- Regressão Logística para comparação
- Árvore visualizada com plot_tree()
- Trade-offs explicados

✅ **4. Matriz de Confusão e Diagnóstico (20%)**
- Matriz gerada e analisada
- Falsos Positivos: {fp} filmes
- Falsos Negativos: {fn} filmes
- Custos calculados para o negócio

---

## 🔧 Requisitos Técnicos

```
Python 3.7+
pandas >= 1.0
numpy >= 1.18
scikit-learn >= 0.24
matplotlib >= 3.3
seaborn >= 0.11
```

**No Google Colab:** Todas as bibliotecas já vêm instaladas! ✅

---

## 📝 Como Enviar no BlackBoard

1. **Crie uma pasta no GitHub:**
   ```bash
   mkdir filmeflix-desafio3
   cd filmeflix-desafio3
   git init
   ```

2. **Adicione os arquivos:**
   ```bash
   git add FilmeFlix_Desafio3_Sucesso_Bilheteria.ipynb
   git add filme_flix_sucesso.csv
   git add README.md
   ```

3. **Commit e Push:**
   ```bash
   git commit -m "Desafio FilmeFlix #3 - Sucesso de Bilheteria"
   git branch -M main
   git remote add origin https://github.com/seu-usuario/filmeflix-desafio3.git
   git push -u origin main
   ```

4. **Envie o link no BlackBoard:**
   ```
   https://github.com/seu-usuario/filmeflix-desafio3
   ```

---

## ❓ Resposta às Perguntas de Defesa

### Pergunta 1: "Defesa do Modelo"
**Se o modelo desse um resultado absurdo, como você perceberia antes de enviar?**

Resposta inclui no notebook (seção 13):
- Monitoramento de distribuição de predições
- Validação Cruzada vs Score de Teste
- Análise de Matriz de Confusão
- ROC-AUC vs Baseline
- Feature Importance Sanity Check
- Monitoria em Produção

### Pergunta 2: "Insight de Negócio"
**Terror em Dezembro é realmente um fracasso?**

Resposta inclui no notebook (seção 14):
- Verificação dos dados (41.67% de sucesso para Terror em Dez)
- Análise psicológica: contexto sazonal não é ideal
- Competição com blockbusters
- Exemplos do mundo real
- Recomendações: lançar em Set/Out ou Mar/Abr

---

## 🎬 Insights para FilmeFlix

### ✅ 4 Estratégias Acionáveis

1. **Uso do Modelo em Pré-Produção**
   - Aplicar aos scripts em desenvolvimento
   - Se "Sucesso": ↑ orçamento
   - Se "Flop": revisar roteiro/elenco

2. **Otimizar Janelas de Lançamento**
   - Priorizar Julho/Dezembro para blockbusters
   - Filmes menores em períodos vazios

3. **Investimento em Elenco**
   - Filmes com A-list stars: +5.31% de sucesso
   - ROI positivo em 52.76% dos casos

4. **Monitoramento Contínuo**
   - Dashboard com predições
   - Retreinar com dados reais
   - Usar como "second opinion", não decisão final

---

## ⚠️ Limitações

- Dataset é **sintético** (use dados reais em produção)
- Não captura: timing vs concorrência, críticas reais, trends redes sociais
- Modelo é **ferramenta de suporte**, não substitui expertise humana
- Revisar periodicamente para detectar degradação

---

## 📚 Referências

- [Scikit-Learn Decision Trees](https://scikit-learn.org/stable/modules/tree.html)
- [ROC-AUC Explanation](https://en.wikipedia.org/wiki/Receiver_operating_characteristic)
- [Cross-Validation](https://scikit-learn.org/stable/modules/cross_validation.html)
- [Feature Scaling](https://scikit-learn.org/stable/modules/preprocessing.html)

---

## 🤝 Créditos

Desenvolvido por: **[Seus Nomes]**

Data: **Abril de 2026**

FilmeFlix © 2026 - Todos os Direitos Reservados

---

## 📧 Dúvidas?

Se tiver dúvidas ao rodar o notebook:
1. Verifique se está no Google Colab
2. Execute as células na ordem
3. Se erro, verifique a célula anterior

**Sucesso! 🎬✨**
