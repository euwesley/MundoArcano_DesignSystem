# **Mundo Arcano — Arquitetura de Informação & Engenharia de Fichas**

Este documento define a organização estrutural da plataforma e especifica o funcionamento técnico do motor de fichas dinâmicas e geração de cartografia.

## **1\. SITEMAP DA PLATAFORMA**

A interface do Mundo Arcano está dividida em três ambientes bem definidos para evitar confusão operacional durante a sessão de jogo:

\[Mundo Arcano \- Painel Principal\]  
  │  
  ├── 📚 Biblioteca Arcana (Gestão de Conhecimento RAG)  
  │     ├── Importação de Livros (Processador de PDF para Milvus)  
  │     ├── Gestor de Fontes Ativas (Seleção por Capítulo)  
  │     └── Biblioteca de Templates de Ficha (Mapeador JSON)  
  │  
  ├── ⚔️ Workspace de Campanha (Tela Dividida)  
  │     ├── Editor Lateral Esquerdo (História, Atos, Cenas, Notas)  
  │     └── Copiloto Lateral Direito (Chat de IA, Cartógrafo, Fichas)  
  │  
  └── 🎨 Mapoteca & Grimório (Assets Guardados)  
        ├── Galeria de Mapas Táticos Gerados  
        └── Bestiário Dinâmico de NPCs e Criaturas

## **2\. ENGINE DE FICHAS AGNÓSTICA (Estilo Firecast)**

Para suportar qualquer sistema de RPG, o Mundo Arcano adota um sistema de templates de layout interpretados por IA.

### **Fluxo de Mapeamento do Layout:**

1. **Importação do Template:** O GM importa um arquivo estruturado (.json ou .html) contendo o esqueleto visual e os campos da ficha (ex: Força, Destreza, HP, Sanidade).  
2. **Mapeamento de Tags de IA:** A interface lê o esqueleto e pede ao GM para associar os campos visuais a intenções semânticas que o Gemini compreende (ex: associar pv\_max à intenção hit\_points).  
3. **Interpretação e Geração:** Quando o GM pede para gerar um monstro ou NPC no chat, a IA utiliza estes mapeamentos para preencher exatamente os campos do layout fornecido, mantendo o visual e as regras do sistema pretendido.

## **3\. CONSTRUTOR VISUAL DE MAPAS DE BATALHA**

Em vez de forçar o GM a criar prompts complexos de IA, a plataforma converte cliques na interface num prompt de alta qualidade técnica de cartografia:

\[Seleção na UI: Floresta\] \+ \[Seleção na UI: Névoa Noturna\] \+ \[Input Livre: Estrada e Ponte de Ferro\]  
                             │  
                             ▼  
       \[Compilador de Prompt do Mundo Arcano\]  
"Top-down battlemap, 2D grid style, dense forest, misty night,   
 abandoned railway tracks and bridge, high detail, tabletop RPG battlemap"  
