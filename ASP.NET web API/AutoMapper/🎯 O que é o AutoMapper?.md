É uma biblioteca que **mapeia automaticamente** propriedades entre objetos com estruturas semelhantes, baseado em **convenções**. Ele resolve o problema de atribuições quando implementamos os nossos DTOs, o **boilerplate**.

# **A Importância do Mapeamento de Objetos**

Imagine que você precisa **copiar dados** de um objeto para outro:
```cs
// SEM AutoMapper (código boilerplate repetitivo)
var clienteEntity = new ClienteEntity
{
    Id = clienteDto.Id,
    Nome = clienteDto.Nome,
    Email = clienteDto.Email,
    DataNascimento = clienteDto.DataNascimento,
    Endereco = new EnderecoEntity
    {
        Rua = clienteDto.EnderecoRua,
        Numero = clienteDto.EnderecoNumero,
        Cidade = clienteDto.EnderecoCidade
    }
    // ... 20 propriedades depois
};
```

**Problemas:**
1. Código verboso e repetitivo
2. Propenso a erros (esquecer propriedades)
3. Difícil de manter
4. Não segue DRY (Don't Repeat Yourself)
## **Benefícios Principais**

#### 1. Produtividade Aumentada
```cs
// COM AutoMapper
var clienteEntity = _mapper.Map<ClienteEntity>(clienteDto);

// vs SEM AutoMapper (30 linhas de atribuições manuais)
```

#### 2. Manutenção Simplificada
```cs
// Se você adicionar uma propriedade:
public class ClienteDto
{
    // ... propriedades existentes
    public string Telefone { get; set; }  // ← Nova propriedade
}

// Com AutoMapper: funciona automaticamente se o nome bater
// Sem AutoMapper: precisa atualizar TODOS os mapeamentos manuais
```

#### 3. Código Mais Limpo
```cs
// Antes (sujo):
public ClienteEntity ConverterParaEntity(ClienteDto dto)
{
    return new ClienteEntity
    {
        Nome = dto.Nome,
        Email = dto.Email,
        // ... 20 linhas
    };
}

// Depois (limpo):
public ClienteEntity ConverterParaEntity(ClienteDto dto)
    => _mapper.Map<ClienteEntity>(dto);
```

