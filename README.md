# 🤖 Triagem Inteligente de Candidatos

Automação no-code desenvolvida com **Make (Integromat)** + **Google Gemini** que realiza triagem automática de currículos recebidos por e-mail, classifica candidatos com IA e responde automaticamente com o tom adequado a cada situação.

> Projeto de portfólio — curso de Inteligência Artificial e Automação Digital | UNIFECAF + Rocketseat

---

## 📌 Sobre o projeto

Empresas recebem dezenas de currículos por vaga. O RH perde horas lendo candidatos fora do perfil. Este sistema automatiza a triagem inicial, deixando o time humano focado apenas nos casos que realmente precisam de análise.

O fluxo recebe o e-mail, analisa o currículo com IA, classifica o candidato e responde automaticamente — tudo sem intervenção humana, exceto nos casos ambíguos onde o sistema aciona o RH para revisão (HITL).

---

## ✨ Funcionalidades

- **Recepção automática** de currículos por e-mail
- **Deduplicação** — candidatos que já enviaram e-mail antes são ignorados
- **Análise com IA** (Google Gemini) — lê o currículo e o perfil da vaga e retorna score 0–100 com justificativa
- **Classificação em 4 categorias**: aprovado / em análise / rejeitado / irrelevante
- **Resposta automática** ao candidato com tom adequado à classificação
- **HITL (Human in the Loop)** — candidatos em análise geram notificação ao RH para revisão humana
- **Registro completo** em Google Sheets com histórico de todas as triagens

---

## ✨ URL Projeto

https://us2.make.com/public/shared-scenario/3qIy8A9RTNa/integration-gmail-google-sheets

---

## 📧 Visualização

![Fluxograma](screenshots/Fluxograma.png)

--

## 🏗️ Arquitetura do fluxo

![Fluxo completo no Make](screenshots/ImagemFluxoCompleto.png)

O cenário é composto por **10 módulos** organizados em 3 camadas:

**Camada 1 — Entrada e validação**
| Módulo | App | Função |
|--------|-----|--------|
| ① | Gmail — Watch emails | Gatilho: detecta e-mail novo na caixa |
| ② | Google Sheets — Search rows | Verifica se o candidato já enviou antes |
| ③ | Filter | Bloqueia candidatos duplicados |
| ④ | Filter | Bloqueia e-mails vazios ou sem conteúdo |

**Camada 2 — Análise com IA**
| Módulo | App | Função |
|--------|-----|--------|
| ⑤ | Google Drive — Get a file | Lê o perfil da vaga (contexto para a IA) |
| ⑥ | Google Gemini AI | Analisa o currículo e retorna JSON estruturado |
| ⑦ | Tools — Set variable | Limpa possíveis artefatos do JSON |
| ⑧ | Tools — Parse JSON | Transforma o JSON em campos acessíveis |

**Camada 3 — Decisão e roteamento**
| Módulo | App | Função |
|--------|-----|--------|
| ⑨ | Router | Ramifica para 4 caminhos conforme classificação |
| ⑩ | Gmail + Google Sheets | Responde ao candidato e registra no histórico |

---

## 📧 Demonstração

### E-mail recebido com a candidatura

![E-mail recebido](screenshots/EmailRecebidoCandidato.png)

### Resposta automática enviada ao candidato (classificação: em análise)

![E-mail enviado ao candidato](screenshots/EmailEnviadoCandidato.png)

### Notificação ao RH para revisão humana (HITL)

![E-mail enviado ao RH](screenshots/EmailEnviadoRHAnalise.png)

---

## 🧠 Como a IA decide

O Google Gemini recebe dois contextos:

1. **Perfil da vaga** — arquivo `.txt` no Google Drive com requisitos obrigatórios, desejáveis e critérios de score
2. **Currículo** — corpo do e-mail enviado pelo candidato

E retorna um JSON estruturado:

```json
{
  "classificacao": "em_analise",
  "score": 55,
  "nome_candidato": "Diego",
  "pontos_positivos": "Forte conhecimento em Java, Spring Boot e APIs REST",
  "pontos_negativos": "Lacunas na experiência mínima de 3 anos e inglês técnico",
  "justificativa": "Perfil técnico sólido nos requisitos obrigatórios, mas com lacunas pontuais que requerem avaliação humana."
}
```

### Critérios de classificação

