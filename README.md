# Instituto Remo Meu Rumo - Sistema Administrativo

Sistema web acadêmico para a disciplina IBM4024 - Projeto em Ciência de Dados II - IBMEC 2026.2.

A interface utiliza a identidade oficial do Instituto Remo Meu Rumo e foi desenhada para a gestão de presença e frequência. A origem dos assets, a paleta e as regras visuais estão documentadas em [`docs/IDENTIDADE_VISUAL.md`](docs/IDENTIDADE_VISUAL.md).

Integrantes: Bruno Cappellette e Tiago Guedes.

## Requisitos

- Windows com Visual Studio Code.
- Java JDK 25 instalado e configurado no `PATH`.
- Internet na primeira execução do Maven Wrapper, pois ele baixa o Maven localmente.
- Maven instalado é opcional.

## Instalar Java

1. Baixe um JDK 25 de um fornecedor confiável, como Eclipse Temurin, Oracle JDK ou Microsoft Build of OpenJDK.
2. Instale o JDK.
3. Abra um novo terminal PowerShell.
4. Confirme:

```powershell
java -version
```

O resultado deve indicar Java 25.

## VS Code

Extensões recomendadas:

- Extension Pack for Java
- Spring Boot Extension Pack
- Maven for Java
- Thymeleaf

Abra esta pasta no VS Code e aguarde a indexação do Java.

## Executar

O sistema exige login. O usuário e a senha da conta principal (perfil Coordenação) vêm de variáveis de ambiente e nunca ficam no código; sem elas, o sistema não inicia.

No terminal PowerShell, dentro da pasta do projeto:

```powershell
$env:ADMIN_USUARIO="coordenacao"
$env:ADMIN_SENHA="escolha-uma-senha-forte"
.\mvnw.cmd spring-boot:run
```

Se o Maven estiver instalado:

```powershell
mvn spring-boot:run
```

Acesse:

```text
http://localhost:8080/
```

Para abrir o ambiente demonstrativo completo, com dados fictícios em um banco separado:

```powershell
.\mvnw.cmd spring-boot:run -Dspring-boot.run.profiles=demo
```

O perfil `demo` não apaga nem substitui o banco padrão. A carga é idempotente: só é criada quando o banco demonstrativo está vazio.

## Banco de dados

O banco H2 fica na pasta `dados/`, que não é versionada. O console web do H2 fica desligado (`spring.h2.console.enabled=false`) por segurança.

## Testes

```powershell
.\mvnw.cmd clean test
```

## Parar o servidor

No terminal onde a aplicação está rodando, pressione:

```text
Ctrl + C
```

## Erros comuns

- `java version "1.8"`: instale/configure o JDK 25.
- Porta 8080 ocupada: encerre a outra aplicação ou altere `server.port` em `src/main/resources/application.properties`.
- H2 bloqueado: feche outras execuções da aplicação e tente novamente.
- Maven não encontrado: use `.\mvnw.cmd`, que baixa Maven localmente.

## Funcionalidades

- Cadastro, edição, busca e ativação/desativação de participantes, com sexo, nascimento, escola e deficiência.
- Tela Início com a frequência do mês contra a meta, quem precisa de contato, chamadas pendentes e frequência por turma.
- Chamada pelo celular: abre na turma do horário atual, um toque por pessoa, um único Salvar e rascunho guardado no aparelho.
- Vocabulário da ONG na interface: Turma, Aula, Presente, Falta e Falta avisada.
- Turmas com grade (dias da semana e horário); escolha da turma já no cadastro do participante.
- Troca de turma, com a frequência do mês contada só no período em que a pessoa esteve em cada turma.
- Anexo de atestados e laudos (PDF ou foto), inclusive na chamada ao marcar falta avisada.
- "Aula não aconteceu" com motivo (feriado, greve, condições climáticas ou outro): ninguém recebe falta.
- Histórico com filtros rápidos (ingresso, saída, troca de turma, chamada, arquivo) e busca por data.
- Nome da deficiência ou condição no cadastro, tratado como dado sensível.
- Matrículas em uma ou mais turmas, com saída por motivo e retorno sem perder o histórico.
- Frequência mensal por participante e por turma, com meta de 60% e alerta acima de 3 faltas no mês.
- Exportação mensal em JSON para Power BI ou planilha, sem dados sensíveis.
- Busca global conectando participantes, atividades e encontros.
- Cadastro, edição, busca e ativação/desativação de atividades.
- Dashboards da Visão geral, participantes, atividades, encontros e frequência.
- Criação, edição, consulta, cancelamento e exclusão segura de encontros.
- Fluxo de formulário, revisão e confirmação final para todas as operações da interface.
- Token de uso único por operação para impedir gravação duplicada por clique ou reenvio.
- Registro de presença em lote com resumo ao vivo, conferência e confirmação antes de salvar.
- Correção e exclusão controlada de registros de presença.
- Histórico de presença com filtros.
- Histórico administrativo somente leitura, com filtros, comparação antes/depois e links aos registros relacionados.
- Exclusão definitiva apenas quando não existem dados relacionados; desativação ou cancelamento nos demais casos.
- Frequência automática.
- Relatórios com impressão e CSV.
- Ajuda para primeiros passos.
- Preferências de acessibilidade por sessão.
- API REST básica.

## Dados demonstrativos

O perfil `demo` cria, somente em um banco vazio, 36 participantes fictícios, 6 turmas com grade, matrículas, aulas semanais das últimas 9 semanas e presenças com diferentes faixas de frequência, incluindo pessoas com mais de 3 faltas no mês e saídas registradas. Use esses dados para apresentação e testes manuais; eles são claramente identificados como demonstração e não representam pessoas reais.

## Segurança

- Senhas e chaves nunca são versionadas: a conta principal vem das variáveis `ADMIN_USUARIO` e `ADMIN_SENHA`, e o deploy usa os segredos do repositório no GitHub. O arquivo `.env.example` lista as variáveis, sem valores.
- Todos os dados deste repositório (telas, testes e perfil `demo`) são fictícios. Não versione planilhas, bancos ou documentos com dados reais de participantes.
- Para relatar uma vulnerabilidade, veja [`SECURITY.md`](SECURITY.md).
