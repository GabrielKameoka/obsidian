## 🎯 **O que são Services?**

**Services** (serviços) são classes TypeScript que contêm **lógica de negócio reutilizável** e **funcionalidades compartilhadas** entre diferentes componentes.

``Componentes (Clientes) → Services (Garçom) → Dados (Cozinha)``

- **Clientes** (componentes) pedem comida
- **Garçom** (service) busca na cozinha e entrega
- **Cozinha** (API, dados, lógica) prepara o pedido

### Definição técnica

```ts
// user.service.ts
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'  // Disponível em toda aplicação
})
export class UserService {
  // Lógica reutilizável aqui
}
```

### Como usar:

### 1. Criando o service
`ng generate service service/user`

### 2. Implementando o service

```ts
// user.service.ts
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Injectable({
  providedIn: 'root'
})
export class UserService {
  private apiUrl = 'https://api.meusite.com';
  
  constructor(private http: HttpClient) { }
  
  // Buscar todos usuários
  getUsers() {
    return this.http.get(`${this.apiUrl}/users`);
  }
  
  // Buscar usuário por ID
  getUserById(id: number) {
    return this.http.get(`${this.apiUrl}/users/${id}`);
  }
}
```

### 3. Usando no componente

```ts 
// user.component.ts
import { Component, OnInit } from '@angular/core';
import { UserService } from './user.service';

@Component({
  selector: 'app-user',
  template: `
    <div *ngFor="let user of users">
      {{ user.name }}
    </div>
  `
})
export class UserComponent implements OnInit {
  users: any[] = [];
  
  constructor(private userService: UserService) { }
  
  ngOnInit() {
    this.loadUsers();
  }
  
  loadUsers() {
    this.userService.getUsers().subscribe({
      next: (data: any) => {
        this.users = data;
      },
      error: (error) => {
        console.error('Erro ao carregar usuários:', error);
      }
    });
  }
}
```