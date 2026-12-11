---
type: source
status: stable
updated: 2026-12-11
date: 2009
source: "live WebFetch"
url: "https://alistairmavin.com/ears/"
aliases: [EARS, Easy Approach to Requirements Syntax]
tags: [requirements, writing, reference]
---

# EARS — Easy Approach to Requirements Syntax

Página de Alistair Mavin ("Mav") sobre a notação EARS, lida em 2026-12-11
como referência geral, sem projeto específico em vista. A página não traz
data de atualização. O `date:` acima é o ano em que a notação foi
publicada (2009), conforme a própria página.

## O que é

EARS é uma forma de restringir de leve requisitos escritos em texto livre.
Usa poucas palavras-chave, cada uma marcando uma parte da frase, e as
partes aparecem sempre na mesma ordem, a da sequência no tempo. Mav e
colegas criaram a notação na Rolls-Royce PLC ao analisar as regras de
aeronavegabilidade do sistema de controle de um motor a jato. Essas regras
misturavam objetivos, requisitos implícitos e explícitos, listas e
orientações. Ao simplificá-las, notaram que os requisitos tinham estrutura
parecida e ficavam mais fáceis de ler quando as partes vinham sempre na
mesma ordem.

## Estrutura geral

`While <pré-condição opcional>, when <gatilho opcional>, the <sistema> shall <resposta>`

- zero ou mais pré-condições;
- zero ou um gatilho;
- exatamente um sistema;
- uma ou mais respostas.

## Padrões

| Padrão | Palavra-chave | Modelo | Exemplo da página |
|---|---|---|---|
| Ubíquo (sempre vale) | nenhuma | `The <sistema> shall <resposta>` | "The mobile phone shall have a mass of less than XX grams." |
| Por estado | While | `While <pré-condição>, the <sistema> shall <resposta>` | "While there is no card in the ATM, the ATM shall display “insert card to begin”." |
| Por evento | When | `When <gatilho>, the <sistema> shall <resposta>` | "When “mute” is selected, the laptop shall suppress all audio output." |
| Recurso opcional | Where | `Where <recurso incluído>, the <sistema> shall <resposta>` | "Where the car has a sunroof, the car shall have a sunroof control panel on the driver door." |
| Comportamento indesejado | If / Then | `If <gatilho>, then the <sistema> shall <resposta>` | "If an invalid credit card number is entered, then the website shall display “please re-enter credit card details”." |
| Complexo | combinação | `While <pré-condição>, when <gatilho>, the <sistema> shall <resposta>` | "While the aircraft is on ground, when reverse thrust is commanded, the engine control system shall enable reverse thrust." |

Segundo a página, um requisito complexo de comportamento indesejado também
leva o If/Then. Ela não dá um modelo para esse caso.

## O que a página afirma

- Reduz ou elimina os problemas comuns de requisitos escritos em linguagem
  natural. Requisito mal escrito se espalha para os níveis de baixo e vira
  instabilidade e risco de prazo e custo.
- Funciona bem para quem precisa escrever em inglês sem ser a língua
  nativa.
- É leve: pouco treino e nenhuma ferramenta especial.
- É usada por Airbus, Bosch, Dyson, Honeywell, Intel, NASA, Rolls-Royce e
  Siemens, e ensinada em universidades de vários países. A página não cita
  fonte nem artigo para isso `(unverified: só a afirmação da página)`.

## Ressalvas

- A página divulga o treinamento e a consultoria do próprio autor. Não
  lista artigos nem referências.
- Não diz nada sobre escrever EARS em outra língua.

## Perguntas em aberto

- As palavras-chave funcionam em pt-BR ("Enquanto / Quando / Onde /
  Se… então, o <sistema> deve…") sem perder a clareza da ordem fixa?
  Para confirmar, teste com requisitos reais de um PRD ou design doc do
  time.

## Ver também

- [[How to Write an Effective Software Design Document]], outra referência sobre escrever documento técnico antes de construir.
