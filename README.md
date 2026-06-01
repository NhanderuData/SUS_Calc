# SUS Calc

Calculadora do questionário **System Usability Scale (SUS)** desenvolvida em React.

Atividade prática da disciplina Modelagem de Interfaces — UI/UX  
Bloco IV — Avaliação de Usabilidade | PUC Goiás — ADS

---

## Funcionalidades

- ✅ Formulário com os 10 itens SUS (escala Likert 1–5)
- ✅ Validação: submissão bloqueada enquanto houver itens sem resposta
- ✅ Cálculo automático do escore SUS (0–100)
- ✅ Classificação qualitativa com cor correspondente (Ruim / OK / Regular / Bom / Excelente)
- ✅ Histórico de respondentes com número sequencial, escore e classificação
- ✅ Média geral recalculada após cada nova submissão
- ✅ Limpeza do histórico
- ✅ Formulário redefinido após cada envio, sem recarregar a página

## Pré-requisitos

- Node.js 18+
- npm 9+

## Instalação e execução

```bash
npm install
npm run dev
```

Acesse em: http://localhost:5173

## Estrutura de Componentes

```
App.jsx               ← estado do histórico (lifting state up)
├── SUSForm.jsx       ← formulário + validação + cálculo
│   └── ScoreCard.jsx ← exibe escore e classificação do último respondente
└── ScoreHistory.jsx  ← tabela de histórico + média geral
```

## Lógica de Cálculo (SUS)

| Tipo de item | Índices | Ajuste |
|---|---|---|
| Positivo (ímpar) | 1, 3, 5, 7, 9 | resposta − 1 |
| Negativo (par)   | 2, 4, 6, 8, 10 | 5 − resposta |

**Escore = soma dos 10 valores ajustados × 2,5**

| Faixa | Classificação |
|---|---|
| ≥ 90 | Excelente |
| ≥ 80 | Bom |
| ≥ 70 | Regular |
| ≥ 51 | OK |
| < 51 | Ruim |

## Discente

Nome: [SEU NOME AQUI]  
Matrícula: [SUA MATRÍCULA AQUI]
