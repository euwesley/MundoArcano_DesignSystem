# HABILIDADE: GERAÇÃO DE IMAGENS DE UI (ARTWORK & ASSETS PROMPTING)

Este guia estabelece os padrões e as técnicas de engenharia de prompt que agentes de IA devem utilizar para gerar ativos visuais (assets) premium e exclusivos para o design system do Mundo Arcano.

---

## 🎨 Princípios de Prompting para UI de Fantasia

Ao gerar ativos visuais para compor as interfaces (fichas, backgrounds, cabeçalhos ou dados), siga a estrutura de prompt dividida em três blocos: **Sujeito + Estilo e Materiais + Parâmetros de UI e Texturas**.

### Diretrizes de Engenharia de Prompt (Prompt Engineering)

1. **Evite Textos Embutidos (Bake-in Text)**:
   - Sempre adicione instruções para que o modelo de imagem **não escreva palavras, letras ou números** na imagem gerada. Isso garante que a arte seja um template limpo onde o Blazor possa renderizar os valores reais dinamicamente.
   - Modificador obrigatório: `clean template layout, no text, no words, no labels, blank slots`.

2. **Definição de Estilo (Medieval Imersivo)**:
   - Use palavras-chave como `gilded ornate gold borders`, `ancient weathered parchment texture`, `rustic dark wood headers`, `mystic neon glowing runes`.
   - Evite renders 3D pesados e genéricos; prefira um visual "flat vector game asset" com ricas texturas realistas aplicadas sobre os planos.

---

## 📝 Templates de Prompt Recomendados

### 1. Para uma Ficha Inteira (Tema Claro/Pergaminho)
> **Prompt**: `A highly-detailed webdesign layout for a DND 5ed fantasy character sheet. Seamless ancient weathered parchment paper background, rustic dark wood top banner header for the character name, clean square panels with thin ornate gold borders and corners, a shield icon for Armor Class, blank text fields with no text or labels, dark fantasy gaming UI template, highly-polished game asset, high contrast.`

### 2. Para um Cabeçalho de Classe (Madeira Rústica)
> **Prompt**: `A long, horizontal game asset banner of a dark weathered rustic oak wood plank. Finished with ornate gold filigree trims on the edges. Isolated on a clean black background, perfect for a fantasy RPG character sheet top banner, blank surface with no text, high contrast.`

### 3. Para Ícones de Atributo/Dado (Dourado e Safira)
> **Prompt**: `A high-quality 2D vector icon of a magical polyhedral D20 die. Made of aged gold filigree and glowing blue sapphire crystal. Runic numbers glowing on the faces, centered, black transparent background, fantasy RPG game icon, polished asset.`

---

## ✂️ Técnica de Integração e Fatiamento CSS

1. **Texturas como Fundos de Seção**:
   - Salve a textura gerada (ex: pergaminho) na pasta `wwwroot/`.
   - Mapeie a imagem via CSS como fundo fixo e com proporções que cubram a tela sem distorção:
     ```css
     .minha-ficha-pergaminho {
         background-image: url('_content/MundoArcano.DesignSystem/background.png');
         background-size: cover;
         background-repeat: no-repeat;
     }
     ```

2. **Sobreposição de Componentes Blazor**:
   - Desenhe a estrutura HTML (`<div>`) com grid e posicione os textos reais e as caixas de atributos (como AC ou HP) exatamente sobre as áreas gráficas geradas na imagem de fundo, usando CSS Flexbox ou Absolute posicionamento para emular um layout impresso de RPG.
