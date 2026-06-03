# COMANDO IA: REVISÃO DE CÓDIGO (`code-review.md`)

Este comando estabelece a lista de verificação (checklist) obrigatória para validação de pull requests e edições de código por agentes inteligentes na workspace.

---

## 🔍 Checklist de Revisão Estética e Técnica

### 1. Integridade Visual (Estética Místico Premium)
- [ ] **Proibição de Elementos "Flat"**: Nenhum painel, card ou bloco pode ter cor de fundo cinza sólida lisa (`#222` ou similar). Sempre utilize gradientes radiais internos escuros combinados com halos roxos (`theme.css`).
- [ ] **Mapeamento de Tokens**: Verificar se todas as cores de foco e botão usam os tokens das habilidades:
  - Vermelho (`--ma-color-strength`) para dano/combate.
  - Verde (`--ma-color-dexterity`) para cura/esquiva.
  - Azul (`--ma-color-intelligence`) para magia/slots.
  - Ouro (`--ma-color-gold-bright`) para críticas e destaques.
- [ ] **Bordas Ornamentadas**: Verificar se caixas de destaque ou cards importantes contam com cantoneiras brilhantes (`.ma-border-ornament`).
- [ ] **Divisores**: Utilizar sempre `<hr class="ma-divider" />` em vez da tag `<hr>` padrão.

### 2. Padrões de Código Blazor/C#
- [ ] **Uso de CSS Isolado**: Estilos locais de novos componentes devem estar no `.razor.css` correspondente, prevenindo poluição global.
- [ ] **Escaping de Arroba (`@`)**: Verificar se todos os seletores CSS que iniciam com `@` (como `@@media` e `@@keyframes`) estão duplicados.
- [ ] **Padrão de Comando**: Novas interações devem despachar um `ICommand` correspondente em vez de injetar serviços diretos do banco de dados na UI.

### 3. Acessibilidade (WCAG)
- [ ] **Contraste**: Textos sobre fundo pergaminho claro devem usar cores escuras e legíveis (`--ma-text-parchment-dark`). Textos sobre painéis escuros devem usar fontes brancas/acinzentadas de alto contraste.
- [ ] **Elementos Semânticos**: Botões devem usar a tag `<button>` e links a tag `<a>` com foco de tabulação configurado.
