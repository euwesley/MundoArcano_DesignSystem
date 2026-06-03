# MUNDO ARCANO - DIRETRIZES DE IA (GEMINI.md)

Este documento estabelece os padrões arquiteturais, convenções de código e diretrizes estéticas para o desenvolvimento do **Mundo Arcano Design System** (MAD). Todos os agentes inteligentes e desenvolvedores que atuarem nesta workspace devem seguir estritamente estas diretrizes.

---

## 🛠️ Stack Tecnológica

1. **Framework Principal**: .NET 10.0 (TargetFramework `net10.0`).
2. **Biblioteca de Componentes**: Razor Class Library (RCL).
3. **Plataforma Client-Side**: Blazor WebAssembly.
4. **Estilo**: CSS Isolado (Scoped CSS) combinados com Variáveis CSS globais no `theme.css`. Evitar utilitários como TailwindCSS a menos que explicitamente configurados.
5. **Tipografia**: Cinzel (Google Fonts) para cabeçalhos e títulos decorativos, Inter (Google Fonts) para textos longos, dados numéricos e tabelas de status.

---

## 🏛️ Paradigma de Arquitetura RPG (MAD)

O Design System organiza seu código base em três conceitos fundamentais inspirados em RPGs de mesa (Metáfora de Agentes, Comandos e Habilidades):

### 1. Habilidades (Abilities & Skills)
- **Atributos (Design Tokens)**: Variáveis CSS representando a paleta de cores associada a atributos:
  - `FOR` (Vermelho Rubi/Fogo): Ações de combate, dano, perigo e erros.
  - `DES` (Verde Esmeralda): Sucessos, recuperação, buffs e cura.
  - `INT` (Azul Místico): Magia, mana, círculos de magia e links arcanos.
  - `SAB` (Âmbar/Ouro): Destaques, críticas, avisos importantes e focos.
  - `CAR` (Púrpura Bardo): Ações secundárias, interatividades suaves.
- **Perícias (Behaviors)**: Classes auxiliares e modificadores de layout reutilizáveis (ex: classes utilitárias de pergaminho, auras pulsantes, acessibilidade visual e compatibilidade de viewports).

### 2. Agentes (Agents)
- Os componentes visuais reutilizáveis em Blazor (ex: `MADiceRoller`, `MACharacterSheet`, `MAHealthBar`).
- Devem ter estilos CSS isolados em arquivos `.razor.css` para manter o encapsulamento estético.
- Comunicação de eventos deve ser feita prioritariamente por envio de comandos em vez de acoplamento direto com serviços do backend.

### 3. Comandos (Commands)
- Padrão de mensageria em memória via barramento centralizado (`ICommandDispatcher` / `CommandDispatcher`).
- Lançamento de magias, rolagens de dados ou perdas de HP disparam registros de `ICommand` serializáveis, permitindo que painéis de auditoria, logs ou motores de jogo externos reajam ao estado da UI sem acoplamento direto.

---

## 🎨 Diretrizes Visuais: Tema Místico Premium (Mystic Premium)

1. **Cores e Contraste**: 
   - Fundo escuro deve utilizar um degradê radial simulando o vácuo cósmico com reflexo violeta/púrpura (`#131022` a `#06050a`).
   - Painéis devem ser translúcidos (`backdrop-filter`) com bordas escuras acentuadas por luzes douradas e auras suaves roxas.
2. **Chanfros e Geometria**:
   - Botões principais de ação devem possuir extremidades anguladas (chanfros no estilo banner) usando `clip-path`.
   - Divisores horizontais devem ter a estilização `ma-divider` (linhas douradas que suavizam nas pontas com uma estrela brilhante no centro).
3. **Animações (Glow & Pulsing)**:
   - Slots de magias ativos ou itens especiais devem ter brilho pulsante e escalas suaves simulando pedras rúnicas ou gemas encastoadas de poder.
   - Qualquer elemento interativo deve reagir a hovers com transições sutis (`transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1)`).
