# COMANDO IA: EXECUTAR TESTES (`run-tests.md`)

Este comando estabelece as diretrizes para execução de testes automatizados e manuais, garantindo a integridade dos componentes do Design System.

---

## ⚙️ Testes Automatizados (bUnit)

Para componentes Blazor, o comportamento interativo deve ser validado via biblioteca de testes unitários **bUnit**.

### Roteiro de Testes Recomendados:
1. **Rolador de Dados (`MADiceRoller`)**:
   - Validar se clicar em um botão de dado (ex: d20) inicia o estado de rolagem e despacha um `RollDiceCommand` para o barramento.
2. **Barra de Vida (`MAHealthBar`)**:
   - Validar se a renderização inicial reflete as proporções exatas entre Max HP, Current HP e Temp HP.
3. **Ficha de Personagem (`MACharacterSheet`)**:
   - Validar se cliques em perícias e magias disparam seus respectivos comandos (`RollDiceCommand` e `CastSpellCommand`).

### Comando de Execução:
```bash
dotnet test src/MundoArcano.DesignSystem.Tests/MundoArcano.DesignSystem.Tests.csproj
```

---

## 🖥️ Testes Manuais (Showcase Sandbox)

1. **Compilação**:
   - Rode `dotnet build` na raiz do projeto para validar que não há erros de Razor.
2. **Execução Local**:
   - Execute o Showcase localmente:
     ```bash
     dotnet run --project src/MundoArcano.DesignSystem.Showcase/MundoArcano.DesignSystem.Showcase.csproj
     ```
3. **Validação na Interface**:
   - Navegue até `http://localhost:5250` e verifique:
     - Os hovers e auras roxas.
     - A exibição do log correspondente no Terminal de Comandos (lateral direita).
     - O funcionamento do tema claro/escuro.
