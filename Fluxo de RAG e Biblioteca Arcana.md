# **Mundo Arcano — Biblioteca Arcana & Processamento de Documentos RAG**

Este documento detalha o fluxo de usabilidade (*User Flow*) e a engenharia de interface para a importação e ativação de livros digitais (PDFs de RPG) no contexto de inteligência artificial.

## **1\. USER FLOW: IMPORTAÇÃO E PROCESSAMENTO DO LIVRO**

\[Painel Biblioteca\] ➔ \[Arrastar PDF\] ➔ \[Análise Visual (OCR)\] ➔ \[Chunking & Embeddings\] ➔ \[Indexação Milvus\]

1. **Upload Intuitivo:** O usuário acessa a "Biblioteca Arcana" e arrasta um PDF de regras (ex: *Manual do Jogador*).  
2. **Feedback Místico de Carregamento:** Para camuflar o tempo de processamento de rede e OCR (que pode levar minutos), a interface apresenta mensagens temáticas baseadas na lore do RPG (ex: *"Sintonizando pergaminhos com o plano astral..."*).  
3. **Chunking Inteligente de Tabelas:** O extrator backend identifica tabelas de regras (frequentes em RPG) e converte-as em tabelas estruturadas Markdown antes de enviá-las para o banco vetorial, prevenindo a quebra de dados e perda de significado.

## **2\. A METÁFORA DO "FOCO DA IA" (DM SCREEN DIGITAL)**

Para evitar lentidão e custos elevados de tokens no Gemini, o mestre pode limitar visualmente a base de dados que a IA irá ler.

### **O Componente Visual:**

Na interface da biblioteca, cada livro é representado por uma carta. Ao expandir o livro, o GM vê a árvore de capítulos com caixas de seleção (*checkboxes*).

* **Capítulo 1 (Criação de Personagens):** \[ \] Desativado (Útil apenas antes da campanha).  
* **Capítulo 9 (Combate):** \[X\] Ativado (Consultado constantemente durante a sessão).  
* **Capítulo 11 (Bestiário):** \[X\] Ativado (Para invocação rápida de criaturas).

### **Resultado Semântico:**

Quando o GM faz uma pergunta no chat, o sistema injeta na consulta do Milvus filtros específicos para pesquisar apenas nos capítulos ativados, economizando recursos e reduzindo a latência de resposta.