
# Exercícios de Desenvolvimento Web

Repositório com **16 exercícios práticos** de HTML, CSS, JavaScript e Bootstrap, organizados por tema para facilitar o estudo de conceitos fundamentais de desenvolvimento web.

Os exemplos são arquivos HTML independentes, localizados na pasta [`Exercicios/`](Exercicios/). A maioria pode ser executada diretamente em um navegador, sem instalação de dependências.

## Estrutura do repositório

### HTML

| Arquivo | Descrição |
| --- | --- |
| [`pagina-simples.html`](Exercicios/pagina-simples.html) | Estrutura básica de uma página HTML |
| [`estrutura-texto-html.html`](Exercicios/estrutura-texto-html.html) | Uso de títulos, parágrafos e separadores `<hr>` |
| [`estrutura-html-completa.html`](Exercicios/estrutura-html-completa.html) | Página com imagem, lista ordenada e formulário |
| [`template-base.html`](Exercicios/template-base.html) | Template HTML base para novos projetos |

### Formulários

| Arquivo | Descrição |
| --- | --- |
| [`formulario-basico.html`](Exercicios/formulario-basico.html) | Formulário com envio via POST para um arquivo PHP externo ao repositório |
| [`formulario-completo.html`](Exercicios/formulario-completo.html) | Formulário com campos de texto, e-mail, telefone, data e validação `required` |

### CSS

| Arquivo | Descrição |
| --- | --- |
| [`css-interno-estilizacao.html`](Exercicios/css-interno-estilizacao.html) | Estilização com CSS interno: cores, margens e alinhamento |
| [`css-seletor-id.html`](Exercicios/css-seletor-id.html) | Uso de seletores por ID |
| [`css-posicionamento-basico.html`](Exercicios/css-posicionamento-basico.html) | Posicionamento e `overflow` |
| [`css-box-model.html`](Exercicios/css-box-model.html) | Margens, `padding`, bordas e `overflow` |
| [`media-query-responsivo.html`](Exercicios/media-query-responsivo.html) | Responsividade com media queries (`@media`) |
| [`web-fontes-google.html`](Exercicios/web-fontes-google.html) | Carregamento de fontes externas via Google Fonts |

### Bootstrap

| Arquivo | Descrição |
| --- | --- |
| [`bootstrap-grid-system.html`](Exercicios/bootstrap-grid-system.html) | Sistema de grid do Bootstrap 4, utilizando linhas e colunas |

### JavaScript

| Arquivo | Descrição |
| --- | --- |
| [`javascript-troca-imagem.html`](Exercicios/javascript-troca-imagem.html) | Modificação do atributo `src` de uma imagem com eventos `onclick` |
| [`javascript-funcoes-dom.html`](Exercicios/javascript-funcoes-dom.html) | Funções, `alert()` e manipulação do DOM com `getElementById` |
| [`javascript-divisao-prompt.html`](Exercicios/javascript-divisao-prompt.html) | Interação com `prompt()` e cálculo de divisão |

---

## Como executar os exercícios

### Pré-requisitos

- Um navegador atualizado, como Chrome, Firefox ou Edge.
- Opcionalmente, Git para clonar o repositório.
- Opcionalmente, um editor de código, como Visual Studio Code.

**Não é necessário instalar Node.js, npm ou pacotes JavaScript** para os exercícios existentes.

### 1. Obter os arquivos

Clone o repositório:

```bash
git clone https://github.com/fhenrique77/Exerc-cios-de-Desenvolvimento-Web-.git
cd Exerc-cios-de-Desenvolvimento-Web-
```

Também é possível obter os arquivos pela opção **Code > Download ZIP** do GitHub e extrair o conteúdo.

### 2. Abrir um exercício diretamente no navegador

1. Entre na pasta `Exercicios/`.
2. Escolha um dos arquivos com extensão `.html`.
3. Dê um duplo clique no arquivo ou use **Abrir com** e selecione seu navegador.
4. Para modificar o exemplo, abra o mesmo arquivo em um editor, salve as alterações e atualize a página.

Exemplo para começar: [`Exercicios/pagina-simples.html`](Exercicios/pagina-simples.html).

Esse procedimento é suficiente para a maioria dos exercícios de HTML, CSS e JavaScript básico.

### 3. Opcional: utilizar um servidor HTTP local

Para acessar os exercícios por `http://localhost` em vez de `file://`, abra o terminal **na raiz do repositório** e execute:

