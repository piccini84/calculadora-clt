<img width="1125" height="906" alt="image" src="https://github.com/user-attachments/assets/4687c232-0069-4c4c-b115-d7fce69403da" />

# 💼 Calculadora CLT – Salário e Benefícios

Aplicação web desenvolvida em **HTML, CSS e JavaScript puro (Vanilla JS)** para simular o cálculo de remuneração CLT no Brasil, incluindo:

* Salário base
* Férias proporcionais
* 13º salário proporcional
* FGTS
* Benefícios
* INSS (tabela progressiva 2024)
* Imposto de Renda (tabela progressiva 2024)
* Cálculo de salário líquido

---

## 📌 Objetivo

A Calculadora CLT foi criada para:

* Simular propostas salariais
* Comparar custo empresa vs. salário líquido
* Visualizar impacto de benefícios na remuneração total
* Auxiliar em negociações de ofertas de trabalho

---

## 🚀 Funcionalidades

### 💰 Cálculo de Remuneração

* Salário base
* Férias proporcionais (1/12 mensal)
* 13º salário proporcional (1/12 mensal)
* FGTS (8%)

### 🎁 Benefícios Customizáveis

* Vale Refeição
* Vale Transporte
* Plano de Saúde
* Convênio Odontológico
* PPR
* Auxílios diversos (educação, creche, farmácia, etc.)
* Seguro de Vida
* Telemedicina
* Internet
* Uniformes
* E outros

### 📉 Descontos Automáticos

* INSS (tabela progressiva 2024)
* IRRF (tabela progressiva 2024)
* Exibição da alíquota aplicada

### 📊 Resumo Completo

* Total bruto (custo empresa)
* Total de benefícios
* Total de descontos
* Salário líquido
* Atualização automática ao digitar

---

## 🧮 Regras de Cálculo

### INSS (2024)

Cálculo progressivo conforme faixas salariais até o teto vigente.

### Imposto de Renda (2024)

* Base de cálculo: salário − INSS
* Aplicação de tabela progressiva
* Estrutura preparada para incluir dependentes

---

## 🖥️ Tecnologias Utilizadas

* HTML5
* CSS3 (Layout moderno com:

  * Glassmorphism
  * Gradientes
  * Grid responsivo
  * Scroll customizado)
* JavaScript (Vanilla)
* `Intl.NumberFormat` para formatação monetária (pt-BR)

---

## 📱 Responsividade

* Layout em grid
* Adaptação automática para telas menores
* Interface limpa e moderna

---

## 📂 Estrutura do Projeto

```
calculadora-clt.html
```

O projeto é composto por um único arquivo contendo:

* Estrutura HTML
* Estilização CSS
* Lógica JavaScript

---

## ▶️ Como Executar

1. Faça o download do arquivo `calculadora-clt.html`
2. Abra diretamente no navegador
3. Insira os valores desejados
4. O cálculo será feito automaticamente

Não requer instalação, build ou dependências externas.

---

## 📈 Possíveis Melhorias Futuras

* Parametrização de dependentes para IR
* Atualização automática das tabelas via API
* Separação em arquitetura modular (HTML/CSS/JS)
* Versão React ou Vue
* Exportação em PDF
* Comparação entre regime CLT vs PJ
* Deploy como PWA

---

## ⚠️ Observações

* Os valores seguem as tabelas vigentes de 2024
* Pode haver alterações legais futuras
* A ferramenta é de simulação e não substitui cálculo contábil oficial

---

## 👨‍💻 Autor

Projeto desenvolvido para simulação e análise de propostas CLT no contexto brasileiro.
