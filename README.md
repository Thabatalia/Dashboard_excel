# 📊 Dashboard de Vendas Xbox

Este projeto contém um arquivo Excel chamado **Dashboard de Vendas Xbox com Excel.xlsx**, que organiza e analisa dados fictícios de assinaturas do Xbox Game Pass e planos relacionados.

---

## 📂 Estrutura do Arquivo

### 1. **Assets**
- **Paleta de cores** utilizada no dashboard:
  - Verde Xbox: `#9BC848`, `#22C55E`
  - Tons de menus: `#2AE6B1`, `#5BF6A8`
  - Zona negativa: `#E8E6E9`
- **Logos e ícones**: elementos visuais para compor o dashboard.

---

### 2. **Bases**
Contém os dados brutos das assinaturas:
- **Campos principais:**
  - `Subscriber ID` – Identificador único do assinante
  - `Name` – Nome do assinante
  - `Plan` – Tipo de plano (Core, Standard, Ultimate)
  - `Start Date` – Data de início da assinatura
  - `Auto Renewal` – Indica se há renovação automática
  - `Subscription Price` – Preço da assinatura
  - `Subscription Type` – Frequência (Monthly, Quarterly, Annual)
  - `EA Play Season Pass` – Indica se o assinante possui EA Play
  - `Minecraft Season Pass` – Indica se o assinante possui Minecraft Pass
  - `Coupon Value` – Valor de descontos aplicados
  - `Total Value` – Valor total da assinatura considerando extras

---

### 3. **Cálculos**
Perguntas de negócio respondidas com base nos dados:

1. **Faturamento total de planos anuais (agregado):**
   - Total: **2308**

2. **Faturamento total de planos anuais (separado por autorrenovação):**
   - Sem autorrenovação: **806**
   - Com autorrenovação: **1502**
   - Total: **2308**

3. **Total de assinaturas do EA Play:**
   - Ultimate: **600**
   - Core/Standard: **0**
   - Total: **600**

4. **Total de assinaturas do Minecraft:**
   - Standard: **540**
   - Ultimate: **400**
   - Core: **0**
   - Total: **940**

---

### 4. **Dashboard**
- **Título:** *Xbox Game Pass Subscription Sales*
- **Período de cálculo:** 01/01/2024 – 21/12/2024  
- **Data de atualização:** 25/12/2024  
- Visualizações incluem métricas de faturamento, adesão a passes adicionais e segmentação por plano.

---

## 🚀 Objetivo
O arquivo serve como **painel de análise de vendas de assinaturas Xbox**, permitindo:
- Monitorar faturamento por tipo de plano e autorrenovação.
- Avaliar adesão a passes adicionais (EA Play e Minecraft).
- Visualizar métricas consolidadas em um dashboard interativo.

---

## 📌 Observações
- Os dados são **fictícios** e utilizados apenas para fins de demonstração.  
- O dashboard foi construído em **Microsoft Excel**, utilizando tabelas dinâmicas e cálculos agregados.  
