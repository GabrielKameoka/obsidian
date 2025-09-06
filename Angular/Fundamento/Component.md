De forma simples, **componentes são os blocos de construção fundamentais de uma aplicação Angular.** Eles são pedaços de código reutilizáveis que controlam uma parte específica e visual da tela (a View).

Pense em uma interface de usuário como um quebra-cabeça. Cada peça desse quebra-cabeça — o cabeçalho, o menu de navegação, um card de produto, um botão, um formulário — pode ser um componente.

Um componente é formado por 3 partes que trabalham juntas:

1. **Classe(TypeScript - `.ts`)**
	- é o cérebro do componente.
	- Uma classe TypeScript define as **propriedades** (os dados) e os **métodos** (a lógica) que o componente usa.
```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-minha-classe', // <-- A tag HTML personalizada
  templateUrl: './minha-classe.component.html', // <-- O arquivo HTML
  styleUrls: ['./minha-classe.component.css'] // <-- O arquivo CSS
})
export class MinhaClasseComponent {
  // Propriedade (dado)
  titulo: string = 'Olá, Mundo!';

  // Método (lógica)
  clicarBotao(): void {
    alert('Botão clicado!');
  }
}
```

2. **Template(html - `.html`)**
	- É o esqueleto do componente
	- Ele usa uma sintaxe especial do Angular (como `{{ }}` para interpolação, `(click)` para eventos, `*ngFor` para loops) para exibir dados dinâmicos da classe e responder às interações do usuário.
```html
<div class="card">
  <h2>{{ titulo }}</h2> <!-- Exibe o valor da propriedade 'titulo' -->
  <button (click)="clicarBotao()">Clique Aqui</button>
  <!-- Chama o método 'clicarBotao()' quando clicado -->
</div>
```

3. **Estilo(css/scss - `.css` / `.scss`)
	- São as "roupas" do componente.
    
	- Define o **visual e o layout** do template HTML.
    
	- Os estilos são normalmente _escopados_, meaning que o CSS escrito aqui geralmente se aplica **apenas** a este componente específico, não vazando para outros componentes da aplicação, o que evita conflitos.
```css
.card {
  border: 1px solid #ccc;
  border-radius: 5px;
  padding: 1rem;
  background-color: #f9f9f9;
}
button {
  background-color: blue;
  color: white;
}
```

### De onde vem a reutilização?

Um componente pode ser chamado em qualquer parte e em qualquer momento da aplicação. Por exemplo: 
```html
<app-header></app-header>
<app-sidebar></app-sidebar>

<!-- Nosso componente é renderizado aqui! -->
<app-minha-classe></app-minha-classe>

<app-footer></app-footer>
```
