# Aula-Bootstrap
# Projeto: Diário de Viagens - Europa

## 📖 Sobre o Projeto

Este é o projeto de conclusão de um módulo de desenvolvimento front-end, focado na criação de um site moderno e responsivo do zero. O resultado é uma **página única (single-page)** com o tema de um diário de viagens pela Europa, totalmente interativa e construída com as tecnologias essenciais do mercado.

O objetivo principal foi aplicar os conceitos de HTML5 para estrutura, CSS3 para estilização personalizada e, principalmente, dominar o uso do framework **Bootstrap 5** para criar um layout complexo de forma rápida e eficiente.

---

## ✨ Funcionalidades Implementadas

O site conta com uma série de funcionalidades que garantem uma experiência de usuário rica e moderna:

* **Layout Responsivo:** Utilizando o sistema de Grid do Bootstrap, a página se adapta perfeitamente a qualquer tamanho de tela, desde monitores grandes até celulares.
* **Navegação Inteligente (ScrollSpy):** A barra de navegação é fixa no topo e acompanha a rolagem do usuário, destacando automaticamente o link correspondente à seção visível na tela.
* **Rolagem Suave:** Clicar em um link do menu não "salta" para a seção, mas sim desliza a página de forma suave e elegante.
* **Seção Hero de Alto Impacto:** A página abre com uma grande imagem de fundo que ocupa a maior parte da tela, com textos sobrepostos, criando uma primeira impressão profissional.
* **Componentes Bootstrap:** Foram utilizados componentes como **Cards** para a galeria de lugares, **Formulários** estilizados para a seção de contato e **Botões** interativos.
* **Interatividade com JavaScript:**
  * Um formulário de contato que exibe uma mensagem de sucesso instantaneamente, sem recarregar a página.
  * Um player de música de fundo com um botão de controle para ligar e desligar o som, que inicia automaticamente no mudo para respeitar as políticas dos navegadores. 

---

## 🚀 Tecnologias e Ferramentas

Cada tecnologia foi escolhida com um propósito específico para a construção deste projeto:

* **HTML5:** Utilizado para a marcação e estruturação semântica de todo o conteúdo do site, definindo o que é um título, um parágrafo, uma seção, etc.

* **CSS3:** Responsável por toda a identidade visual que o Bootstrap não oferece por padrão. Foi usado para:
  * Definir a paleta de cores personalizada (turquesa, azul-claro).
  * Estilizar a seção Hero com sua imagem de fundo e sobreposição de cor.
  * Aplicar efeitos de `hover` e transições suaves.
  * Definir a tipografia e o estilo dos títulos.

* **Bootstrap 5:** A espinha dorsal do projeto. Este framework foi essencial para acelerar o desenvolvimento e garantir a responsividade. Seu uso se destaca em:
  * **Sistema de Grid (`.container`, `.row`, `.col-*`):** A base de todo o layout, organizando as seções e garantindo que o conteúdo se ajuste automaticamente em diferentes dispositivos.
  * **Componentes Prontos:** A `navbar` (com seu menu responsivo "hambúrguer"), os `card` e o `form` foram implementados rapidamente, economizando dezenas de linhas de código CSS.
  * **Classes Utilitárias:** Classes como `py-5` (espaçamento), `text-center` (alinhamento), `rounded-circle` (imagens redondas) e `fixed-top` (menu fixo) permitiram estilizar elementos diretamente no HTML de forma rápida e consistente.
  * **JavaScript Integrado:** O Bootstrap JS foi usado para a funcionalidade do menu "hambúrguer" e para o ScrollSpy.

* **JavaScript (Puro/Vanilla):** Adicionado para criar interatividades personalizadas que vão além do que o Bootstrap oferece:
  * Manipulação do DOM para exibir a mensagem de sucesso no formulário.
  * Controle do player de áudio (play, pause, mute e volume).

---

## 🛠️ Guia de Instalação e Execução

1. Faça o download do projeto (ZIP ou Git clone) e extraia os arquivos.

2. Baixe o Bootstrap 5 caso ainda não tenha e coloque a pasta `bootstrap` na raiz do projeto.

   meu-projeto/
    ├── index.html
    ├── css/
    │   └── style.css
    ├── img/
    │   ├── header-background.jpg
    │   └── logo.png
    └── bootstrap/
    ├── css/
    └── js/

3. Abra o arquivo `index.html` no navegador de sua preferência (Chrome, Firefox, etc.).

4. O site deverá carregar com todas as funcionalidades, incluindo a hero, navegação, cards e formulário interativo.

---

## 👨‍💻 Autor

**Yuri / DevYuriVieira**