| Classificação | Score | Ação                                                        |
| ------------- | ----- | ----------------------------------------------------------- |
| `aprovado`    | ≥ 70  | Resposta positiva ao candidato + registro na planilha       |
| `em_analise`  | 40–69 | Resposta ao candidato + notificação ao RH (HITL) + registro |
| `rejeitado`   | < 40  | Resposta respeitosa ao candidato + registro                 |
| `irrelevante` | —     | E-mail não é currículo — fluxo encerra sem resposta         |

---

## 🛡️ Tratamento de casos de borda

| Cenário                           | Como é tratado                                         |
| --------------------------------- | ------------------------------------------------------ |
| Mesmo candidato envia 2x          | Detectado pelo Sheets Search — segundo e-mail ignorado |
| E-mail vazio ou muito curto       | Filter bloqueia antes de chamar a IA                   |
| Spam ou texto aleatório           | Gemini classifica como `irrelevante` — sem resposta    |
| Gemini retorna JSON com backticks | Set variable limpa antes do Parse JSON                 |

---

## 📁 Estrutura do repositório

```
make-analisador-curriculos/
├── screenshots/
│   ├── ImagemFluxoCompleto.png       # Fluxo completo no Make
│   ├── EmailRecebidoCandidato.png    # E-mail de candidatura recebido
│   ├── EmailEnviadoCandidato.png     # Resposta automática ao candidato
│   └── EmailEnviadoRHAnalise.png     # Notificação HITL ao RH
├── contexto_vaga.txt                 # Perfil da vaga (sobe no Google Drive)
├── prompts_e_templates_make.txt      # Prompts e templates prontos para o Make
├── triagem_candidatos.xlsx           # Planilha Google Sheets estruturada
└── README.md
```

---

## 🚀 Como replicar

### Pré-requisitos

- Conta no [Make](https://make.com) (plano gratuito funciona)
- Conta Google com acesso a Gmail, Sheets e Drive
- Chave de API do [Google Gemini](https://aistudio.google.com/app/apikey) (gratuita)

### Passo a passo

1. **Suba o arquivo de vaga** — faça upload do `contexto_vaga.txt` no Google Drive e copie o File ID da URL
2. **Importe a planilha** — abra o `triagem_candidatos.xlsx` e converta para Google Sheets (ou crie manualmente com as colunas da aba Histórico)
3. **Crie o cenário no Make** — adicione os módulos na ordem indicada na arquitetura acima
4. **Configure cada módulo** — use o arquivo `prompts_e_templates_make.txt` como referência para prompts, templates e variáveis
5. **Teste com Run once** — envie um e-mail de candidatura fictício e valide cada módulo
6. **Ative o cenário** — ligue o toggle para monitoramento contínuo

---

## 🔍 Diferenciais técnicos

- **HITL (Human in the Loop)** — candidatos ambíguos não são descartados nem aprovados automaticamente. O sistema reconhece os próprios limites e aciona revisão humana
- **Deduplicação** — o banco de dados (Sheets) é consultado antes da IA para evitar reprocessamento e gasto desnecessário de operações
- **JSON estruturado** — o Gemini não retorna texto livre mas sim um schema definido, garantindo que cada campo seja acessível individualmente no Make
- **Limpeza defensiva** — o módulo Set variable garante que variações no output da IA (backticks, markdown) não quebrem o Parse JSON
- **Separação de contextos** — o perfil da vaga fica num arquivo externo no Drive, não hardcoded no prompt. Trocar de vaga = trocar o arquivo

---

## 🛠️ Tecnologias

![Make](https://img.shields.io/badge/Make-6d00cc?style=for-the-badge&logo=make&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=google-sheets&logoColor=white)
![Google Drive](https://img.shields.io/badge/Google%20Drive-4285F4?style=for-the-badge&logo=google-drive&logoColor=white)

---

## 👨‍💻 Autor

**Diego Rapichan**
Desenvolvedor com background em sistemas de informação e gestão, atualmente focado em automação, inteligência artificial e desenvolvimento full stack.

[![GitHub](https://img.shields.io/badge/GitHub-DiegoRapichan-181717?style=flat&logo=github)](https://github.com/DiegoRapichan)

---

<!-- > Este projeto faz parte de um portfólio de automações que inclui também um **Monitor Financeiro Inteligente** (Make + Gemini + agendamento) e um **Chatbot de Vendas** (Node.js + Telegram + SQLite + Gemini). -->
