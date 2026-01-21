Os **serviços de domínio** (ou _Domain Services_) são componentes que encapsulam **regras de negócio complexas** que **não pertencem naturalmente a uma única entidade**.

### 🧠 O que são serviços de domínio?

São **classes que contêm lógica de negócio** que:
- **Não se encaixa bem dentro de uma única entidade ou agregate root**
- **Envolve múltiplas entidades ou regras transversais**
- **Precisam ser reutilizadas em diferentes partes da aplicação**

Eles vivem na **camada de domínio** na [[Onion Architecture]] e **não conhecem detalhes de infraestrutura** (como banco de dados, HTTP, arquivos, etc.).