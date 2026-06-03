# **Mundo Arcano — Análise da Stack de Tecnologia (.NET 10 & Blazor WASM)**

Este documento avalia o impacto da escolha tecnológica da stack na experiência do usuário (UX/UI) e propõe soluções de design para mitigar suas restrições técnicas.

## **1\. VANTAGENS DE UX COM BLAZOR & .NET 10**

* **Contratos Unificados (Single Source of Truth):** A utilização de Blazor WebAssembly permite compartilhar diretamente os Modelos/DTOs do C\# entre o backend e o frontend. Isto garante consistência absoluta em dados críticos como fichas de monstros, cálculos de dados e regras matemáticas de combate.  
* **Velocidade de Execução em Lógica de RPG:** Cálculos complexos no cliente (como rolagens de dados em massa com modificadores de regras complexas do sistema) são executados com velocidade quase nativa graças ao WebAssembly, sem sobrecarregar o servidor do backend.  
* **Segurança Nativa (OWASP):** O ecossistema .NET oferece excelentes proteções prontas para usar contra CSRF, XSS e injeções de SQL, garantindo que o conteúdo proprietário dos PDFs carregados pelos usuários permaneça seguro e privado nas suas partições.

## **2\. DESAFIOS DE UX & MITIGAÇÃO DO CARREGAMENTO INICIAL (Cold Start)**

### **O Problema:**

O Blazor WebAssembly faz o download do runtime do .NET 10 (arquivos .wasm) e as DLLs da aplicação para o navegador do usuário no primeiro carregamento. Isto pode causar um atraso perceptível de 3 a 8 segundos (tela em branco ou cinza), dependendo da conexão de rede do mestre de jogo.

### **Soluções de Design Aplicadas no Mundo Arcano:**

1. **Splash Screen Leve em Vanilla CSS:** Exibição imediata de uma tela de carregamento com arte de fantasia e textos interativos em menos de 100ms. O usuário sabe imediatamente que a plataforma está carregando e não que está "morta".  
2. **Skeleton Loaders:** Assim que o runtime carrega, a tela transiciona suavemente para a estrutura do workspace em modo "esqueleto" antes de receber os dados em tempo real do banco de dados.  
3. **Pre-rendering e Caching:** Ativação do caching do navegador para as DLLs estáticas da aplicação. O tempo de espera inicial só existirá no primeiro carregamento ou após atualizações críticas do sistema.