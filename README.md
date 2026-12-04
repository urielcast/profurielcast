# Prof. Uriel Castellanos — Página de Links

Página pessoal de links acadêmicos, sala de videoconferências e Recursos Educacionais Abertos (REA), publicada via **GitHub Pages** em [urielcast.github.io/profurielcast](https://urielcast.github.io/profurielcast/).

## Estrutura do repositório

- **`index.html`**: página principal em formato **Bento Grid** com paleta inspirada nas cores de 2027 (*Aqua Splash* da Pantone + *Luminous Blue* e *Meadowland Green* da WGSN/Coloro), cartão de destaque no topo, tema claro/escuro, filtros por categoria com contagem, abertura dos links em janela pop-up grande no computador (e nova aba no celular), botão de compartilhar e cópia rápida de cada link. Você **não precisa editar este arquivo** para adicionar ou alterar links.
- **`links.json`**: arquivo de dados onde ficam seu nome, bio, foto, rodapé, seções e todos os links. É o único arquivo que você precisa alterar no dia a dia.
- **`README.md`**: este guia rápido de atualização.

---

## Como atualizar os arquivos no GitHub (primeira vez)

1. Abra o seu repositório no GitHub.
2. Clique em **Add file** → **Upload files**.
3. Arraste os arquivos **`index.html`** e **`README.md`** (ou todos os arquivos do pacote) para a área de envio.
4. No final da página, escreva uma mensagem curta (por exemplo: `Atualiza visual da página e adiciona README`) e clique em **Commit changes**.
5. Aguarde cerca de 1 minuto para o GitHub Pages publicar a atualização e recarregue a página.

---

## Como adicionar mais links no futuro

Tudo é feito direto no navegador, editando apenas o arquivo **`links.json`**:

1. No GitHub, abra o arquivo **`links.json`**.
2. Clique no ícone de lápis (**Edit this file**) no canto superior direito.
3. Faça a alteração desejada (veja os modelos abaixo).
4. Clique em **Commit changes** (botão verde) para salvar e publicar.

### 1. Adicionar um link em uma seção existente

Encontre a seção desejada dentro de `"secoes"` e localize a lista `"links": [ ... ]`. Coloque uma **vírgula `,`** após o `}` do último link atual e cole o bloco abaixo:

```json
{
  "titulo": "Nome do Link",
  "subtitulo": "Descrição curta (opcional)",
  "icone": "🔗",
  "url": "https://exemplo.com"
}
```

### 2. Destacar um link importante

Para deixar um link em destaque (com fundo diferenciado e selo), adicione `"destaque": true`. Se quiser personalizar o texto do selo (padrão: `Destaque`), adicione também `"etiqueta"`:

```json
{
  "titulo": "RNP-ECEM",
  "subtitulo": "Sala de conferência web",
  "icone": "🎥",
  "url": "https://conferenciaweb.rnp.br/ufba/ecem",
  "destaque": true,
  "etiqueta": "Sala ao vivo"
}
```

### 3. Criar uma nova seção

Coloque uma **vírgula `,`** após o `}` da última seção dentro de `"secoes": [ ... ]` e adicione:

```json
{
  "titulo": "Nome da Nova Seção",
  "icone": "📌",
  "links": [
    {
      "titulo": "Primeiro link da seção",
      "subtitulo": "Descrição curta",
      "icone": "✨",
      "url": "https://exemplo.com"
    }
  ]
}
```

### 4. Alterar nome, bio, foto ou rodapé

Basta editar os campos no topo do `links.json`:

```json
{
  "nome": "Prof. Uriel Castellanos",
  "bio": "Professor e Pesquisador. Área: Matemática, Educação e Cultura Digital.",
  "foto": "https://github.com/urielcast.png",
  "rodape": "Recursos Educacionais Abertos • Cultura Livre",
  "secoes": [ ... ]
}
```

---

## Regras rápidas para evitar erros no `links.json`

- **Aspas duplas sempre:** use `"` (aspas duplas), nunca `'` (aspas simples).
- **Vírgulas entre itens:** todo item dentro de `[ ... ]` leva vírgula no final, **exceto o último**.
- **URLs completas:** comece os endereços com `https://`.
- **Conferência rápida:** ao editar no GitHub, o próprio editor sublinha em vermelho se faltar alguma vírgula ou aspas.

## Dúvidas comuns

- **Salvei no GitHub, mas o site não mudou na hora:** o GitHub Pages costuma levar entre 30 segundos e 2 minutos para atualizar. Depois disso, recarregue a página (`Ctrl + F5` no computador ou puxe para atualizar no celular).
- **Abri o `index.html` direto no computador sem servidor:** a página exibe os dados de reserva embutidos automaticamente para você visualizar o layout, mas as alterações futuras feitas no `links.json` aparecem ao publicar no GitHub Pages (ou usando um servidor local simples).
