# COMANDO IA: SINCRONIZAÇÃO DE TOKENS (`theme-sync.md`)

Este comando descreve o fluxo para garantir sincronização entre os tokens visuais declarados no arquivo CSS principal e as definições lógicas em classes C#.

---

## 🔁 Fluxo de Sincronização

Sempre que um novo token de design (nova cor de habilidade de RPG, nova aura ou novas proporções) for adicionado, siga estes passos:

1. **Definição em CSS**:
   - Insira a variável CSS Custom Property correspondente no bloco `:root` em `src/MundoArcano.DesignSystem/wwwroot/css/theme.css`.
   - Exemplo: `--ma-color-alchemy: #e67e22;` (Laranja Alquimia).

2. **Registro em Classes Auxiliares C#**:
   - Caso o token precise ser exposto de forma programática ou possua um comportamento específico associado, atualize a classe helper `src/MundoArcano.DesignSystem/Abilities/MABehavior.cs`.
   - Crie métodos de cálculo ou mapeamento associados a esse token.

3. **Atualização do Guia de Estilos no Showcase**:
   - Registre o novo token visivelmente em `src/MundoArcano.DesignSystem.Showcase/Pages/Home.razor` sob a aba "Atributos & Estilos (Tokens)".
   - Adicione uma amostra de cor (`palette-card`) e uma descrição detalhada de sua função para os desenvolvedores e IA.
