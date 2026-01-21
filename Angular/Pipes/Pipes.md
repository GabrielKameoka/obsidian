Os **pipes** no Angular são recursos que transformam dados diretamente nos templates. Eles permitem formatar ou modificar valores antes de exibi-los na interface do usuário, sem alterar os dados originais no componente.

### O que são Pipes?
Pipes são funções simples que aceitam um valor de entrada e retornam um valor transformado. Eles são usados principalmente para formatação de dados no template HTML.
### Exemplos Comuns de Uso:

- Formatar datas: `{{ dataNascimento | date:'dd/MM/yyyy' }}`
- Converter para maiúsculas: `{{ nome | uppercase }}`
- Formatar moeda: `{{ preco | currency:'BRL' }}`
- Arredondar números: `{{ valor | number:'1.2-2' }}`
- Converter valores vazios: `{{ valor | dash-if-amp }}`