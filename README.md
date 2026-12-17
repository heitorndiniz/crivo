# Crivo

Protótipo que confere, fornecedor por fornecedor, se a compra dá direito a crédito de IBS/CBS, os novos impostos da reforma tributária.

![Resultado da conferência com dados fictícios](resultado.png)

*Os dados da imagem são fictícios.*

## Como funciona

1. Lê a planilha de fornecedores exportada do ERP (`.xlsx`, `.csv` ou XML) ou uma lista de CNPJs.
2. Consulta a situação de cada empresa no Simples Nacional e no regime regular de IBS/CBS.
3. Aplica a regra na data da compra.
4. Gera uma planilha com o resultado, o motivo e a resposta de cada consulta.

Se falta algum dado ou a consulta falha, o fornecedor fica como **pendente**. Ele nunca é aprovado por padrão.

## Testes

São 70 testes automatizados. Um script também desliga as regras do código, uma por vez, e confere se algum teste falha.

## Tecnologias

Next.js, React, TypeScript, Tailwind CSS, ExcelJS e Vitest.

## Código

O código é privado. Posso mostrar em uma conversa: [LinkedIn](https://www.linkedin.com/in/heitor-do-nascimento-diniz-8206b9148/).
