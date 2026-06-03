# **Mundo Arcano — Arquitetura de Base de Dados Vetorial Milvus**

Este documento serve de especificação técnica para a equipe de backend implementar a base de dados de vetores **Milvus**, garantindo suporte de alta performance às consultas semânticas do assistente de IA.

## **1\. ARQUITETURA DA COLEÇÃO (Schema no Milvus)**

A coleção principal para a gestão de documentos de regras e campanhas será estruturada com o seguinte esquema:

* **Nome da Coleção:** biblioteca\_arcana  
* **Métrica de Distância:** COSINE (Métrica ideal para comparação de embeddings de texto).  
* **Índice de Pesquisa:** HNSW (Hierarchical Navigable Small World, ideal para pesquisas de alta velocidade com baixo consumo de memória).

### **Campos de Metadados de Cada Vetor (Chunk):**

{  
  "id": "int64 (Primary Key, AutoID=True)",  
  "vector": "float\_vector (Dimensão: 1536 ou 768 dependendo do modelo de Embeddings)",  
  "user\_id": "string (Particionamento lógico/Controle de acessos)",  
  "book\_id": "int64 (Identificador único do PDF)",  
  "chapter\_id": "int64 (Identificador do capítulo)",  
  "page\_number": "int32 (Página física do PDF para citação na UI)",  
  "content\_type": "string ('rule' | 'lore' | 'monster\_stats' | 'item')",  
  "raw\_text": "string (O texto original do bloco para ser injetado no Gemini)"  
}

## **2\. FLUXO DE CONSULTA HÍBRIDA (Scalar \+ Vector Search)**

A interface de usuário do Mundo Arcano permite gerenciar o contexto dinamicamente. O backend deve traduzir as seleções da UI em expressões booleanas de filtragem escalar no Milvus antes de realizar a pesquisa vetorial.

### **Exemplo de Expressão de Filtro Gerada pela Interface:**

Se o GM fizer uma pergunta no chat com o filtro ativo para o "Livro do Jogador" (ID 12), mas tiver desativado o Capítulo de Magias (ID 5), a chamada ao Milvus será estruturada assim:

\# Filtro escalar aplicado em tempo de execução no Milvus  
expr \= "user\_id \== 'user\_883a' AND book\_id \== 12 AND chapter\_id \!= 5"

\# Execução da pesquisa vetorial de similaridade  
results \= milvus\_client.search(  
    collection\_name="biblioteca\_arcana",  
    data=\[query\_vector\],  
    filter=expr,  
    limit=3, \# Recuperar os 3 blocos mais relevantes  
    output\_fields=\["raw\_text", "page\_number", "content\_type"\]  
)

### **Resolução de Alucinações:**

Ao limitar a pesquisa vetorial através de filtros escalares dinâmicos suportados pelo Milvus, o Mundo Arcano reduz drasticamente a taxa de alucinação do Gemini, forçando a IA a responder apenas com regras válidas presentes nos documentos ativados pelo usuário.