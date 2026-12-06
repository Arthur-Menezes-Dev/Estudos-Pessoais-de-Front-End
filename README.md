# Estudos-Pessoais-de-Front-End
Estudos pessoais de Front End Html e Css 

# 📚 Guia Completo de Front-End: HTML5 & CSS3

Anotações de estudo sobre estruturação semântica, formulários, mídias, tabelas e mapas de imagem em **HTML5**, além de estilização, posicionamento, responsividade, Flexbox e Grid Layout em **CSS3**.

---

## 📑 Índice

* **Parte 1: HTML5**
  1. [Meta Tags e Configurações Básicas](#1-meta-tags-e-configurações-básicas)
  2. [Formatação de Texto e Citações](#2-formatação-de-texto-e-citações)
  3. [Links e Listas](#3-links-e-listas)
  4. [HTML Semântico e Estruturação](#4-html-semântico-e-estruturação)
  5. [Mídias e Iframes](#5-mídias-e-iframes)
  6. [Formulários HTML](#6-formulários-html-form)
  7. [Tabelas em HTML](#7-tabelas-em-html-table)
  8. [Imagens e Mapas de Imagem](#8-imagens-e-mapas-de-imagem-img-e-map)
* **Parte 2: CSS3**
  9. [Formas de Inserir CSS no HTML](#9-formas-de-inserir-css-no-html)
  10. [Seletores, Classes e Agrupamento](#10-seletores-classes-e-agrupamento)
  11. [Cores e Background](#11-cores-e-background)
  12. [Box Model: Bordas, Margens e Espaçamento Interno](#12-box-model-bordas-margens-e-espaçamento-interno)
  13. [Largura, Altura e Responsividade de Caixa](#13-largura-altura-e-responsividade-de-caixa)
  14. [Propriedades de Texto e Fontes](#14-propriedades-de-texto-e-fontes)
  15. [Estilização de Links e Cursor](#15-estilização-de-links-e-cursor)
  16. [Propriedade Display e Visibilidade](#16-propriedade-display-e-visibilidade)
  17. [Posicionamento (Position)](#17-posicionamento-position)
  18. [Controle de Transbordamento (Overflow)](#18-controle-de-transbordamento-overflow)
  19. [Flutuação (Float) e Opacidade](#19-flutuação-float-e-opacidade)
  20. [Especificidade e Prioridade no CSS](#20-especificidade-e-prioridade-no-css)
  21. [Gradientes e Sombras](#21-gradientes-e-sombras)
  22. [Responsividade com Media Queries](#22-responsividade-com-media-queries-media)
  23. [CSS Flexbox](#23-css-flexbox)
  24. [CSS Grid Layout](#24-css-grid-layout-display-grid)
  25. [Importando Arquivos CSS e Boas Práticas](#25-importando-arquivos-css-e-boas-práticas)

---

# 🌐 Parte 1: HTML5

## 1. Meta Tags e Configurações Básicas

As meta tags ficam dentro da tag `<head>` e definem configurações importantes da página:

* `lang="en"` (ou `"pt-br"`): Define o idioma principal da página na tag `<html>`.
* `<meta charset="UTF-8">`: Define o tipo de caracteres utilizados (permite acentos, cedilha, etc.).
* `<meta http-equiv="X-UA-Compatible" content="IE=edge">`: Garante compatibilidade com navegadores antigos (como o Internet Explorer).
* `<meta name="viewport" content="width=device-width, initial-scale=1.0">`: Deixa a tela responsiva para o tamanho do dispositivo (junto com Media Queries no CSS).
* `<meta name="description" content="">`: Descreve o conteúdo do site para mecanismos de busca.
* `<meta name="author" content="">`: Define quem é o autor da página.
* `<meta name="keywords" content="">`: Define palavras-chave relacionadas ao site.
* `<meta http-equiv="refresh" content="30">`: Atualiza a página automaticamente a cada 30 segundos.

---

## 2. Formatação de Texto e Citações

* **Atalho Emmet:** `p>lorem*3` cria um parágrafo com 3 blocos de texto *Lorem Ipsum*.

### Tags de Formatação
* `<b></b>`: **Negrito** (apenas visual).
* `<strong></strong>`: **Ênfase / Importância** (semântico, também deixa em negrito).
* `<i></i>`: *Itálico*.
* `<u></u>`: <u>Sublinhado</u>.
* `<hr>`: Cria uma linha horizontal de divisão.
* `<br>`: Quebra de linha.
* `<small></small>`: Texto pequeno.
* `<del></del>`: ~~Texto riscado~~ (deletado).
* `<sup></sup>`: Texto superior (sobrescrito, ex: x²).
* `<sub></sub>`: Texto inferior (subscrito, ex: H₂O).
* `<mark></mark>`: Marcação / destaque de texto.

### Elementos de Citação e Endereço
* `<abbr title=""></abbr>`: Abreviação (mostra o significado ao passar o mouse).
* `<address></address>`: Informações de contato ou endereço.
* `<bdo dir="rtl"></bdo>`: Inverte a direção do texto (`ltr` = esquerda para direita / `rtl` = direita para esquerda).
* `<cite></cite>`: Cita o nome de uma obra.
  ```html
  <p>O filme <cite>Titanic</cite> do Leonardo DiCaprio.</p>
  ```
* `<q></q>`: Citação curta (inline) de algo que alguém disse.
  ```html
  <p>Ela disse <q>por que vida</q> desse jeito.</p>
  ```
* `<blockquote></blockquote>`: Texto longo destacado de um artigo ou fonte externa.

### Comentários no Código
```html
<!-- Comentário invisível no navegador -->
```

---

## 3. Links e Listas

### Links (`<a>`)
* `<a href=""></a>`: Cria um link.
  * **URL Absoluta:** Para uma página externa (ex: `https://google.com`).
  * **URL Relativa:** Para uma página interna do próprio projeto.
  * **Link relativo com pastas:**
    * Entrar em uma pasta: `href="equipe/sobre.html"` (`1º nome da pasta` / `2º nome do arquivo`).
    * Voltar pastas: `../../arquivo.html` (cada `../` volta um nível de pasta).

* **Atributo `target`** (onde o documento será aberto):
  * `_blank`: Abre em uma nova aba/página.
  * `_self`: Abre na mesma aba (padrão).
  * `_parent`: Abre no frame pai.
  * `_top`: Abre na janela inteira, cancelando frames.

* **Variações de Links:**
  * **Link com `title`:** Mostra uma dica de texto quando o mouse fica em cima do link.
    ```html
    <a href="" title="Descrição do link">Texto</a>
    ```
  * **Link para enviar e-mail:** Usa o prefixo `mailto:`.
    ```html
    <a href="mailto:someone@someone.com">Send e-mail</a>
    ```
  * **Link com imagem:**
    ```html
    <a href="">
      <img src="" alt="" width="" height="">
    </a>
    ```
  * **Botão com link (usando JavaScript):**
    ```html
    <button onclick="document.location='default.asp'">Clique aqui</button>
    ```

### Listas
* `<ul></ul>`: Lista não ordenada (com marcadores).
* `<ol></ol>`: Lista ordenada (numerada).
* `<li></li>`: Item da lista (usado dentro de `<ul>` ou `<ol>`).

---

## 4. HTML Semântico e Estruturação

Diferente da tag genérica `<div></div>` (que serve apenas para agrupar conteúdo sem valor semântico), o HTML5 oferece tags específicas para estruturar a página:

* `<header></header>`: Cabeçalho (topo da página, geralmente onde ficam logos, menus e títulos `<h1>` a `<h6>`).
* `<nav></nav>`: Área destinada aos menus de navegação.
* `<main></main>`: O miolo do site, onde fica o conteúdo principal.
* `<section></section>`: Seções da página (capítulos, introdução, áreas de contato).
* `<aside></aside>`: Conteúdo lateral (barras laterais).
* `<article></article>`: Conteúdo independente (fóruns, posts de blog, comentários, cards de produto, artigos de jornal).
* `<footer></footer>`: Rodapé (informações do autor, mapa do site, informações de contato, copyright, links de volta ao topo).

### Imagens com Legenda (`<figure>`)
* `<figure></figure>`: Agrupa fotos, figuras ou diagramas.
* `<figcaption></figcaption>`: Descreve a imagem.

```html
<figure>
  <img src="" alt="">
  <figcaption>Fig. 1 - Trulli, Puglia, Italy.</figcaption>
</figure>
```

### Conteúdo Expansível (`<details>`)
* `<details></details>`: Cria uma caixa interativa que oculta ou exibe conteúdo.
* `<summary></summary>`: Define o título visível que o usuário clica para abrir/fechar.

```html
<details>
  <summary>Epcot Center</summary>
  <p>Epcot Center é um parque da Disney.</p>
</details>
```
> **Dica de CSS:** Você pode aplicar `box-shadow` na tag `<details>` para estilizá-la como um card.

### Data e Hora (`<time>`)
* `<time></time>`: Representa um horário ou data legível tanto para humanos quanto para mecanismos de busca (usando o atributo `datetime`).

```html
<p>Hoje das <time>10:00</time> até as <time>21:00</time></p>
<p>I have a date at <time datetime="2008-02-14 20:00">Valentines day</time></p>
```

---

## 5. Mídias e Iframes

### Iframes (`<iframe>`)
Permite incorporar outras páginas da web (como vídeos do YouTube, mapas ou páginas internas) dentro da sua página.
* `src=""`: Endereço da página/mídia incorporada.
* `width=""` e `height=""`: Largura e altura.
* `title=""`: Título descritivo para acessibilidade.
* `style="border:none;"`: Remove a borda padrão do iframe.

```html
<iframe width="100%" style="border:none;" src="" name="meu-iframe" title="Iframe de Exemplo"></iframe>
```
> **Dica:** Você pode criar um link com `target="meu-iframe"` para abrir uma página diretamente dentro do iframe correspondente na mesma tela.  
> **Espaçamento no HTML:** Use `&nbsp;` para inserir espaços em branco extras no texto.

### Áudio (`<audio>`)
Formatos suportados: `MPEG` (`.mp3`), `OGG`, `WAV`.
* `controls`: Exibe os controles de play, pause e volume na tela.
* `controlsList="nodownload"`: Evita que o usuário faça o download do áudio.

```html
<audio controls controlsList="nodownload">
  <source src="audio/teste.mp3" type="audio/mpeg">
</audio>
```

### Vídeo (`<video>`)
* `poster=""`: Define uma imagem de capa (thumbnail) antes do vídeo iniciar.
* `autoplay`: O vídeo inicia assim que o usuário entra na página (alguns navegadores exigem `muted` junto).
* `controlsList="nodownload"`: Bloqueia o download.
* `disablePictureInPicture`: Tira a opção de janela flutuante (PiP).
* `nofullscreen`: Bloqueia o modo tela cheia.

```html
<video width="100%" controls poster="thumb.jpg" controlsList="nodownload">
  <source src="video/video_teste.mp4" type="video/mp4">
</video>
```

---

## 6. Formulários HTML (`<form>`)

Tag principal para criar um formulário: `<form></form>`. Tudo o que pertence ao formulário fica dentro dela.

```html
<form action="arquivo.php" method="POST">
  <!-- Campos do formulário aqui -->
</form>
```
* `action`: Arquivo ou rota para onde os dados serão enviados.
* `method`: Método de envio (`GET` envia os dados pela URL; `POST` envia os dados de forma oculta no corpo da requisição).

### Campos (`<input>`) e Rótulos (`<label>`)
* `<input>`: Campo de entrada de dados (não possui tag de fechamento).
* `<label>`: Legenda do campo. O atributo `for` deve ter o mesmo valor do `id` do `<input>`.

```html
<label for="campo_nome">Nome:</label>
<input id="campo_nome" type="text" placeholder="Digite seu nome" maxlength="50" required>
```

### Atributos importantes dentro do `<input>`
* `type`: Define o tipo de dado que o campo vai receber.
* `required`: Torna o preenchimento do campo obrigatório.
* `placeholder`: Texto de exemplo (marca d'água) exibido dentro do campo vazio.
* `value`: Valor padrão ou enviado pelo campo.
* `name`: Identificador do campo no envio do formulário.
* `maxlength="14"`: Limita a quantidade máxima de caracteres digitados (ex: CPF ou telefone).

### Principais `types` do `<input>`
| Type | Descrição / Uso |
| :--- | :--- |
| `text` | Campos de texto simples |
| `email` | Endereço de e-mail (valida o `@`) |
| `password` | Senhas (oculta os caracteres) |
| `number` | Seleção de valores numéricos |
| `tel` | Número de telefone |
| `url` | Endereço de site/link |
| `search` | Barra de pesquisa |
| `date` | Seletor de data |
| `datetime-local` | Data e hora local |
| `month` | Mês e ano |
| `week` | Semana do ano |
| `time` | Horário |
| `color` | Seletor de cor |
| `file` | Envio/upload de arquivos |
| `range` | Barra deslizante (slider) |
| `image` | Envia o formulário usando uma imagem como botão |
| `hidden` | Campo oculto na tela |
| `radio` | Seleção única (apenas 1 escolha) |
| `checkbox` | Múltipla escolha (várias opções) |
| `submit` | Botão de envio (`value="Enviar"`) |
| `reset` | Botão para limpar o formulário (`value="Limpar"`) |
| `button` | Botão genérico |

### Exemplos: Radio vs. Checkbox

* **Input Radio (1 escolha):** O atributo `name` deve ser **igual** para todas as opções do mesmo grupo, mudando apenas o `value`.
  ```html
  <input type="radio" id="dog" name="animal" value="Cachorro">
  <label for="dog">Cachorro</label>
  ```

* **Input Checkbox (Múltipla escolha):** Permite marcar várias opções; cada campo possui seu próprio `name` único.
  ```html
  <input id="item1" type="checkbox" name="item1" value="TV">
  <label for="item1">TV</label>
  ```

### Outros Elementos de Formulário

* **Caixa de Seleção (`<select>`):** Lista suspensa de opções. Usar `selected` e `disabled` na primeira `<option>` cria um texto padrão não selecionável.
  ```html
  <select name="cores">
    <option selected disabled value="">Selecione uma cor</option>
    <option value="vermelho">Vermelho</option>
    <option value="amarelo">Amarelo</option>
  </select>
  ```

* **Área de Texto (`<textarea>`):** Campo para textos longos e mensagens.
  ```html
  <textarea rows="15" cols="35" name="mensagem" placeholder="Digite sua mensagem"></textarea>
  ```

* **Botão (`<button>`):** Cria um botão clicável (não precisa ser usado apenas dentro de formulários).
  ```html
  <button type="button">Clique aqui</button>
  ```

---

## 7. Tabelas em HTML (`<table>`)

Tags principais para criar e estruturar tabelas:
* `<table></table>`: Cria a tabela.
* `<tr></tr>`: Cria uma linha (*Table Row*).
* `<th></th>`: Títulos das colunas (*Table Header*), geralmente na primeira linha.
* `<td></td>`: Células de dados (*Table Data*).

### Atributos e Estilização Básica
* `width`: Define a largura da tabela (ex: `width="100%"`).
* `border="1"`: Adiciona bordas simples na tabela.
* `style="text-align: center;"`: Centraliza o texto das células.

### Exemplo de Tabela
```html
<table width="100%" border="1" style="text-align: center;">
  <tr>
    <th>Nome</th>
    <th>Idade</th>
  </tr>
  <tr>
    <td>Arthur</td>
    <td>22</td>
  </tr>
  <tr>
    <td>Ana</td>
    <td>23</td>
  </tr>
</table>
```

---

## 8. Imagens e Mapas de Imagem (`<img>` e `<map>`)

### Tag `<img>`
Tag para inserir imagens (não possui tag de fechamento):
* `src=""`: Caminho/URL da imagem.
* `width=""` e `height=""`: Largura e altura.
* `alt=""`: Texto alternativo que descreve a imagem (importante para acessibilidade e SEO).

### Formatos de Imagem e Ferramentas
* **JPG:** Ideal para fotos e imagens com muitas cores.
* **PNG:** Suporta fundo transparente.
* **GIF:** Imagens animadas.
* **Sites e ferramentas úteis:**
  * **ExifTool / ViewExif:** Extensão de navegador para verificar os metadados de imagens na web.
  * **Pixabay / Pexels:** Bancos de imagens gratuitas.
  * **Flaticon:** Banco de ícones.

### Carregamento (`loading`) e Imagem como Link
* **Imagem como link:**
  ```html
  <a href="destino.html">
    <img src="imagem.jpg" alt="Descrição">
  </a>
  ```
* **Atributo `loading`:** Especifica se o navegador deve carregar a imagem imediatamente ou de forma tardia:
  * `loading="eager"` (padrão): Carregamento imediato assim que a página abre. Recomendado para imagens que já aparecem logo no topo da tela.
  * `loading="lazy"`: Carregamento tardio. Espera o usuário rolar a página para perto da imagem antes de baixá-la (melhora a performance).

### Alinhamento e Bordas de Imagens no CSS
* `style="vertical-align: middle;"` (ou `top`, `bottom`): Alinha a imagem verticalmente em relação ao texto:
  * `top`: Texto fica alinhado no topo / imagem para baixo.
  * `middle`: Alinhado no meio.
  * `bottom`: Alinhado em cima / base.
* `float: right;` / `float: left;`: Faz a imagem flutuar para a direita ou esquerda do texto.
* `style="border: 5px solid;"`: Adiciona borda na imagem.

### Mapas de Imagem (`usemap` e `<map>`)
Permite criar várias áreas clicáveis dentro de uma única imagem (como um mapa geográfico ou uma foto de vários objetos).
* O atributo `usemap="#nomedomapa"` na tag `<img>` cria a relação com a tag `<map name="nomedomapa">`.
* A tag `<area>` fica dentro de `<map>` e define cada região clicável usando `shape` (formato) e `coords` (coordenadas em pixels a partir do canto superior esquerdo):
  * `shape="rect"`: Retângulo — exige 4 valores: `coords="x1, y1, x2, y2"` (canto superior esquerdo e canto inferior direito).
  * `shape="circle"`: Círculo — exige 3 valores: `coords="x, y, raio"` (centro X, centro Y e tamanho do raio em pixels).
  * `shape="poly"`: Polígono — exige vários pares de coordenadas `coords="x1, y1, x2, y2, x3, y3..."`.

> **Atenção:** Mapas de imagem **não são responsivos** por padrão (as coordenadas em pixels quebram ao redimensionar a tela no celular). Hoje em dia, prefere-se usar gráficos **SVG** para essa finalidade.

#### Exemplo Prático de Mapa de Imagem
```html
<!-- 1. Imagem apontando para o mapa "#workmap" -->
<img src="workplace.jpg" alt="Workplace" usemap="#workmap" width="400" height="379">

<!-- 2. O mapa com o nome correspondente -->
<map name="workmap">
  <area shape="rect" coords="34,44,270,350" alt="Computer" href="computer.html">
  <area shape="rect" coords="290,172,333,250" alt="Phone" href="phone.html">
  <area shape="circle" coords="337,300,44" alt="Cup of coffee" href="coffee.html">
</map>
```

---

# 🎨 Parte 2: CSS3

## 9. Formas de Inserir CSS no HTML

Existem 3 maneiras de aplicar estilos CSS em uma página:

1. **CSS Inline (na própria tag):** Usa o atributo `style=""` diretamente no elemento. Funciona apenas para aquela tag específica.
   ```html
   <body style="color: white; font-size: 88px;">
   ```
2. **CSS Interno (ou Incorporado):** Usa a tag `<style></style>` dentro do `<head>` do documento HTML.
   ```html
   <head>
     <style>
       body {
         color: blue;
         font-size: 88px;
       }
     </style>
   </head>
   ```
3. **CSS Externo (o ideal):** Você cria um arquivo separado (ex: `estilo.css` ou `style.css` dentro de uma pasta `css/`) e vincula no `<head>` do HTML com a tag `<link>`.
   ```html
   <head>
     <link rel="stylesheet" href="css/estilo.css">
   </head>
   ```

### Hierarquia (Prioridade) do CSS
Caso haja regras conflitantes para o mesmo elemento, a ordem de prioridade é:
1. **1º** CSS Inline (mais forte)
2. **2º** CSS Interno
3. **3º** CSS Externo

---

## 10. Seletores, Classes e Agrupamento

* **Seletor de Tag:** Aplica o estilo diretamente a todas as tags daquele tipo (ex: `body { }`, `p { }`).
* **Seletor Universal (`*`):** Aplica a regra a **todos** os elementos da página (muito usado para resetar margens e box-sizing padrão).
  ```css
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }
  ```
* **Classe (`.nome-da-classe`):** Permite reutilizar o mesmo estilo em vários elementos diferentes. Um elemento pode ter mais de uma classe separada por espaço (ex: `class="um dois"` representa duas classes: `.um` e `.dois`).
* **ID (`#nome-do-id`):** Identificador único para um elemento específico na página.
* **Agrupamento de Seletores:** Quando elementos diferentes compartilham os mesmos estilos, você pode separá-los por vírgula para economizar linhas de código:
  ```css
  h1, p {
    color: red;
  }
  ```

---

## 11. Cores e Background

### Propriedade `color`
* Define a cor do texto. Aceita nomes em inglês (ex: `red`), códigos **Hexadecimais** (`#ff0000`) ou **RGB / RGBA** (`rgba(255, 0, 0, 0.5)`).

### Propriedades de Fundo (`background`)
* `background-color`: Cor de fundo do elemento.
* `background-image: url("../img/fundo.jpg");`: Define uma imagem de fundo (`../` volta uma pasta).
* `background-size`: Define o tamanho da imagem de fundo:
  * `contain`: Ajusta a foto inteira dentro do elemento, mas ela pode se repetir se sobrar espaço.
  * `cover` (ou `100%`): Enquadra e cobre todo o elemento sem distorcer.
* `background-repeat`: Controla a repetição da imagem:
  * `no-repeat`: Não repete a imagem.
  * `repeat-x`: Repete apenas na horizontal.
  * `repeat-y`: Repete apenas na vertical.
* `background-position`: Define o alinhamento da imagem (ex: `left`, `right`, `top`, `center`).
* `background-attachment: fixed;`: Deixa a imagem de fundo fixa enquanto o usuário rola a página.
* `height` / `min-height`: Importante definir uma altura (ex: `min-height: 100vh;`) para que imagens de fundo apareçam corretamente.

```css
html {
  min-height: 100vh;
  background-image: url("../img/fundo.jpg");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  background-attachment: fixed;
}
```

---

## 12. Box Model: Bordas, Margens e Espaçamento Interno

### Bordas (`border`)
* **Atalho `border`:** Define largura, estilo e cor em uma única linha:
  ```css
  border: 1px solid black;
  ```
  * **Estilos comuns:** `solid` (sólida), `double` (dupla), `dashed` (tracejada), `groove` (entalhada).
* **Bordas individuais:** `border-left`, `border-top`, `border-right`, `border-bottom`.
* **Arredondamento (`border-radius`):** Arredonda os cantos do elemento (ex: `border-radius: 5%;` ou `5px`).

### Margens (`margin`) — Espaço para Fora
Cria um espaço externo ao redor do elemento, afastando-o de outros elementos:
* **Individual:** `margin-top`, `margin-right`, `margin-bottom`, `margin-left` (ex: `margin-top: 25%;`).
* **Atalho com 4 valores (sentido horário):**
  ```css
  margin: 3px 40px 30px 40px;
  ```
  1. **1º valor (`3px`):** Topo (`top` ↑)
  2. **2º valor (`40px`):** Direita (`right` →)
  3. **3º valor (`30px`):** Baixo (`bottom` ↓)
  4. **4º valor (`40px`):** Esquerda (`left` ←)

### Espaçamento Interno (`padding`) — Espaço para Dentro
Cria um espaço interno entre o conteúdo e a borda do elemento. Segue a mesma ordem horária do `margin` (`top`, `right`, `bottom`, `left`).

```css
.botao {
  margin-left: 3%;
  background-color: green;
  color: white;
  padding: 30px 50px 50px 30px;
  border-radius: 5px;
}
```

---

## 13. Largura, Altura e Responsividade de Caixa

* `width`: Define a largura do elemento.
* `height`: Define a altura do elemento (`height: auto;` ajusta automaticamente ao conteúdo).
* **Ocupando 100% da altura da tela:**
  ```css
  html, body {
    margin: 0;
    padding: 0;
    height: 100%;
  }
  ```
* **`width` fixo vs. `max-width` (Responsividade):**
  * `width: 800px;`: Deixa a largura fixa em `800px` sem responsividade. No celular, gera barra de rolagem horizontal.
  * `max-width: 800px;`: Define a largura **máxima** que o elemento pode atingir (`800px`). Em telas menores (como celulares), o elemento se adapta automaticamente à largura da tela e a barra de rolagem horizontal some.

---

## 14. Propriedades de Texto e Fontes

### Propriedades de Texto
* `text-align`: Alinha o texto (`left`, `right`, `center`, `justify`).
* `direction: rtl;` e `unicode-bidi: bidi-override;`: Inverte a direção do texto (fica ao contrário).
* `text-decoration`: Decora o texto (`none`, `overline`, `line-through`, `underline`).
* `text-transform`: Altera a capitalização do texto:
  * `uppercase`: TUDO EM MAIÚSCULO.
  * `lowercase`: tudo em minúsculo.
  * `capitalize`: Primeira Letra De Cada Palavra Maiúscula.
* `text-indent: 60px;`: Recua a primeira linha do parágrafo.
* `letter-spacing: 5px;` (ou `-5px`): Define o espaçamento entre as letras.
* `word-spacing: 15px;`: Define o espaçamento entre as palavras.
* `line-height: 0.8;`: Define a altura da linha (distância vertical entre linhas).

### Efeito de Corte de Texto com Reticências (`...`)
Impede que um texto longo quebre linha e adiciona reticências automaticamente ao atingir o limite da caixa:
```css
.texto-cortado {
  white-space: nowrap; /* Mantém todo o texto em uma única linha */
  overflow: hidden; /* Esconde o que passar do limite da caixa */
  text-overflow: ellipsis; /* Adiciona os 3 pontos (...) no final */
}
```

### Fontes
* `font-family`: Seleciona a família da fonte.
* `font-size`: Define o tamanho da letra.
* `font-style`: Define o estilo da fonte (`italic`, `oblique`).
* `font-weight`: Define a grossura/peso da fonte (`bold`).
* **Google Fonts:** Ótimo site para encontrar fontes externas (pode ser importado via `<link>` no HTML ou `@import` no CSS).

---

## 15. Estilização de Links e Cursor

* **Pseudoclasse `:hover`:** Altera o estilo do elemento quando o usuário passa o mouse por cima dele.
  ```css
  a.botao1:hover {
    background: blue;
  }
  ```
* **`text-decoration: none;`:** Remove o sublinhado padrão dos links (`<a>`).
* **`cursor`:** Altera o visual do ponteiro do mouse ao passar sobre o elemento (ex: `cursor: pointer;` exibe a "mãozinha").

---

## 16. Propriedade Display e Visibilidade

* **`display: block;`**: O elemento se comporta como um bloco, ocupando **100% da largura** disponível da linha. Qualquer tag seguinte cai para a linha de baixo. (Exemplos padrão: `<h1>` a `<h6>`, `<form>`, `<div>`, `<p>`).
* **`display: inline;`**: O elemento ocupa apenas o espaço necessário para o seu conteúdo, ficando **lado a lado** na mesma linha. (Exemplo padrão: `<span>`).
* **`display: inline-block;`**: Combina os dois comportamentos — os elementos ficam **lado a lado** na horizontal, mas aceitam propriedades de largura (`width`), altura (`height`) e espaçamento vertical.
  ```css
  div {
    display: inline-block;
    width: 33%;
    height: 150px;
  }
  ```
* **`display: none;` vs. `visibility: hidden;`:**
  * `display: none;`: Faz o elemento desaparecer completamente da tela (não ocupa mais espaço).
  * `visibility: hidden;`: Oculta o elemento visualmente, mas o espaço vazio dele continua reservado na página.

---

## 17. Posicionamento (`position`)

A propriedade `position` define como um elemento será posicionado em relação à tela ou a outros elementos. Existem **5 valores**: `static`, `relative`, `absolute`, `fixed` e `sticky`.

### 1. `position: static;`
* É o valor **padrão** de todo elemento HTML (segue o fluxo normal da página).

### 2. `position: relative;`
* Permite mover o elemento em relação à sua posição original usando `top`, `left`, `right` ou `bottom`.
* Pode acabar ficando **por cima** de outro elemento vizinho, sem empurrá-lo.
* **Dica:** Use a propriedade `z-index` para controlar qual elemento fica na frente ou atrás quando houver sobreposição.

### 3. `position: fixed;`
* Fixa o elemento em uma posição específica da tela (permanece "colado" mesmo ao rolar a página — ideal para menus fixos ou botões flutuantes de WhatsApp).
```css
.whats {
  background-color: green;
  color: white;
  width: 80px;
  height: 80px;
  position: fixed;
  bottom: 20px;
  right: 20px;
}
```

### 4. `position: absolute;`
* Posiciona o elemento com precisão em relação ao seu **ancestral posicionado mais próximo** (o elemento pai precisa ter qualquer `position` diferente de `static`, como `position: relative;`). Se o pai for `static`, ele se baseia na tela inteira.

```css
.tudo {
  position: relative; /* Pai posicionado */
}

.div3 {
  position: absolute;
  top: 150px;
  right: 150px;
}
```

### 5. `position: sticky;`
* Híbrido entre `relative` e `fixed`: quando a barra de rolagem chega na posição definida (ex: `top: 0;`), o elemento gruda no topo da tela e acompanha a rolagem até o final do seu container pai.

> **Ideias para pesquisar e praticar depois:** Cards, Carrossel (`carousel`), `<nav>`, Menus, Menu Hambúrguer (`menu sandwich`) e Menus Suspensos (`dropdown`).

---

## 18. Controle de Transbordamento (`overflow`)

Define o que acontece quando o conteúdo interno é maior que o tamanho da caixa onde ele está (exige que o elemento tenha uma `height` definida):

* `visible` (padrão): O conteúdo vaza para fora da caixa e continua visível.
* `hidden`: Corta e esconde tudo o que ultrapassar o limite da caixa.
* `scroll`: Adiciona barras de rolagem fixas (horizontal e vertical).
* `auto`: Adiciona barras de rolagem **apenas** se o conteúdo ultrapassar o tamanho da caixa.
* **`overflow-x` e `overflow-y`:** Controlam separadamente a rolagem horizontal (`x`) e vertical (`y`).
  ```css
  body {
    overflow-x: hidden; /* Evita barra de rolagem horizontal indesejada na página */
  }
  ```

---

## 19. Flutuação (`float`) e Opacidade

### `float`
Faz o elemento sair do fluxo normal dentro do elemento pai e flutuar para a esquerda ou direita (`float: left;` ou `float: right;`), permitindo que outros conteúdos contornem ele:
* **Limpando a flutuação (`clear`):** Quando usamos `float` em vários itens, o container pai pode perder a altura. Para resolver:
  * Crie uma div vazia após os itens flutuantes com `style="clear: both;"` para limpar os dois lados.
  * Ou aplique `overflow: auto;` no elemento pai (`.container`) para que ele reconheça a altura total dos filhos flutuantes.

### `opacity`
Cria efeito de transparência em elementos ou imagens. Os valores vão de `0.0` (totalmente transparente) até `1.0` (100% opaco):
```css
img {
  opacity: 0.5; /* 50% de opacidade */
}
```

---

## 20. Especificidade e Prioridade no CSS

Quando várias regras CSS disputam o mesmo elemento, o navegador decide qual aplicar seguindo a ordem de **Especificidade** (da mais forte para a mais fraca):

1. **1º** Estilo **Inline** (`style="..."` direto na tag)
2. **2º** Seletor de **ID** (`#exemplo`)
3. **3º** **Seletor + Classe** (ex: `h1.titulo`)
4. **4º** **Classe** (`.titulo`)
5. **5º** **Seletor de Tag** (`h1`)

### Regras Extras de Desempate
* **Empate de especificidade:** Vence a regra que foi escrita **por último** no código.
* **`!important`:** Sobrescreve qualquer regra anterior (inclusive inline), quebrando a cascata normal do CSS. Deve ser usado apenas em último caso:
  ```css
  p {
    color: green !important;
  }
  ```

---

## 21. Gradientes e Sombras

### Gradiente Linear (`linear-gradient`)
Cria transição suave entre cores em linha reta usando `background-image`:
```css
/* Padrão (de cima para baixo) */
background-image: linear-gradient(blue, red, green);

/* Com direção (to right, to bottom right, to top right) */
background-image: linear-gradient(to right, blue, red, green);

/* Com ângulo em graus (deg) */
background-image: linear-gradient(180deg, blue, red, green);
```

### Gradiente Radial (`radial-gradient`)
Parte do centro para as bordas em formato circular/elíptico (não utiliza graus):
```css
background-image: radial-gradient(red 50%, orange 10%);
```

### Sombra em Textos (`text-shadow`)
Ordem: `deslocamento-horizontal` | `deslocamento-vertical` | `desfoque (blur)` | `cor`.
```css
/* Sombra padrão */
text-shadow: 3px 3px 5px red;

/* Apenas brilho/desfoque sem deslocamento */
text-shadow: 0 0 3px red;

/* Múltiplas sombras separadas por vírgula */
text-shadow: 0 0 3px red, 3px 3px 5px yellow;
```

### Sombra em Caixas e Cards (`box-shadow`)
```css
/* Sombra simples */
.caixa {
  background: gray;
  box-shadow: 5px 5px 5px black;
}

/* Sombra suave estilo Card usando RGBA */
.card {
  background: white;
  box-shadow: 0 4px 8px 0 rgba(0, 0, 0, 0.2), 0 6px 20px 0 rgba(0, 0, 0, 0.19);
}
```

---

## 22. Responsividade com Media Queries (`@media`)

Permitem aplicar estilos diferentes dependendo do tamanho da tela do dispositivo:

### Breakpoints (Tamanhos de Tela) Mais Comuns
* **Smartphones:** `600px` para baixo (`max-width: 600px`)
* **Celulares maiores / Tablets em pé:** `600px` para cima (`min-width: 600px`)
* **Tablets:** `768px` para cima (`min-width: 768px`)
* **Laptops / Notebooks:** `992px` para cima (`min-width: 992px`)
* **Telas grandes / TVs:** `1200px` para cima (`min-width: 1200px`)

### Exemplos de Uso
```css
/* Telas até 600px (Celulares) */
@media only screen and (max-width: 600px) {
  body {
    background: red;
  }
}

/* Telas a partir de 992px (Escondendo um elemento no desktop) */
@media only screen and (min-width: 992px) {
  .exemplo {
    display: none;
  }
}

/* Combinando dois intervalos (entre 600px e 900px) */
@media only screen and (max-width: 900px) and (min-width: 600px) {
  body {
    background: green;
  }
}
```

---

## 23. CSS Flexbox

O `display: flex;` transforma um elemento pai (container) em um flex container, permitindo alinhar e distribuir seus elementos filhos facilmente.

```css
#container {
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
}
```

### Propriedades do Container (Pai)
* **`flex-direction`:** Define a direção do eixo principal (`row`, `row-reverse`, `column`, `column-reverse`).
  > **Importante:** Ao mudar de `row` para `column`, os eixos se invertem (`justify-content` passa a controlar a vertical e `align-items` a horizontal).
* **`justify-content`:** Alinha os itens ao longo do **eixo principal** (`flex-start`, `center`, `flex-end`, `space-between`, `space-around`).
* **`align-items`:** Alinha os itens ao longo do **eixo transversal** de cada linha (`flex-start`, `center`, `flex-end`, `stretch`).
* **`align-content`:** Alinha o **conjunto inteiro** de linhas verticalmente quando há quebra de linha.
* **`flex-wrap`:** Controla a quebra de linha (`wrap` quebra para a linha de baixo; `nowrap` mantém tudo na mesma linha).
* **`gap`:** Define o espaçamento interno entre os itens (substitui o uso de `margin` em cada filho).

### Propriedades dos Itens (Filhos)
* **`flex-grow: 1;`:** Faz o item crescer para ocupar o espaço restante disponível no container.
* **`flex: 15%;`:** Define a proporção/base flexível que o item vai ocupar.

---

## 24. CSS Grid Layout (`display: grid`)

O **CSS Grid** permite criar layouts bidimensionais (linhas e colunas ao mesmo tempo).

### Definindo Colunas e Linhas
* `grid-template-columns`: Define o número e a largura das colunas (ex: `200px 200px 200px` ou `auto auto auto`).
* `grid-template-rows`: Define a altura das linhas.
* `grid-auto-rows`: Define uma altura padrão automática para todas as linhas criadas dinamicamente (ex: `grid-auto-rows: 200px;`).
* **Unidade `fr` (Fração):** Distribui o espaço disponível de forma proporcional e responsiva:
  ```css
  .container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr; /* Cria 3 colunas iguais */
  }
  ```

### Alinhamento no Grid
* `justify-items` (horizontal) e `align-items` (vertical): Alinham o conteúdo **dentro** de cada célula/item individualmente.
* `justify-content` (horizontal) e `align-content` (vertical): Alinham o **conjunto** das colunas/linhas dentro do container.

### Estruturando Layouts com `grid-template-areas`
Você pode desenhar o esqueleto da página nomeando cada área e vinculando cada tag à sua respectiva área:

```css
.container {
  display: grid;
  grid-template-areas:
    "header header"
    "aside article"
    "section section"
    "footer footer";
}

header  { grid-area: header; }
aside   { grid-area: aside; }
article { grid-area: article; }
section { grid-area: section; }
footer  { grid-area: footer; }
```

> **Flexbox + Grid:** Você pode usar os dois juntos! Use **CSS Grid** para estruturar o layout macro da página (colunas principais, header, footer) e **Flexbox** para alinhar os elementos internos de cada seção.

---

## 25. Importando Arquivos CSS e Boas Práticas

### Importando CSS (`@import`)
Permite importar um arquivo CSS externo diretamente dentro de outro arquivo CSS (útil para modularizar o projeto). Deve ficar sempre nas primeiras linhas do arquivo principal:
```css
@import "header.css";
```

### Boas Práticas de Desenvolvimento Front-End
* **Reset inicial:** Sempre zere `margin` e `padding` e defina `box-sizing: border-box;` no seletor `*` logo no início do CSS.
* **Fluxo de trabalho:** Estruture primeiro todo o HTML semântico da página e só depois comece a estilizar no CSS.
* **Reaproveitamento:** Se vários elementos compartilham o mesmo visual, crie uma classe genérica para evitar repetir código.
* **Listas como menus:** Usar `<ul>` com itens `<li>` estilizados como botões é uma excelente prática para criar barras de navegação.
````[cite: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41]
