JSON Web Token é um padrão aberto (RFC 7519) para autenticação e autorização baseado em tokens no formato JSON. É um **token auto-contido** que carrega todas as informações necessárias para verificação em si mesmo.

### **2. Fluxo Básico**
1. **Autenticação**: Cliente(Browser) envia credenciais (login/senha) ao servidor
2. **Validação**: Servidor verifica as credenciais no banco/Identity Provider
3. **Geração**: Servidor cria um JWT assinado digitalmente
4. **Retorno**: JWT é enviado ao cliente (geralmente em resposta ao login)
5. **Armazenamento**: Cliente guarda o JWT (localStorage, cookies, memória)
6. **Reutilização**: Cliente envia o JWT no cabeçalho `Authorization: Bearer <token>` das requisições subsequentes
7. **Verificação**: Servidor valida a assinatura e conteúdo do JWT sem consultar banco
8. **Acesso**: Se válido, requisição é processada

