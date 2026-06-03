# **Mundo Arcano — Handoff de APIs, Payload Schemas e Comunicação em Tempo Real**

Este documento técnico serve como guia de integração (Handoff) entre o Frontend (UI/UX) e o Backend (Python, FastAPI, Milvus, WebSockets) para garantir que as interações físicas e virtuais da mesa de RPG respondam em tempo de execução de jogo (latência inferior a 100ms).

## **1\. TOPOLOGIA DE COMUNICAÇÃO (Sincronização de Telas)**

Para que os comandos de rotação, grid e troca de imagens na TV dos jogadores respondam instantaneamente aos cliques do mestre, suportamos duas arquiteturas de comunicação:

### **Cenário A: Mesmo Computador (Mestre usa duas saídas de vídeo)**

* **Método:** Direct Window Reference (HTML5 Window API).  
* **Fluxo:** O painel do mestre abre a janela secundária usando window.open e mantém a referência em memória (playerWindow). O envio de estados é feito via manipulação direta do DOM ou postMessage().  
* **Vantagem:** Latência absoluta de **0ms**, sem uso de banda de rede.

### **Cenário B: Dispositivos Diferentes (Mestre usa Tablet/Note e TV roda em um Raspberry Pi/Console)**

* **Método:** WebSockets Full-Duplex (Servidor em FastAPI).  
* **Fluxo:** Ambas as telas se conectam a uma sala websocket única usando o ID da Campanha.  
* **Vantagem:** Permite que o mestre controle a TV deitada na mesa usando o próprio celular ou tablet do outro lado da sala.

\[ Mestre (Tablet) \] ➔ websocket.send(state) ➔ \[ FastAPI Server \]  
                                                      │ (Sub-50ms)  
\[ TV do Jogador (Mesa) \] ◄── websocket.broadcast ─────┘

## **2\. SCHEMA DE ESTADO DA PROJEÇÃO (WebSockets / PostMessage)**

Toda vez que o mestre altera uma configuração visual no painel do Cartógrafo ou no Motor de Fichas, este payload JSON condensado é transmitido para manter as telas em perfeita sincronia:

{  
  "event": "PROJECTION\_STATE\_UPDATE",  
  "campaign\_id": "ruinas\_thandar\_123",  
  "timestamp": 1718304910,  
  "data": {  
    "active\_asset": {  
      "type": "map",   
      "url": "https://images.unsplash.com/photo-1475113548554-5a36f1f523d6?q=80\&w=600",  
      "title": "A Estrada de Ferro Abandonada"  
    },  
    "display\_settings": {  
      "grid\_active": true,  
      "grid\_size\_px": 50,  
      "rotation\_degrees": 90,  
      "scale\_mode": "cover"  
    }  
  }  
}

### **Explicação dos Atributos de UX:**

* active\_asset.type: Controla se a tela do jogador está exibindo um "map" (que requer renderização de grid) ou um "portrait" (retrato de NPC/monstro, que desativa o grid para focar na arte conceitual).  
* display\_settings.rotation\_degrees: Ângulo da imagem (0, 90, 180, 270). O CSS do frontend do jogador aplica transição de rotação via transform: rotate(Xdeg);.  
* display\_settings.scale\_mode: "contain" (ajusta mantendo proporção e margens escuras) ou "cover" (estica o mapa para preencher todas as bordas físicas da TV).

## **3\. QUERY PAYLOAD: CONSULTA DINÂMICA AO MILVUS (RAG)**

Quando o mestre digita no Chat Contextual, a interface envia o prompt do usuário juntamente com o **estado ativo dos filtros da Biblioteca**.

Se o mestre desativar um livro ou capítulo no modal de fontes da UI, o backend traduz essas exclusões diretamente em **Expressões de Filtragem Escalar do Milvus** para que a busca semântica ignore esses pedaços de texto.

### **Endpoint: POST /api/v1/rag/query**

#### **Requisição (Frontend ➔ Backend)**

{  
  "user\_id": "mestre\_123",  
  "campaign\_id": "ruinas\_thandar\_123",  
  "query\_text": "Quais são as resistências naturais e fraquezas de um goblin?",  
  "active\_filters": {  
    "book\_ids": \[101, 103\],  
    "excluded\_chapter\_ids": \[5, 12\],  
    "content\_types": \["monster\_stats", "rules"\]  
  }  
}

