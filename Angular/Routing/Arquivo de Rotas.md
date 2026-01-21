O `app.routes` (ou `app-routing.module.ts`) é o **arquivo central de configuração de rotas** da aplicação Angular. Ele define como a aplicação navega entre diferentes páginas/components.

## 🎯 **Função Principal:**

**Mapear URLs para Components** - Quando o usuário acessa uma URL específica, o Angular usa este arquivo para saber qual componente exibir.

### 1. **Navegação Básica**
```ts
{ 
	path: 'products', 
	component: ProductsComponent 
}

```

- Acessando `/products` → mostra `ProductsComponent`

### 2. Redirecionamentos
```ts
{ 
  path: '', 
  redirectTo: '/home', 
  pathMatch: 'full' 
}
```

- Rota vazia (`/`) redireciona para `/home`

### 3. Rotas com Layout compartilhados
```ts
{
  path: '',
  component: LayoutComponent,
  children: [
    { path: 'dashboard', component: DashboardComponent },
    { path: 'profile', component: ProfileComponent }
  ]
}
```
- Rotas filhas herdam o layout do componente pai