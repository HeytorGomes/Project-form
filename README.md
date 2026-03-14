# Projeto Formulário (Estrelas do Amanhã)

## ✅ Visão Geral
Esse projeto é um formulário web responsivo para matrícula em uma escola de educação infantil (Estrelas do Amanhã). Ele foi construído usando apenas HTML e CSS (sem JavaScript) e foca em:

- Layout limpo e acessível
- Campos de formulário estilizados (inputs, selects, textarea, radio buttons)
- Upload de arquivos com área de arrastar soltar (dropzone)
- Comportamento adaptável para dispositivos móveis

## 🧭 Estrutura do Projeto

```
index.html
styles/
  index.css
  global.css
  layout.css
  forms.css
  fields/
    input.css
    radio.css
    droparea.css
assets/
  icons/
```

## 🗂️ Diagrama de Arquitetura (visão rápida)

```mermaid
flowchart TB
  A[index.html] --> B[styles/index.css]
  B --> C[styles/global.css]
  B --> D[styles/layout.css]
  B --> E[styles/forms.css]
  B --> F[styles/fields/input.css]
  B --> G[styles/fields/radio.css]
  B --> H[styles/fields/droparea.css]
  A --> I[assets/icons/*]
```

---

## 🧩 README detalhado (passo a passo do código)

### 1) Estrutura do HTML (`index.html`)
O arquivo `index.html` é o ponto de partida. Ele contém:

- `<head>` com metadados, links para fontes e o CSS principal (`styles/index.css`).
- `<body>` com um container principal que abriga o formulário.

#### 1.1) Cabeçalho e contexto
O trecho inicial define o título e um pequeno texto que informa o propósito do formulário:

```html
<h1>Formulário de Matrícula</h1>
<p>Preencha os dados abaixo para matricular seu filho na escola de educação infantil Estrelas do Amanhã.</p>
```

#### 1.2) Formulário principal (`<form>`)
O formulário é construído com `fieldset` + `legend` para agrupar visualmente seções relacionadas.

- `fieldset.child-info` — informações da criança
- `fieldset.address` — endereço residencial
- `fieldset.study-shift` — turno (manhã / tarde) com botões de rádio customizados

Cada campo é envolvido por um wrapper semântico (`input-wrapper`, `select-wrapper`, `textarea-wrapper`) que controla espaçamento e alinhamento.

> 💡 Dica: usar `fieldset` + `legend` melhora acessibilidade e estrutura do formulário.

#### 1.3) Radio buttons com estilo customizado
Os botões de rádio não são nativos visuais. O HTML usa uma estrutura como:

```html
<div class="radio-wrapper">
  <div class="radio-inner">
    <div class="radio-image"></div>
    <input type="radio" name="study-shift" value="morning" id="morning">
    <label for="morning">Manhã</label>
  </div>
  ...
</div>
```

O input real fica escondido (com `all: unset` e posicionamento `absolute`) e a interação visual é feita via CSS.

### 2) Fluxo de estilos (CSS)
O CSS é modularizado para facilitar manutenção. O arquivo `styles/index.css` importa os demais arquivos.

#### 2.1) `styles/global.css` – Variáveis e reset
Define as variáveis (`--text`, `--surface`, `--stroke-highlight`, etc.) e aplica reset básico para tornar o estilo consistente em todos os navegadores.

#### 2.2) `styles/layout.css` – Layout geral
Controla o layout da página:

- largura máxima e centralização do container principal
- espaçamento entre seções
- comportamento responsivo (breakpoints)

#### 2.3) `styles/forms.css` – Estilos de formulário comuns
Define padrões para:

- labels e campos (`label`, `.input-wrapper`, `.select-wrapper`)
- agrupamento de campos (grids, flexbox)
- estados de validação (focus, invalid)

#### 2.4) `styles/fields/` – Componentes de campo
A pasta `styles/fields/` agrupa estilos específicos para cada tipo de campo, mantendo o CSS organizado (separação de responsabilidades).

- `input.css` — controla aparência de inputs (`text`, `date`, `number`), `textarea`, `select` e fornece regras de validação (ex.: estados `:invalid`).
- `radio.css` — estiliza o componente de radio personalizado (grid das opções, estados hover/checked usando `:has(:checked)` e ícones SVG).
- `droparea.css` — define o visual da zona de upload, incluindo efeitos de hover e instruções para arrastar/soltar.

### 3) Como ler o código na prática (passo a passo)

1. **Abrir `index.html`**
   - Verifique a estrutura do formulário e como cada campo está agrupado.
   - Observe as classes, pois elas correspondem diretamente às regras em `styles/`.

2. **Abrir `styles/index.css`**
   - Veja a ordem de importação para entender quais estilos são aplicados primeiro.
   - Confirme que `global.css` vem antes de `layout.css`, que vem antes de `forms.css`, etc.

3. **Explorar um campo específico**
   - Se quiser entender o estilo de um `input[type="date"]`, abra `styles/fields/input.css`.
   - Se quiser entender o comportamento do grupo de rádio, abra `styles/fields/radio.css`.

---

## ✨ Principais Recursos Implementados

### ✅ Botões de rádio customizados
- Cada opção de rádio é estilizada como um bloco (`.radio-inner`) com ícones SVG.
- Usa `:has(:checked)` para aplicar estilos ao campo selecionado.

### ✅ Área de upload de arquivo (dropzone)
- Um input `type="file"` estilizado para parecer uma área de arrastar e soltar.
- Permite indicar ao usuário onde clicar ou arrastar o arquivo.

### ✅ Acessibilidade
- Labels corretamente associados aos inputs (`for` / `id`).
- Estados de foco visíveis através de outline.&nbsp;

## 🚀 Como Executar / Testar
1. Abra `index.html` no navegador (duplo clique ou via servidor local).
2. Para um servidor local (recomendado), execute um servidor HTTP simples:

```sh
# Com Python 3 (no diretório do projeto)
python -m http.server 8000
```

Acesse em: `http://localhost:8000`

## 🧩 Modificando o Formulário

### Adicionar novos campos
1. No `index.html`, adicione o elemento dentro do `<form>` (usando `input-wrapper`, `select-wrapper`, etc.).
2. Adapte os estilos no CSS existente se precisar de nova composição.

### Estilizar novos campos ou componentes
- Utilize a pasta `styles/fields/` para manter cada tipo de campo isolado.
- Importe essas definições no `styles/index.css` (se necessário) para garantir carregamento.

## 🌱 Boas Práticas Aplicadas
- Uso de CSS custom properties (`--variavel`) para facilitar tema e manutenção.
- Organização modular de CSS por responsabilidade (layout vs componentes).
- Classes semânticas (`input-wrapper`, `radio-wrapper`) para clareza.

## 📝 Possíveis Melhorias Futuras
- Adicionar validação de formulário com JavaScript para feedback imediato.
- Implementar real “drag & drop” no upload de arquivos (com JS).
- Suporte a múltiplos idiomas (i18n).
- Adicionar testes automatizados de acessibilidade (axe, lighthouse).
