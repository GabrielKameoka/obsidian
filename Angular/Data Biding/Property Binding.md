Permite que uma **Propriedade de uma tag HTML** seja **dinâmica**, conectada com uma variável de dados na classe correspondente do componente.
Em outras palavras: ele muda propriedades de atributo de acordo com a classe do [[Component]].

```ts
// component.ts
export class MeuComponente {
  imagemUrl: string = 'assets/foto.jpg';
  estaDesabilitado: boolean = true;
  corFundo: string = '#f0f0f0';
}
```
```html
<!-- template.html -->
<img [src]="imagemUrl" [alt]="'Foto de ' + nome">
<button [disabled]="estaDesabilitado">Clique aqui</button>
<div [style.background-color]="corFundo">Conteúdo</div>
<input [value]="nome">

<!-- Equivalente a -->
<img bind-src="imagemUrl">
```

