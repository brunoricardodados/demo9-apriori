# Apriori aplicado à Análise de Regras de Associação — Guia Orientado a Negócios

## Visão Geral (PT-BR)

Este repositório apresenta a aplicação do algoritmo **Apriori**, um modelo de **aprendizado não supervisionado**, utilizado para **extração de regras de associação** e **descoberta de padrões de coocorrência** em dados transacionais.

O objetivo é demonstrar como o Apriori pode ser usado para identificar **itens que ocorrem juntos com frequência**, apoiando decisões estratégicas relacionadas a **recomendação, cross-sell, up-sell e entendimento de comportamento**.

Este conteúdo integra um **Playbook pessoal de Data Science & A.I.**, com foco em aplicação prática e interpretação de negócio.

---

## O que é o Algoritmo Apriori?

O Apriori é um algoritmo de **mineração de dados** voltado à descoberta de **regras de associação**, baseado no princípio de que:

> se um conjunto de itens é frequente, então todos os seus subconjuntos também são frequentes.

Ele trabalha a partir de métricas como:
- **Support (Suporte)**: frequência do item ou conjunto
- **Confidence (Confiança)**: força da regra
- **Lift**: grau de associação acima do acaso

---

## Por que o Apriori é Não Supervisionado?

O Apriori é considerado **não supervisionado** porque:
- Não existe variável-alvo
- Não há rótulos ou classes
- O algoritmo busca padrões diretamente nos dados
- O conhecimento emerge da estrutura de coocorrência

---

## Quando Usar Apriori (Contexto de Negócio)

O Apriori é indicado quando:

- O objetivo é entender **comportamentos conjuntos**
- Existe histórico transacional
- A empresa quer descobrir padrões ocultos
- Não há uma variável de saída definida

Aplicações comuns:
- Market Basket Analysis
- Recomendação de produtos
- Cross-sell e up-sell
- Combos e bundles
- Análise de preferências do cliente

---

## Quando NÃO Usar

Evite o Apriori quando:

- O volume de itens é muito grande sem filtragem
- Os dados não são transacionais
- Há necessidade de previsão individual
- A análise exige tempo de resposta em tempo real

---

## Impacto no Negócio

O uso do Apriori permite:

- Identificar produtos frequentemente consumidos juntos
- Apoiar estratégias de recomendação
- Criar ofertas combinadas mais eficazes
- Entender padrões reais de comportamento do cliente
- Aumentar ticket médio e conversão

---

## Perguntas de Negócio que Este Modelo Ajuda a Responder

- Quais itens costumam ser consumidos juntos?
- Que combinações fazem sentido como oferta?
- Onde existe oportunidade de cross-sell?
- Quais associações são realmente relevantes?

---

## Observações de Implementação

O notebook aborda:

- Preparação dos dados transacionais
- Aplicação do algoritmo Apriori
- Geração de regras de associação
- Análise de suporte, confiança e lift

O foco está em **descoberta de padrões e insight**, não em predição.

---

## Referência de Código

- `Demo9_Apriori_Movies.ipynb`

---

## Contexto Acadêmico

Material reorganizado e documentado com foco em **aplicação prática em negócios**, como parte de um **Playbook pessoal de Data Science & A.I.**.

---

# Apriori Applied to Association Rule Mining — Business-Oriented Guide

## Overview (EN)

This repository presents the application of the **Apriori algorithm**, an **unsupervised learning model** used for **association rule mining** and **co-occurrence pattern discovery** in transactional data.

The goal is to demonstrate how Apriori can identify **items that frequently appear together**, supporting strategic decisions related to **recommendation systems, cross-sell, and customer behavior analysis**.

This project is part of a **personal Data Science & A.I. Playbook**, focused on practical business application.

---

## What Is the Apriori Algorithm?

Apriori is a **data mining algorithm** designed to extract **association rules**, based on the principle that:

> if an itemset is frequent, all of its subsets are also frequent.

It relies on key metrics such as:
- **Support**
- **Confidence**
- **Lift**

---

## Why Apriori Is Unsupervised

Apriori is considered **unsupervised** because:
- There is no target variable
- No labeled outcomes are required
- Patterns emerge directly from data structure
- The algorithm discovers relationships autonomously

---

## When to Use Apriori (Business Context)

Apriori is suitable when:

- The goal is to analyze joint behavior
- Transactional history is available
- Pattern discovery is required
- No predefined output variable exists

Typical use cases:
- Market basket analysis
- Product recommendation
- Cross-sell and up-sell strategies
- Bundle and combo creation
- Preference analysis

---

## When NOT to Use

Avoid Apriori when:

- Item dimensionality is extremely high
- Data is not transactional
- Individual-level prediction is required
- Real-time processing is critical

---

## Business Impact

Using Apriori enables businesses to:

- Discover meaningful item associations
- Improve recommendation strategies
- Design effective product bundles
- Increase average ticket size
- Better understand customer behavior

---

## Business Questions Addressed

- Which items are frequently purchased together?
- Which combinations make sense as offers?
- Where are cross-sell opportunities?
- Which associations are truly relevant?

---

## Implementation Notes

The notebook covers:

- Transactional data preparation
- Apriori algorithm execution
- Association rule generation
- Interpretation of support, confidence, and lift

The focus is on **pattern discovery and insight**, not prediction.

---

## Code Reference

- `Demo9_Apriori_Movies.ipynb`

---

## Academic Context

Reorganized and documented as part of a **personal Data Science & A.I. Playbook**, focused on **applied and practical analytics**.
