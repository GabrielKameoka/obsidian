Um módulo em Angular é uma classe TypeScript decorada com `@NgModule()` que serve para:

- Agrupar componentes, diretivas, pipes e serviços relacionados
    
- Definir limites de compilação(falo que todos os outros componentes podem usar esse componentes com o exports)
    
- Gerenciar escopo de funcionalidades

### Estrutura básica:
```ts
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';

@NgModule({
  declarations: [
    // Componentes, diretivas e pipes
  ],
  imports: [
    // Outros módulos necessários
  ],
  exports: [
    // O que fica disponível para outros módulos
  ],
  providers: [
    // Serviços
  ],
  bootstrap: [
    // Componente raiz (apenas no AppModule)
  ]
})
export class MeuModule { }
```

# Relação entre Module e Component

### 1. **Container x Conteúdo**
- **Módulos** são **containers** que agrupam [[Component]]
- **Componentes** são **conteúdos** dentro dos módulos

### 2. **Registro e Declaração**
```ts
// MÓDULO contém COMPONENTES
@NgModule({
  declarations: [ // ← Componentes registrados aqui
    MeuComponente,
    OutroComponente,
    ListaComponente
  ],
  imports: [CommonModule],
  exports: [MeuComponente]
})
export class MeuModule { }`
```
