**POO é programar criando "objetos" que combinam dados e comportamentos, assim como objetos do mundo real.**

Imagine que em uma escola tem 100 alunos:
```cs
string[] nomes = new string[100]
decimal[] notas = new decimal[100]

public bool FoiAprovado()
{
	if(notas < 6)
		return false
	else
		return true
}
```
**Problemas:** Dados espalhados, fácil de errar índices.

```cs
public class Aluno
{
	public string Nome { get; set; }
	public decimal Nota { get; set; }

	public bool FoiAprovado()
	{
		if(nota < 6)
			return false
		else
			return true
	}
}
```
Esta abordagem oferece organização