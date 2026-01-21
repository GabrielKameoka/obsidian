O `@ViewChild` é um **decorador** fundamental no Angular que permite a um componente pai obter uma referência direta a um **elemento do DOM**, um **componente filho**, uma **diretiva** ou até mesmo um **provider** que está declarado em seu próprio template.

### A Sintaxe e os Seus Modos de Busca

A forma de usar o `@ViewChild` muda dependendo do que você quer buscar.
#### Buscando por um Componente ou Diretiva
Este é o caso mais comum. Você usa o _type_ (a classe) do componente ou diretiva como argumento.

```typescript
import { Component, ViewChild, AfterViewInit } from '@angular/core';
import { MeuComponenteFilhoComponent } from './meu-componente-filho.component';

@Component({
  selector: 'app-pai',
  template: `
    <app-meu-componente-filho></app-meu-componente-filho>
  `
})
export class PaiComponent implements AfterViewInit {
  // ViewChild que busca pela CLASSE do componente filho
  @ViewChild(MeuComponenteFilhoComponent) filho!: MeuComponenteFilhoComponent;

  ngAfterViewInit() {
    // Agora podemos acessar qualquer método ou propriedade PÚBLICA do componente filho
    this.filho.metodoDoFilho();
    console.log(this.filho.algumaPropriedade);
  }
}
```

#### Buscando por um Elemento DOM Nativo (com Template Reference Variable)

Usando uma **variável de referência de template** (ex: `#meuInput`), você pode acessar o elemento DOM nativo.

**No Template:**
```html
<input #meuInput type="text" placeholder="Digite algo">
<button (click)="focaNoInput()">Focar no Input</button>
```

**No Componente:**
```typescript
import { Component, ViewChild, ElementRef } from '@angular/core';

@Component({...})
export class MeuComponent {
  // ViewChild que busca por uma VARIÁVEL DE TEMPLATE e retorna um ElementRef
  @ViewChild('meuInput') inputRef!: ElementRef<HTMLInputElement>;

  focaNoInput() {
    // A propriedade 'nativeElement' dá acesso ao elemento DOM real
    this.inputRef.nativeElement.focus();
    this.inputRef.nativeElement.value = 'Valor alterado pelo pai';
  }
}
```

**⚠️ Aviso de Segurança:** Manipular o `nativeElement` diretamente pode contornar o mecanismo de data binding do Angular e introduzir vulnerabilidades XSS. Use com cuidado e preferencialmente apenas para operações que o Angular não abstrai, como `.focus()`.