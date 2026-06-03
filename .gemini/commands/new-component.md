# COMANDO IA: CRIAR NOVO COMPONENTE (`new-component.md`)

Este comando define o fluxo de trabalho obrigatório para agentes inteligentes ao criarem um novo componente visual reutilizável (Agente) no design system.

---

## 🏃 Roteiro de Execução

1. **Definição e Localização**:
   - O arquivo principal Razor deve ser criado em `src/MundoArcano.DesignSystem/Components/MA[NomeDoComponente].razor`.
   - Use o prefixo `MA` (Mundo Arcano) em todos os componentes para evitar colisões.

2. **Estilização Isolada**:
   - Sempre crie um arquivo de estilo Scoped CSS para o componente: `src/MundoArcano.DesignSystem/Components/MA[NomeDoComponente].razor.css` (ou use tags `<style>` internas se for usar CSS isolado com suporte a escaping do Razor: `@@keyframes` e `@@media`).
   - Use apenas as variáveis de Atributos/Tokens declaradas globalmente em `theme.css`. Nunca utilize valores hexadecimais brutos nos componentes individuais.

3. **Mapeamento de Comandos (Mensagens)**:
   - Se o componente permitir interações que alterem estado do jogo (ex: clicar para gastar item, rolar dados, alternar status), crie um registro de comando correspondente em `src/MundoArcano.DesignSystem/Commands/[Comando]Command.cs`.
   - Injete `ICommandDispatcher` no componente e despache a ação.

4. **Registro na Vitrine (Showcase)**:
   - Adicione uma instância do novo componente no Sandbox da página do Showcase: `src/MundoArcano.DesignSystem.Showcase/Pages/Home.razor` ou em uma página de demonstração correspondente.

5. **Build e Teste**:
   - Execute `dotnet build` na raiz do projeto para validar a compilação.
   - Trate erros de parser de CSS duplicando a arroba (`@@`) nas diretivas.

---

## 📄 Template Base do Componente (.razor)

```razor
@using System
@using MundoArcano.DesignSystem.Commands
@inject ICommandDispatcher Dispatcher

<div class="ma-meu-componente ma-panel ma-border-ornament">
    <h4 class="ma-heading ma-heading-gold">@Title</h4>
    <p class="ma-comp-desc">@Description</p>
    
    <button class="ma-button ma-button-strength" @onclick="TriggerActionAsync">
        Executar Ação
    </button>
</div>

@code {
    [Parameter]
    public string Title { get; set; } = "Título do Agente";

    [Parameter]
    public string Description { get; set; } = "Descrição curta do comportamento.";

    private async Task TriggerActionAsync()
    {
        // Envia comando de interação
        var cmd = new ModifyHpCommand(-5, false); // Exemplo de dano fictício
        await Dispatcher.DispatchAsync(cmd);
    }
}
```
