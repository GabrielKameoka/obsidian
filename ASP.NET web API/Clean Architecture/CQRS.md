**CQRS** (Command Query Responsibility Segregation) é um padrão que **separa as operações de LEITURA das operações de ESCRITA**. Entra na **Camada de Aplicação** na [[Onion Architecture]]

### **👎 SEM CQRS: A mesma pessoa faz tudo**
Um bibliotecário que:
- Cataloga novos livros (escreve)
- Atualiza registros (escreve)  
- Busca livros para leitores (lê)
- Faz relatórios (lê)

### **👍 COM CQRS: Pessoas especializadas**
ESCRITA: Bibliotecário de cadastro
- Só cataloga livros
- Só atualiza registros

LEITURA: Atendente de balcão  
- Só busca livros para leitores
- Só faz consultas rápidas

## **Impactos Positivos do CQRS:**

**Performance**: Como leitura e escrita são separadas, você pode otimizar cada uma independentemente. As consultas ficam mais rápidas porque são especializadas.

**Escalabilidade**: Dá para escalar leitura e escrita separadamente. Se seu sistema tem muito mais leituras que escritas, pode colocar mais recursos só no lado da leitura.

**Manutenibilidade**: Times diferentes podem cuidar de leitura e escrita. Quem mexe em relatórios não interfere em regras de negócio complexas.

**Flexibilidade**: Pode mudar como os dados são lidos sem afetar como são escritos. É mais fácil evoluir o sistema.

## **Impactos Negativos do CQRS:**

**Complexidade**: O sistema fica mais complexo. Em vez de um repositório fazendo tudo, você tem commands, queries, handlers... é mais conceito para entender.

**Consistência eventual**: Os dados de leitura podem ficar desatualizados por alguns segundos após uma escrita, pois podem vir de bancos ou caches diferentes.

**Duplicação**: Muitas vezes você acaba duplicando modelos - um para escrita e outro para leitura.

**Overhead**: Desenvolver uma feature nova exige criar vários arquivos em vez de apenas adicionar um método.

## **Quando usar CQRS:**

### **USE quando:**

- Sistema tem muito mais leituras que escritas
- Consultas complexas com muitos joins
- Necessidade de diferentes visões dos dados
- Performance crítica em leituras

### **EVITE quando:**

- CRUD simples
- Aplicação pequena
- Time iniciante