## Header (cabeçalho)

- **Finalidade:** O _header_ descreve **como o token deve ser interpretado e validado**. Ele não carrega dados do usuário, mas sim **metadados técnicos**.

- **O que contém:**
    - **alg (algorithm):** Qual algoritmo foi usado para assinar o token (ex.: `HS256`, `RS256`).
    - **typ (type):** Tipo do token, geralmente `JWT`.
    - **kid (key id):** Opcional, identifica qual chave foi usada (útil em rotação de chaves).

- **Por que é importante:**
    - Permite ao servidor saber **como validar a assinatura**.
    - Garante que o token não seja aceito com um algoritmo incorreto ou inseguro.
    - Facilita interoperabilidade entre sistemas diferentes.

## Payload (claims)

- **Finalidade**: O _payload_ carrega as **informações (claims)** sobre o usuário ou entidade autenticada. É o "conteúdo útil" do token.

- **Claims registrados (padrão):**
    - **iss (issuer):** Quem emitiu o token—ajuda a validar a origem.
    - **sub (subject):** Identificador do usuário ou entidade principal.
    - **aud (audience):** Quem deve aceitar o token (ex.: sua API).
    - **exp (expiration):** Data/hora de expiração—bloqueia uso após o prazo.
    - **nbf (not before):** Token só é válido a partir desta data/hora.
    - **iat (issued at):** Quando foi emitido—útil para auditoria.
    - **jti (JWT ID):** Identificador único—permite blacklist/controle de revogação.

- **Claims públicos:**
    - **role, permissions, email, name:** Informações de autorização e perfil.

- **Claims privados:**
    - **Customizados da sua aplicação:** Ex.: `tenantId`, `plan`, `features`.
    - Devem ser usados com parcimônia—não coloque dados sensíveis.

## Signature

- **Finalidade:** Garante integridade (não foi alterado) e autenticidade (foi emitido por quem diz ser).

- **Como é gerada:**
    - `signature = sign(base64url(header) + "." + base64url(payload), chave, alg)` 

- **Validação:**
    - O servidor verifica se a assinatura bate com o conteúdo e a chave esperada.
    - Se falhar, o token é rejeitado—mesmo que o payload pareça válido.
    - Ela é gerada já em hash, por isso retorna rejeitado mesmo que o payload é o mesmo.