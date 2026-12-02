# Serviço de redirecionamento

> Sistema inteligente de redirecionamento de problemas para determinados setores de uma empresa.

Desafio Técnico KODIE: IA e Automação.

---

## 1. Apresentação da Ideia

Imagine que você trabalha numa empresa onde todo chamado ou problema, por mais simples que seja precise ser redirecionado de maneira
manual para cada setor?

A ideia do Serviço de redirecionamento partiu dessa necessidade, a criação de um sistema inteligente que organiza, classifica e distribui
os chamados para seu setor de destino.

## 2. Problema Escolhido

O projeto tem como base o **caso 4.1 — Classificação de Mensagens** e o amplia com elementos dos outros três casos:

| Caso do desafio                |
| ------------------------------ | ----------------------------------------------------------------------- |
| **4.1 Classificação**          | Toda mensagem recebe categoria, setor responsável e sentimento          |
| **4.3 Organização de tarefas** | Cada mensagem vira um chamado com prioridade (baixa → crítica) e status |
| **4.4 Perguntas frequentes**   | Dúvidas respondidas automaticamente com base no **regimento interno**   |
| **4.2 Resumo automático**      | Todo dia às 18h a IA gera um resumo dos chamados para o síndico         |

## 3. Solução Proposta

**Como a IA participa:**

1. **Interpreta** a mensagem em linguagem natural.
2. **Classifica** em categoria, setor e urgencia.
3. **Resume** os chamados do dia para o setor.

## 4. Tecnologias Utilizadas

| Camada         | Tecnologia                                  |
| -------------- | ------------------------------------------- |
| IA             | **Google Gemini** (API REST, saída em JSON) |
| Back-end       | **Python 3.12 + FastAPI**                   |
| Automação      | **n8n** (3 fluxos)                          |
| Infraestrutura | **Docker + Docker Compose**                 |

## 5. Funcionamento do Sistema

### 5.1 Como a API recebe os dados

O n8n recebe a mensagem no formulário e faz um `POST /classificar`:

```json
[
  {
    "Texto": "Estou enfrentando problemas ao acessar meu sistema, peço que seja verificado com urgência.",

    "Remetente": "Kaique das Trocas",

    "submittedAt": "2026-12-02T16:33:13.583-05:00",

    "formMode": "test"
  }
]
```

### 5.2 Como a IA processa

A API monta o prompt. A resposta é validada:

```json
[
  {
    "setor": "suporte_ti",

    "urgencia": 3,

    "resumo": "Problema de acesso ao sistema relatado com urgência.",

    "confianca": 0.95
  }
]

```

## 6. Documentação do Fluxo de Automação

> Prints feitos no n8n 2.35 na pasta arquivosn8n.
> Cada passo a passo foi printado e anexado na pasta.

### 7.0 Fluxos completos

**Fluxo 1, atendimento de mensagens:** O Onform envia os dados do formulário para o editFields.

**Fluxo 2, recebimento das mensagens:** EditFields recebe os dados.

**Fluxo 3, HTTPRequest:** Ao receber os dados o HTTP faz a chamada pra API.


### 7.1 Execução bem-sucedida

![Execução com sucesso](docs/prints/04-execucao-sucesso.png)