Clean Architecture em [ASP.NET](https://asp.net/) Web API é um padrão arquitetural que organiza o código em camadas concêntricas([[Onion Architecture]]), onde as dependências apontam sempre para o centro, seguindo o Princípio da Inversão de Dependência (DIP) com o objetivo principal de **separar as preocupações** e tornar o sistema:

- **Independente de frameworks**
- **Testável**
- **Independente de UI**
- **Independente de banco de dados**
- **Independente de qualquer agente externo**

A ideia do Clean Architecture é desacoplar o código, ou seja, deixar as classes menos ligadas entre elas. Basicamente o que faz a arquitetura limpa funcionar é a Inversão de dependência. Fora deixar altamente testáveis e fácil manutenção.

A **Inversão de Dependência** é a **cola** que mantém a Clean Architecture funcionando. Ela permite que:

- **Camadas internas** definam **o QUE** precisa ser feito (abstrações)
- **Camadas externas** definam **COMO** fazer (implementações)
- **O fluxo de dependência** seja controlado e invertido

ou seja, Camadas internas devem ser completamente isoladas das camadas externas, camadas internas não podem ver o que tem nas camadas externas, camadas externas dependem de camadas internas.

Pense que:

- **Você define as regras** ("preciso me esconder em algum lugar", "preciso de um lugar seguro")
- **Eu implemento** onde você pode se esconder (armário, debaixo da cama, atrás da cortina)
- Se mudarmos de casa (**trocar de tecnologia**), as **regras continuam as mesmas**, só os **esconderijos mudam**
omg absolute cinema.

### Exemplo de estrutura de projeto:

Projeto
	**Core**
		Projeto.**Domain** - não possui dependência
		Projeto.**Application** - depende do projeto: **Domain**
	**Infrastructure**
		Projeto.**Persistence** - depende do projeto: **Application**
	**Presentation**
		Projeto.**WebAPI** - depende dos projetos: **Application** e **Persistence**(apenas em exec)
	**Test**
		Projeto.**UnitTest**

