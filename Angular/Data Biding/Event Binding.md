O **Event Binding** é um tipo de *data binding* que permite que seu [[Component]] responda a eventos do DOM (como clicks, teclas, mouse, etc.) executando métodos TypeScript.

**Sintaxe básica**
``<elemento (evento)="metodoNoComponente($event)">``

## Tipos Comuns de Eventos

### 1. **Eventos de Mouse**
```html
<button (click)="onClick()">Clique aqui</button>
<div (dblclick)="onDoubleClick()">Duplo clique</div>
<div (mouseenter)="onMouseEnter()">Mouse enter</div>
<div (mouseleave)="onMouseLeave()">Mouse leave</div>
<div (mousemove)="onMouseMove($event)">Mouse move</div>`
```

### 2. **Eventos de Teclado**
```html
<input (keydown)="onKeyDown($event)" placeholder="Key down">
<input (keyup)="onKeyUp($event)" placeholder="Key up">
<input (keypress)="onKeyPress($event)" placeholder="Key press">`
```

### 3. **Eventos de Formulário**
```html
<form (submit)="onSubmit($event)">
  <input (change)="onChange($event)" type="file">
  <input (input)="onInput($event)" placeholder="Digite algo">
  <select (change)="onSelectChange($event)">
    <option value="1">Opção 1</option>
    <option value="2">Opção 2</option>
  </select>
</form>`
```

### 4. **Eventos de Foco**
```html
<input (focus)="onFocus()" placeholder="Foque aqui">
<input (blur)="onBlur()" placeholder="Perde foco">`
```