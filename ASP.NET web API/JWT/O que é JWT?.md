O **JWT (JSON Web Token)** em .NET é um **padrão de token** usado para autenticação e autorização em aplicações web e APIs. Ele é um objeto compacto e seguro, representado em formato **JSON**, que carrega informações sobre o usuário e pode ser validado sem precisar consultar o banco de dados a cada requisição.

Um JWT é dividido em **três partes**, separadas por pontos:

![[Três partes do JWT]]

## O que são as chaves?

**Chaves** são valores secretos ou públicos usados em **criptografia** para assinar e validar tokens. Elas garantem que o JWT não foi adulterado e que realmente veio de quem diz ter emitido.

Existem dois tipos principais:


![[Dois tipos de chaves]]