```bash
python -m http.server 8000
```

No Linux/macOS, caso necessário, utilize `python3` em vez de `python`.

Depois, abra no navegador:

```text
http://localhost:8000/Exercicios/pagina-simples.html
```

Substitua `pagina-simples.html` pelo nome do exercício desejado.

Para encerrar o servidor, pressione `Ctrl+C` no terminal.

> Esse servidor Python serve arquivos estáticos. **Ele não executa PHP** nem substitui um backend de processamento de formulários.

Também é possível usar uma extensão de servidor local no editor, como o Live Server, mas ela não é obrigatória.

---

## Exemplos para experimentar

| Exercício | Como testar |
| --- | --- |
| `pagina-simples.html` | Abrir e observar a estrutura e o texto da página |
| `css-box-model.html` | Alterar margens, bordas e `padding` no código e atualizar o navegador |
| `media-query-responsivo.html` | Redimensionar a janela para observar as mudanças de layout |
| `bootstrap-grid-system.html` | Observar a disposição de linhas e colunas; requer acesso ao CSS externo do Bootstrap |
| `javascript-divisao-prompt.html` | Informar dois valores nas caixas `prompt()` e observar o resultado exibido por `alert()` |
| `javascript-funcoes-dom.html` | Interagir com os elementos e acompanhar as alterações do DOM |
| `formulario-completo.html` | Preencher os campos e observar a validação obrigatória do navegador |

---

## Dependências externas e limitações

### Formulário com PHP

O arquivo `Exercicios/formulario-basico.html` contém:

```html
<form action="welcome.php" method="post">
```

O arquivo **`welcome.php` não está incluído neste repositório**.

Portanto, é possível visualizar o formulário, mas **o processamento do envio não está implementado aqui**.

Para executar essa parte, seria necessário criar o script PHP e utilizar um servidor configurado para PHP.

O arquivo `formulario-completo.html` demonstra campos e validação HTML, mas também não fornece um backend para armazenar ou processar as informações submetidas.

### Recursos que dependem de internet

- `bootstrap-grid-system.html` carrega o CSS do Bootstrap 4 a partir de um CDN.
- `web-fontes-google.html` solicita arquivos de fontes ao Google Fonts.
- Alguns exemplos fazem referência a imagens hospedadas externamente.

Sem conexão à internet, esses recursos podem não ser carregados, embora os arquivos HTML continuem abrindo.

### Troca de imagem com JavaScript

O arquivo `javascript-troca-imagem.html` utiliza uma imagem inicial remota, mas os botões tentam carregar:

- `pic_bulbon.gif`
- `pic_bulboff.gif`

Esses GIFs **não estão versionados** na pasta `Exercicios/`, então os botões podem resultar em imagens não encontradas.

Para testar toda a interação, será necessário disponibilizar as imagens esperadas ou ajustar os caminhos no código.

---

## Tecnologias utilizadas

| Tecnologia | Conceitos aplicados |
| --- | --- |
| HTML5 | Estrutura, formulários, listas e elementos semânticos |
| CSS3 | Estilização, posicionamento, box model e responsividade |
| JavaScript | Eventos, funções, entrada de dados e manipulação do DOM |
| Bootstrap 4 | Sistema de grid responsivo |

---

## Organização dos arquivos

```text
Exerc-cios-de-Desenvolvimento-Web-/
├── Exercicios/
│   ├── pagina-simples.html
│   ├── estrutura-texto-html.html
│   ├── estrutura-html-completa.html
│   ├── template-base.html
│   ├── formulario-basico.html
│   ├── formulario-completo.html
│   ├── css-interno-estilizacao.html
│   ├── css-seletor-id.html
│   ├── css-posicionamento-basico.html
│   ├── css-box-model.html
│   ├── media-query-responsivo.html
│   ├── web-fontes-google.html
│   ├── bootstrap-grid-system.html
│   ├── javascript-troca-imagem.html
│   ├── javascript-funcoes-dom.html
│   └── javascript-divisao-prompt.html
└── README.md
```

---

## Autor

**Felipe Henrique Oliveira Sousa**

Estudante de Engenharia de Software na Universidade de Brasília (UnB).

GitHub: [@fhenrique77](https://github.com/fhenrique77)

Projeto desenvolvido para praticar conceitos fundamentais de desenvolvimento web por meio de exercícios de HTML, CSS, JavaScript e Bootstrap.
