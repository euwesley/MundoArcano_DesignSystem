# **Mundo Arcano — Estratégia de UX & Discovery (Duplo Diamante)**

Este documento estabelece as fundações estratégicas do produto utilizando o framework do **Duplo Diamante**. Nosso objetivo é compreender e desenhar a melhor experiência possível para o Mestre de Jogo (Game Master \- GM) no planejamento e condução de sessões de RPG de mesa (TTRPG).

## **1\. FASE 1: DESCOBRIR (Mapeamento de Dores & Oportunidades)**

O planejamento de uma campanha de RPG (*prep time*) é o maior obstáculo para a retenção e o engajamento dos Mestres de Jogo. Mestrar exige tempo, esforço criativo e domínio de regras complexas.

### **Desafios Identificados no Mercado Atual:**

* **Sobrecarga Cognitiva:** GMs precisam consultar múltiplos livros, gerenciar fichas de monstros, desenhar mapas e escrever narrativas simultaneamente.  
* **Falta de Contexto na IA:** Ferramentas de IA genéricas (como ChatGPT) alucinam regras e desconhecem o histórico da campanha ou as regras específicas de sistemas menos populares.  
* **Ruptura de Imersão Presencial:** Ferramentas digitais de mapas (VTTs) deitadas na mesa física costumam ser complexas de operar em uma TV ou projetor secundário, criando fricção no ritmo de jogo.

## **2\. FASE 2: DEFINIR (A Persona e a Proposta de Valor)**

### **Persona Primária: "O Mestre Ocupado"**

* **Perfil:** 25 a 45 anos, trabalha em tempo integral, joga RPG aos finais de semana com amigos (online ou presencialmente).  
* **Necessidade:** Reduzir o tempo de preparação de 4 horas por sessão para menos de 30 minutos, mantendo a riqueza narrativa e a precisão das regras.  
* **Frustração:** "Quero usar IA para criar aventuras, mas ela mistura regras de D\&D 5e com Tormenta 20 e não se lembra do livro que comprei ou do que aconteceu na sessão anterior."

### **Proposta de Valor do Mundo Arcano:**

1. **Assistente RAG com Milvus:** Respostas instantâneas e sem alucinações baseadas *exclusivamente* nos livros carregados pelo usuário.  
2. **Motor de Fichas Agnóstico:** Suporte a qualquer sistema de RPG do mercado através de layouts importáveis mapeados por IA.  
3. **Cartógrafo Instantâneo de Mesa:** Geração contextualizada de mapas de batalha táteis projetáveis em uma segunda tela com um único clique.

## **3\. PRINCÍPIOS DE UX/UI DA PLATAFORMA**

* **A Regra dos Três Cliques:** Qualquer regra de livro ou ficha de monstro deve ser encontrada ou gerada em menos de 3 cliques durante a sessão de jogo.  
* **Design Invisível:** A interface deve adotar uma estética escura (*Dark Mode* nativo místico) que não canse a vista do GM nem desvie o foco da narrativa e dos jogadores.  
* **Coexistência de Fluxos:** O editor de texto (História) e o copiloto de IA devem coexistir em um modelo flexível de tela dividida (*split-screen*), respeitando a Heurística de Flexibilidade e Eficiência de Uso.