# **Mundo Arcano — Especificação de UX de Performance: Splash Screen & Skeleton Loaders**

Este documento detalha o design de experiência do usuário para neutralizar a percepção de latência no carregamento do runtime .NET 10 Blazor WebAssembly (WASM).

## **1\. JORNADA DE CARREGAMENTO (ESTADOS DE TRANSIÇÃO)**

\[Mestre acessa URL\] ➔ \[FASE 1: Splash Screen (HTML/CSS Puro)\] (TTV \< 500ms)  
                             │ (Download do runtime .NET 10 WASM)  
                             ▼  
                    \[FASE 2: Skeleton Loaders\] (Montando a estrutura do app)  
                             │ (Dados retornados das APIs / Milvus)  
                             ▼  
                    \[FASE 3: UI Totalmente Ativa\] (Mestre interage)

## **2\. FASE 1: SPLASH SCREEN (IMERSIVO & LEVE)**

O Splash Screen é escrito diretamente no arquivo de entrada do Blazor (ex: workspace_prototipo.html). Ele não pode depender de JavaScript pesado ou do carregamento do framework para ser exibido.

### **Elementos Visuais:**

* **Fundo de Tela:** Gradiente profundo escuro (\#07070a para \#0f0f15).  
* **Símbolo de Runa Central:** Símbolo místico de runa com animação de pulsação suave em CSS.  
* **Mensagens Místicas Rotativas (Microcopy):** Textos que mudam a cada 1.5 segundos para engajar o usuário enquanto o download do runtime ocorre.

### **Roteiro de Mensagens (Microcopy de RPG):**

1. *"Invocando compêndios no plano digital..."* (0.0s \- 1.5s)  
2. *"Sintonizando a conexão com o banco vetorial Milvus..."* (1.5s \- 3.0s)  
3. *"Abrindo portais para a API do Gemini..."* (3.0s \- 4.5s)  
4. *"Folheando pergaminhos de regras antigas..."* (4.5s \- 6.0s)  
5. *"Organizando dados na estante do Mestre..."* (6.0s+)

## **3\. FASE 2: SKELETON LOADERS (WORKSPACE SPLIT-SCREEN)**

Assim que o Blazor é inicializado, o Splash Screen é removido por um efeito de fade-out. No entanto, como as chamadas do Milvus e do Gemini levam tempo para retornar, exibimos os **Skeletons** (blocos cinzas animados que imitam o layout final das colunas).

### **Layout dos Skeletons:**

* **Painel Esquerdo (Editor):**  
  * Uma linha simulando o título do capítulo com pulsação lenta.  
  * 3 blocos horizontais simulando parágrafos de texto da história.  
* **Painel Direito (Assistente):**  
  * Um círculo e 3 linhas simulando o chat de IA ativo.  
  * Uma caixa retangular simulando o gerador de mapas.

### **CSS de Pulsação (Shimmer Effect):**

@keyframes shimmer {  
  0% { background-position: \-200% 0; }  
  100% { background-position: 200% 0; }  
}

.skeleton-shimmer {  
  background: linear-gradient(90deg, \#15151e 25%, \#222230 50%, \#15151e 75%);  
  background-size: 200% 100%;  
  animation: shimmer 1.5s infinite linear;  
}  
