Uma **dependência** é qualquer classe, serviço, componente ou recurso que sua classe **precisa para funcionar corretamente**.

```cs
// CLASSE PRINCIPAL: CarrinhoDeCompras
// DEPENDÊNCIAS: Tudo que CarrinhoDeCompras PRECISA para funcionar

public class CarrinhoDeCompras {
    // DEPENDÊNCIA 1: Acesso a dados
    private BancoDeDados _banco;
    
    // DEPENDÊNCIA 2: Cálculos complexos
    private CalculadoraDeImpostos _calculadora;
    
    // DEPENDÊNCIA 3: Comunicação externa
    private ServicoDeEmail _email;
    
    // DEPENDÊNCIA 4: Configuração
    private ConfiguracaoApp _config;
    
    // SEM essas 4 coisas, CarrinhoDeCompras NÃO FUNCIONA
    // São suas DEPENDÊNCIAS
}
```

# Tipos de Dependências:

### **1. Dependências de Infraestrutura**
```cs
// Acesso a recursos externos
public class RelatorioService {
    private SqlServerDatabase _db;        // Banco de dados
    private FileSystem _fileSystem;       // Sistema de arquivos
    private SmtpClient _emailClient;      // Cliente de email
    private HttpClient _apiClient;        // Cliente HTTP
    // SEM esses, não funciona
}
```

### **2. Dependências de Domínio/Negócio**
```cs
// Regras de negócio
public class ProcessadorDePedidos {
    private ValidadorDePedido _validador;     // Valida regras
    private CalculadorDeFrete _frete;         // Calcula custos
    private GeradorDeNotaFiscal _notaFiscal;  // Gera documentos
    // Implementam lógica de negócio
}
```

