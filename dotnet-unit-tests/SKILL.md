---
name: dotnet-unit-tests
description: Cria testes unitários .NET com xUnit seguindo boas práticas. Usa MemberData com listas estáticas de object[] para múltiplos cenários, garante testes comparativos com input/output esperado, e comenta todas as etapas (Arrange, Act, Assert). Use quando o usuário pedir para criar ou revisar testes unitários em projetos .NET/C#.
argument-hint: "[classe ou método a ser testado]"
allowed-tools: Bash, Read, Write, Edit, Grep, Glob, Agent
---

# Criar testes unitários .NET

Gere testes unitários em C# usando **xUnit** seguindo rigorosamente as regras abaixo.

## Regras obrigatórias

### 1. Comentários de etapa (Arrange, Act, Assert)

Todo teste DEVE ter comentários delimitando as três etapas:

```csharp
[Fact]
public void MetodoX_QuandoCondicao_DeveResultado()
{
    // Arrange
    var sut = new MinhaClasse();

    // Act
    var resultado = sut.MetodoX(input);

    // Assert
    Assert.Equal(esperado, resultado);
}
```

### 2. Testes com múltiplos cenários — MemberData com lista estática de object[]

Quando houver **mais de um cenário de teste** para o mesmo método, NÃO use `[InlineData]` nem `[Theory]` com dados inline. Use **MemberData** apontando para uma propriedade ou método estático que retorna `IEnumerable<object[]>`:

```csharp
public static IEnumerable<object[]> DadosParaTesteDeCalculo()
{
    yield return new object[] { 1, 2, 3 };
    yield return new object[] { 0, 0, 0 };
    yield return new object[] { -1, 5, 4 };
}

[Theory]
[MemberData(nameof(DadosParaTesteDeCalculo))]
public void Calcular_ComDiversosInputs_DeveRetornarSomaCorreta(int a, int b, int esperado)
{
    // Arrange
    var sut = new Calculadora();

    // Act
    var resultado = sut.Somar(a, b);

    // Assert
    Assert.Equal(esperado, resultado);
}
```

**Regras do MemberData:**
- A fonte de dados DEVE ser `public static`
- Retornar `IEnumerable<object[]>`
- Usar `nameof()` na referência
- Nomear descritivamente (ex: `DadosParaValidacaoDeCpf`, `CenariosDeDesconto`)

### 3. Testes comparativos — sempre com input e output esperado

Testes que verificam transformações, cálculos ou mapeamentos DEVEM receber **pelo menos 2 argumentos**: o input e o output esperado.

```csharp
public static IEnumerable<object[]> DadosParaFormatacao()
{
    yield return new object[] { "joao", "Joao" };
    yield return new object[] { "MARIA", "Maria" };
    yield return new object[] { "", "" };
}

[Theory]
[MemberData(nameof(DadosParaFormatacao))]
public void FormatarNome_ComEntradaVariada_DeveCapitalizarCorretamente(string input, string esperado)
{
    // Arrange
    var sut = new FormatadorDeNome();

    // Act
    var resultado = sut.Formatar(input);

    // Assert
    Assert.Equal(esperado, resultado);
}
```

### 4. Nomenclatura de testes

Usar o padrão: `Metodo_Cenario_ComportamentoEsperado`

Exemplos:
- `Validar_CpfInvalido_DeveRetornarFalse`
- `Calcular_ValoresNegativos_DeveRetornarZero`
- `Converter_ObjetoValido_DeveMapearTodosCampos`

### 5. Mocks e dependências

- Usar **NSubstitute** ou **Moq** conforme já utilizado no projeto
- O SUT (System Under Test) deve ser nomeado como `sut`
- Mocks devem ser configurados na etapa **Arrange**

### 6. Estrutura do arquivo de teste

- Uma classe de teste por classe testada
- Nomear como `{ClasseTestada}Tests.cs`
- Agrupar testes por método usando `#region` apenas se houver muitos testes

## Passo a passo

1. **Identificar** a classe/método a ser testado — leia o código-fonte primeiro
2. **Verificar** o projeto de testes existente — encontre convenções já usadas (framework de mock, organização de pastas)
3. **Criar ou editar** o arquivo de teste seguindo todas as regras acima
4. **Compilar** o projeto para validar que compila sem erros: `dotnet build`
5. **Executar** os testes: `dotnet test --filter "FullyQualifiedName~NomeDaClasseTests"`
6. **Reportar** o resultado ao usuário
