## 1. Para validações que retornam true ou false
Use sempre variáveis. 
por exemplo use:
```ts
const INVALID_PHONE = !phone || phone.length < 10 || phone.length > 11;

if (INVALID_PHONE) {
return 'telefone indisponível ou inválido'
}
```
ao invés de:
```ts
if (!phone || phone.length < 10 || phone.length > 11) {
return 'telefone indisponível ou inválido'
}
```