#### **Tratamento de Expressão Escalar no Backend (FastAPI / PyMilvus)**

O backend Python recebe os filtros de UI e constrói a string de consulta booleana que o Milvus lê nativamente:

\# O compilador Python do backend transforma o JSON da UI nesta query otimizada:  
expr \= (  
    "user\_id \== 'mestre\_123' AND "  
    "book\_id in \[101, 103\] AND "  
    "chapter\_id not in \[5, 12\] AND "  
    "content\_type in \['monster\_stats', 'rules'\]"  
)

\# A busca vetorial do Milvus é feita em milissegundos usando a filtragem escalar  
results \= milvus\_client.search(  
    collection\_name="biblioteca\_arcana",  
    data=\[query\_vector\],  
    filter=expr,  
    limit=3,  
    output\_fields=\["raw\_text", "page\_number", "book\_name"\]  
)

## **4\. SCHEMA DO ENGINE DE FICHAS (Agnóstico estilo Firecast)**

Para alimentar o motor de fichas de qualquer sistema, o backend recebe o arquivo de layout e as tags de mapeamento que a IA lerá para preencher os dados.

### **Endpoint: POST /api/v1/sheets/layout**

#### **Requisição de Cadastro de Layout**

{  
  "system\_name": "Tormenta 20",  
  "file\_type": "json\_template",  
  "mappings": \[  
    {  
      "field\_id": "t20\_forca",  
      "field\_label": "Força",  
      "ai\_semantic\_tag": "strength\_modifier"  
    },  
    {  
      "field\_id": "t20\_pv\_atual",  
      "field\_label": "PV Atuais",  
      "ai\_semantic\_tag": "current\_hit\_points"  
    },  
    {  
      "field\_id": "t20\_magias",  
      "field\_label": "Habilidades e Magias",  
      "ai\_semantic\_tag": "spellcasting\_actions"  
    }  
  \]  
}

### **Endpoint: POST /api/v1/sheets/generate**

Quando o mestre clica em "Invocar Bloco de Estatísticas" na UI, o Gemini é instruído a retornar os dados estruturados no formato exato que o layout cadastrado espera:

#### **Retorno do Backend (Pronto para renderização de ficha na UI)**

{  
  "status": "success",  
  "npc\_data": {  
    "layout\_system": "Tormenta 20",  
    "rendered\_fields": {  
      "t20\_forca": "+3",  
      "t20\_pv\_atual": "22",  
      "t20\_magias": \[  
        {"name": "Seta Infalível de Talude", "cost": "1 PM", "effect": "Causa 1d4+1 de dano de essência."}  
      \]  
    },  
    "visual\_prompt\_suggestion": "Orc shaman, tribal markings, holding bone staff, digital fantasy art style"  
  }  
}

## **5\. PIPELINE DO CARTÓGRAFO (API de Geração de Mapas)**

Para que a geração de mapas seja rápida e evite prompts vazios dos usuários, o compilador de prompts da plataforma converte o clique das opções visuais do mestre em variáveis de engenharia de prompt otimizadas para modelos de imagem (Stable Diffusion / Imagen 4).

### **Endpoint: POST /api/v1/cartography/generate**

#### **Requisição (Enviada pelo botão "Gerar Mapa Tático")**

{  
  "user\_id": "mestre\_123",  
  "combat\_context\_summary": "4 Goblins de emboscada na floresta neblinosa com carcaças de cavalos bloqueando o caminho de terra.",  
  "parameters": {  
    "style": "digital",  
    "terrain": "floresta",  
    "lighting\_weather": "noturno",  
    "grid\_overlay\_request": true  
  }  
}

#### **Processamento Interno do Backend (Compilação do Prompt de IA)**

O backend concatena as variáveis de estilo estruturadas com a descrição do combate para gerar o prompt perfeito:

\# prompt\_compiled \= f"Top-down tactical battlemap, {parameters\['style'\]} fantasy art, grid layout, {parameters\['terrain'\]} terrain, {parameters\['lighting\_weather'\]} lighting, {combat\_context\_summary}, high-resolution RPG map asset"

\# Resultado Enviado para a API de Imagem:  
\# "Top-down tactical battlemap, digital fantasy art, grid layout, floresta terrain, noturno lighting, 4 Goblins de emboscada na floresta neblinosa com carcaças de cavalos bloqueando o caminho de terra, high-resolution RPG map asset"  
