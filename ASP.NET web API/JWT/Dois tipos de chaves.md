## 1. Chave **simétrica**
- **Definição:** A mesma chave é usada para **assinar** e **validar** o token.
- **Exemplo:** Algoritmo `HS256` (HMAC com SHA-256).
- **Uso:**
    - O servidor gera o token usando a chave secreta.
    - O mesmo servidor valida o token com essa mesma chave.
- **Vantagem:** Simples e rápido.
- **Desvantagem:** Todos os serviços que precisam validar o token devem conhecer a chave secreta → aumenta risco se a chave vazar.

## 2. Chave **assimétrica**
- **Definição:** Usa um **par de chaves**:
    - **Privada:** usada para assinar o token.
    - **Pública:** usada para validar o token.
- **Exemplo:** Algoritmo `RS256` (RSA com SHA-256).
- **Uso:**
    - O servidor emissor guarda a chave privada em segredo.
    - Qualquer serviço pode validar o token usando a chave pública.
- **Vantagem:** Mais seguro em ambientes distribuídos, porque a chave pública pode ser compartilhada sem risco.
- **Desvantagem:** Mais complexo e um pouco mais lento.