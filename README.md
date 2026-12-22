# Padrões de projeto com Java: ByteBank

![ByteBank](docs/capa.jpg)

<p align="center">
  <a href="https://www.eovitu.com.br"><img src="docs/readme/portfolio.svg" height="44" alt="Portfólio"></a>
  <a href="https://www.linkedin.com/in/eovitu"><img src="docs/readme/linkedin.svg" height="44" alt="LinkedIn"></a>
</p>

Três padrões de projeto aplicados a uma conta bancária fictícia, em Java puro e sem bibliotecas.
O código deposita, saca, recusa operações inválidas e guarda um registro do que deu certo.

<p align="center">
  <img src="docs/readme/1.svg" width="270" alt="Strategy: cada operação é uma classe">
  <img src="docs/readme/2.svg" width="270" alt="Facade: um método só para usar a conta">
  <img src="docs/readme/3.svg" width="270" alt="Singleton: um único registro de operações">
</p>

## Padrões utilizados

| Padrão | Classes | Função |
| --- | --- | --- |
| Strategy | `OperacaoBancaria`, `Deposito`, `Saque` | Cada operação implementa o mesmo contrato e pode ser selecionada pela fachada. |
| Facade | `BancoFacade` | Oferece um único método para selecionar a estratégia, executar a operação e registrar o sucesso. |
| Singleton | `RegistroOperacoes` | Enum com uma única instância, compartilhada pelas fachadas no processo Java. |

`Conta` mantém as invariantes do saldo. A fachada aceita exatamente `DEPOSITO` e `SAQUE`. Uma nova estratégia exige implementação do contrato e inclusão no mapa de operações da fachada.

## Como executar

Requisito: JDK 21 ou superior, com `java` e `javac` no PATH.

No PowerShell, a partir da raiz do repositório:

```powershell
.\verificar.ps1
java -cp build br.com.bytebank.Aplicacao
```

O script compila, roda as 32 verificações e para com erro se alguma falhar.

<details>
<summary><b>Sem o script, no Windows, Linux ou macOS</b></summary>

Se a sua política local impedir scripts, use estes comandos:

```powershell
New-Item -ItemType Directory -Force build | Out-Null
$fontes = @(Get-ChildItem src -Recurse -Filter '*.java' | ForEach-Object FullName)
javac --release 21 -encoding UTF-8 -d build @fontes
java -cp build br.com.bytebank.Testes
java -cp build br.com.bytebank.Aplicacao
```

No Linux/macOS:

```sh
mkdir -p build
find src -name '*.java' > build/fontes.txt
javac --release 21 -encoding UTF-8 -d build @build/fontes.txt
java -cp build br.com.bytebank.Testes
java -cp build br.com.bytebank.Aplicacao
```

</details>

## Regras e exemplo

Saldo inicial deve ser não negativo. Valor deve ser positivo. Saques não podem exceder o saldo. Tipo desconhecido, argumentos nulos e valores inválidos geram `IllegalArgumentException`. Falhas de validação preservam o saldo e não geram registro de sucesso.

Dinheiro usa `BigDecimal` construído a partir de strings. O exemplo não arredonda valores nem impõe quantidade de casas decimais; isso mantém a precisão dos valores fornecidos.

Saída da demonstração:

```text
Deposito: 150.00
Saque: 120.00
Erro: Saldo insuficiente
Saldo preservado: 120.00
Operacoes registradas:
DEPOSITO 50.00 | saldo: 150.00
SAQUE 30.00 | saldo: 120.00
```

<details>
<summary><b>O que as 32 verificações cobrem</b></summary>

32 verificações automatizadas cobrem depósito, saque, saldo insuficiente, valores zero/negativos/nulos, saldo inicial inválido, precisão decimal, saque total, tipo inválido, falhas sem efeitos, Singleton e snapshot imutável do registro. Os testes usam verificações explícitas, portanto não dependem da opção `-ea` da JVM. O workflow executa compilação e testes a cada push e pull request.

</details>

<details>
<summary><b>Limitações</b></summary>

Aplicação de console, sem API REST ou Spring. A descrição da DIO permite um projeto em Java puro; esta entrega explora os três padrões apresentados nas aulas. Não é um sistema bancário de produção: não há autenticação, persistência, transações, auditoria durável ou proteção concorrente do saldo. O Singleton guarda dados somente durante a execução e o registro cresce em memória. Os exemplos não usam dados reais.

Projeto feito para o desafio "Explorando Padrões de Projetos na Prática com Java", da DIO.

## Autor

Victor Hugo Araujo: [LinkedIn](https://www.linkedin.com/in/eovitu) · [Portfólio](https://www.eovitu.com.br)

</details>
