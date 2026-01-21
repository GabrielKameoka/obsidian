É uma arquitetura em **camadas concêntricas**, onde as dependências fluem **para dentro**, em direção ao núcleo da aplicação. O nome "cebola" vem justamente dessa estrutura de camadas que você vai "descascando". Em uma Web API ASP.NET, ela promove separação de responsabilidades, baixo acoplamento e alta testabilidade.

![[Pasted image 20251113201912.png]]

Ela se baseia em **quatro camadas principais**, organizadas como anéis concêntricos:

#### 1. **Domain Layer (Núcleo)**
- Contém as _entidades_ e _interfaces_ que representam o modelo de negócio.
- Não depende de nenhuma outra camada.
- Exemplo: `Produto`, `Categoria`, `IProdutoRepository`.

#### 2. **Application Layer**
- Contém os _casos de uso_ e _serviços de aplicação_.
- Orquestra operações de negócio usando as entidades e interfaces do domínio.
- Exemplo: `ProdutoService`, `CategoriaService`.

#### 3. **Infrastructure Layer**
- Implementa as interfaces definidas no domínio.
- Contém acesso a banco de dados, serviços externos, arquivos, etc.
- Exemplo: `ProdutoRepository`, `CleanArchitectureContext`.

#### 4. **Presentation Layer (API)**
- Interface com o usuário ou cliente (navegador, app, etc.).
- Contém os _controllers_, _DTOs_, e _configurações_ da Web API.
- Exemplo: `ProdutoController`, `Startup.cs`, `Program.cs`.

**Domain e Application** representam a **parte interna** da arquitetura (o núcleo da aplicação), onde são **definidos os contratos, regras de negócio e serviços**.

**Infrastructure e API** representam a **parte externa**, que **implementa ou consome** os serviços definidos internamente.

