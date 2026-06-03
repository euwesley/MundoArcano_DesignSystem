# HABILIDADE: PADRÕES DE COMPONENTES BLAZOR (RCL)

Este documento descreve as habilidades e padrões avançados para o desenvolvimento de Razor Class Libraries (RCL) no ecossistema do Mundo Arcano.

---

## 💎 Padrões de Encapsulamento

1. **Escopo de CSS Isolado**:
   - Cada componente Razor deve utilizar CSS isolado. Para um componente `MACard.razor`, o estilo deve ficar em `MACard.razor.css`.
   - O build do Blazor agrupará todos os estilos isolados em um único arquivo de saída: `[NomeDoAssembly].styles.css`.
   - Estilos globais e compartilhados pertencem ao `theme.css` e são carregados no topo da aplicação.

2. **Propriedades Estáticas (Static Assets)**:
   - Ativos estáticos (como fontes e imagens geradas por IA) dentro da pasta `wwwroot` de uma Razor Class Library são acessados externamente pelas aplicações consumidoras através da rota:
     `_content/[NomeDoProjetoRCL]/[CaminhoDoAtivo]`
   - Exemplo para acessar o dado rúnico:
     `<img src="_content/MundoArcano.DesignSystem/d20_glowing.png" />`

3. **Parâmetros (`[Parameter]`) e Eventos (`[EventCallback]`)**:
   - Mantenha os componentes o mais puros e "burros" possíveis do ponto de vista de banco de dados e lógica pesada.
   - Use parâmetros simples para preencher dados textuais e numéricos, e repasse comandos usando o `ICommandDispatcher` ou eventos locais para comunicar ações ao pai.
