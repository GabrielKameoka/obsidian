**O objetivo do Repository Pattern** é **abstrair o acesso a dados** e **separar a lógica de persistência da lógica de negócio**, criando uma camada intermediária que permite que o restante da aplicação interaja com os dados de forma consistente e desacoplada.

### 🎯 Por que ele foi criado?

O Repository Pattern surgiu como uma resposta à necessidade de:

- **Evitar acoplamento direto com o banco de dados ou ORM** (como Entity Framework, Dapper, etc.)
- **Facilitar testes unitários**, permitindo simular o acesso a dados sem depender de uma base real
- **Organizar o código**, centralizando operações de leitura e escrita em um único lugar
- **Promover a reutilização**, evitando duplicação de lógica de acesso a dados

### 🧠 O que ele faz na prática?

Ele atua como um **intermediário entre o domínio da aplicação e a fonte de dados**, oferecendo métodos como:

```csharp
Produto GetById(int id);
IEnumerable<Produto> GetAll();
void Add(Produto produto);
void Update(Produto produto);
void Delete(int id);
```

Esses métodos são definidos em uma **interface** (ex: `IProdutoRepository`) e implementados em uma **classe concreta** (ex: `ProdutoRepository`), que usa o ORM ou outro mecanismo para acessar o banco.

### ✅ Benefícios

- **Desacoplamento**: a lógica de negócio não precisa saber como os dados são armazenados
- **Testabilidade**: você pode usar mocks ou fakes para testar serviços sem tocar no banco
- **Flexibilidade**: trocar de banco ou tecnologia de persistência sem afetar o domínio
- **Manutenção facilitada**: mudanças na lógica de acesso a dados ficam isoladas no repositório

### 💡 Exemplo de um projeto:

#### Com Repository Pattern:

- Muda apenas:
	 - `Program.cs`
	 - `appsettings.json`
	 - `CleanArchitectureContextFactory.cs`
	 - `ProdutoRepository.cs` (se houver lógica específica)

#### Sem Repository Pattern:

- Muda:
	- `Program.cs`
	- `appsettings.json`
	- Todos os serviços que usam `DbContext`
	- Todos os controllers que acessam o banco diretamente
	- Testes que simulam o banco

### 🧱 Como o Repository Pattern se encaixa no Onion Architecture

Na [[Onion Architecture]], o sistema é dividido em camadas concêntricas:

1. **Domain**: entidades e interfaces
2. **Application**: casos de uso e orquestração
3. **Infrastructure**: implementação técnica (banco, arquivos, APIs)
4. **Presentation/API**: interface com o usuário

O **Repository Pattern** aparece como uma **ponte entre o domínio e a infraestrutura**:

- A **interface do repositório** (ex: `IProdutoRepository`) vive na **camada de domínio ou aplicação**
- A **implementação concreta** (ex: `ProdutoRepository`) vive na **camada de infraestrutura**
- A **injeção de dependência** ocorre na **API**, conectando tudo

O **Repository Pattern não é obrigatoriamente parte da Clean Architecture**, mas sim **um padrão comumente utilizado dentro da estrutura proposta pela Clean Architecture**.

**Obs:** As interfaces de repositório **devem ficar na camada Domain**, e as implementações que herdam as interfaces **devem ficar na cama Infrastructure**.

# Porque?

### Colocar as interfaces de repositório no Domain permite:

- **Definir contratos de persistência** sem acoplar à tecnologia (ex: EF Core, Dapper)
- **Inverter a dependência**: o domínio **depende apenas de abstrações**, não de implementações
- **Facilitar testes**: você pode simular repositórios com mocks ou fakes

###  Colocar as implementações na Infrastructure permite:

- **Isolar o código dependente de tecnologia**
- **Trocar a implementação sem afetar o domínio**
- **Manter o domínio limpo e testável**

