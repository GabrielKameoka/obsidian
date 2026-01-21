São tipos onde **a variável contém o valor diretamente**, não uma referência.
```cs
// Tipo valor - o valor é copiado
int a = 10;
int b = a;  // b recebe uma CÓPIA do valor de a
b = 20;     // a continua sendo 10
```
