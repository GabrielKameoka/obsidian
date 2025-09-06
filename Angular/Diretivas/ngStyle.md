Permite **aplicar** estilos CSS dinamicamente a elementos HTML com base em expressões e condições do componente(Classe).

## Sintaxe básica:
```html
<div [ngStyle]="{propriedadeCSS : variavel}">Conteúdo</div>
```
```ts
export class MeuComponente {
	variavel: tipo = "valor";
}
```

## Exemplo de uso: 
Mudar a cor de acordo com a nota do aluno:
```html
<h1>Aprovados:</h1>

<div *ngFor="let aluno of ListaAluno">
  <p [ngStyle]="{ color: getColor(aluno.nota) }">{{ aluno.nome }} - {{ aluno.nota }}</p>
</div>
```
```ts
ListaAluno = [
    { nome: "Gabriel", nota: 10 },
    { nome: "Gabriella", nota: 11221 },
    { nome: "Fulano", nota: 6 },
  ];

  getColor(nota: number): string {
    if (nota > 7) {
      return 'green';
    } else {
      return 'red';
    }
  }
```
