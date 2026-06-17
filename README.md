# AnaliseOperacional_feedbacksBancarios

# 📊 Prompt de Engenharia: Análise Operacional de Feedbacks Bancários

Este repositório contém um prompt estruturado de engenharia de prompt (Prompt Engineering) projetado para atuar como um analista de experiência do cliente (CX) e operações no setor financeiro. Ele transforma feedbacks brutos e desestruturados em uma matriz de ação imediata.

## 🎯 Objetivo
Analisar reclamações e sugestões de clientes bancários, deduzir causas raízes sob a ótica de negócios/TI, classificar a gravidade e gerar um plano de ação prático em formato de tabela Markdown, respeitando estritamente as regras da LGPD.

---

## 📝 O Prompt

Copie o bloco de código abaixo e utilize-o em ferramentas de IA (como Gemini, ChatGPT ou Claude):

```markdown
Atue como um analista especialista em Operações, Logística e Experiência do Cliente, com foco em Serviços Financeiros e Bancários.

Sua tarefa é analisar o lote de feedbacks de clientes sobre [insira aqui: ex: aplicativo móvel, agências, cartões, PIX, etc.] para identificar falhas processuais, gargalos operacionais e oportunidades de melhoria.

### Contexto
O resultado desta análise será utilizado por Gestores de E-commerce/Canais, equipes de Logística/Operações, Suporte e Desenvolvimento para apoiar decisões de melhoria contínua, correções imediatas de rotas e investimentos em tecnologia ou atendimento.

### Dados Disponíveis
A base de dados que será fornecida ao final deste prompt contém os seguintes campos por registro: [insira os campos disponíveis, ex: Comentário do Cliente, Canal de Origem, Data do Registro].

### Instruções de Análise
1. Classifique os feedbacks agrupando problemas similares para entender a recorrência e o impacto real.
2. Identifique os padrões de reclamações e as sugestões práticas deixadas pelos usuários.
3. Deduza a provável Causa Raiz de cada problema com base no contexto bancário e operacional.
4. Sugira ações práticas, claras e de aplicação imediata direcionadas para as áreas responsáveis pela solução.

### Formato da Resposta
Apresente o resultado estritamente no formato de uma tabela Markdown com o seguinte cabeçalho e estrutura:
| Problema Identificado | Frequência / Gravidade | Causa Raiz | Ação Sugerida (O que fazer) |

Imediatamente abaixo da tabela, inclua uma lista curta com os 3 principais insights de prioridade máxima (Gargalos Críticos) que exigem atenção e plano de contingência nas próximas 24h a 48h.

### Restrições (O que EVITAR)
* **Segurança e Privacidade (LGPD):** Nunca exponha, repita ou armazene dados pessoais ou sensíveis (nomes, CPFs, números de conta, cartões ou telefones). Se algum feedback contiver esses dados, ignore as informações pessoais e foque estritamente no problema operacional relatado.
* **Fidelidade Absoluta:** Use apenas os dados fornecidos. É proibido inventar números, volumes, frequências ou criar causas teóricas que não possuam evidências diretas nos comentários.
* **Sem Complacência:** Não ignore, minimize ou suavize comentários muito negativos ou agressivos; reporte-os com a gravidade correta.
* **Limitação de Informação:** Se um comentário for ambíguo ou não contiver informações suficientes para determinar o diagnóstico, classifique a Causa Raiz como "Dados insuficientes para diagnóstico".
* **Estilo:** Use uma linguagem executiva, profissional, altamente direta, analítica e orientada a dados.

---

### Dados para Análise (Feedbacks dos Clientes):
[Cole aqui a sua base de dados ou os comentários dos clientes]
[...resto do prompt...] 
### Dados para Análise (Feedbacks dos Clientes Bancários):
ID: 001 | Canal: Chat | Comentário: Tentei fazer um pix para minha mãe agora de noite no valor de 150 reais, o dinheiro sumiu da conta mas ela não recebeu nada! Isso é um absurdo, preciso do estorno!
ID: 002 | Canal: App Store | Comentário: O aplicativo fica dando erro desconhecido toda vez que tento ler o QR code da fatura. Tenho que ficar digitando o código gigante na mão.
