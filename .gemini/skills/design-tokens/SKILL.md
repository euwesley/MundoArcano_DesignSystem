# HABILIDADE: SISTEMA DE DESIGN TOKENS (RPG ATTRIBUTES)

Este guia estabelece a convenção de design baseada em atributos de RPG e como aplicá-los programaticamente e visualmente nas interfaces.

---

## 🎨 Tabela de Relação Atributo-Cor

Ao projetar uma interface de Mundo Arcano, associe as cores de destaque de acordo com o contexto RPG da tela:

| Atributo | Cor Base | Hexadecimal | Finalidade no Design System |
| :--- | :--- | :--- | :--- |
| **FOR** (Força) | Vermelho Rubi | `#c0392b` | Botões de dano, indicadores de perda de HP, botões de ataque e erros críticos. |
| **DES** (Destreza) | Verde Élfico | `#27ae60` | Indicadores de cura, recuperação de PVs, status positivos e botões de esquiva. |
| **CON** (Constituição) | Cinza Slate | `#7f8c8d` | Estruturas neutras, bordas bloqueadas, defesas e armaduras. |
| **INT** (Inteligência) | Azul Arcana | `#2980b9` | Conexões de rede, mana, feitiços, grimórios e buscas na base Milvus. |
| **SAB** (Sabedoria) | Dourado Âmbar | `#d35400` / `#f1c40f` | Alertas, críticos d20, moedas de ouro e componentes em foco/selecionados. |
| **CAR** (Carisma) | Púrpura Aura | `#8e44ad` | Links externos, menus secundários, efeitos sociais e auras de hover de botões. |

---

## 🌓 Gestão de Temas Globais

### 🌌 Tema Escuro (Obsidian)
- Classe raiz: `.ma-theme-dark`
- Estilo: Fundo com degradê radial místico (`radial-gradient(circle, #131022 0%, #06050a 100%)`).
- Comportamento: Painéis com fundo translúcido e bordas góticas discretas.

### 📜 Tema Claro (Parchment)
- Classe raiz: `.ma-theme-light`
- Estilo: Fundo de imagem simulando pergaminho antigo (`background.png`).
- Comportamento: Textos em marrom escuro com bordas que simulam couro envelhecido (`--ma-border-parchment`).
