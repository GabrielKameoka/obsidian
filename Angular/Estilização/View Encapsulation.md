
View Encapsulation é o mecanismo pelo qual o Angular **isola os estilos CSS** de um componente, prevenindo que vazem para outros componentes e evitando que estilos externos interfiram no componente atual.

## Tipos de View Encapsulation

O Angular oferece três modos de encapsulamento:

### 1. **Emulated** (Padrão) - `ViewEncapsulation.Emulated`

```

import { Component, ViewEncapsulation } from '@angular/core';

@Component({
  selector: 'app-meu-componente',
  templateUrl: './meu-componente.component.html',
  styleUrls: ['./meu-componente.component.css'],
  encapsulation: ViewEncapsulation.Emulated // Este é o padrão
})
```

**Como funciona:**

- O Angular **emula** o Shadow DOM
    
- Adiciona atributos únicos aos elementos do componente
    
- Aplica os mesmos atributos nos seletores CSS
    
- **Não requer** suporte do navegador ao Shadow DOM
    

**Exemplo de saída:**

```
<!-- No template -->
<div _ngcontent-abc123>
  <p _ngcontent-abc123>Conteúdo</p>
</div>

<!-- Nos estilos -->
p[_ngcontent-abc123] {
  color: blue;
}`
```