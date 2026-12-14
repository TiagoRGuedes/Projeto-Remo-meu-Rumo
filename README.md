# Instituto Remo Meu Rumo - Sistema de Presença

Sistema web de chamada e frequência feito para o **Instituto Remo Meu Rumo**, ONG que oferece aulas de remo a crianças e jovens. O sistema está em uso pela equipe do Instituto.

## Para quem foi feito

- **Professores**, que fazem a chamada das turmas pelo celular, na beira da água.
- **Coordenação**, que acompanha a frequência, cuida dos cadastros e gera os relatórios do Instituto.

## Como funciona, em linhas gerais

- Cada participante pertence a uma ou mais turmas, com dias e horários fixos.
- A cada aula, o professor marca quem esteve presente, quem faltou e quem avisou a falta.
- O sistema calcula a frequência mensal de cada participante e de cada turma e mostra quem precisa de contato.
- A coordenação consulta o histórico, acompanha entradas e saídas e exporta relatórios sem dados sensíveis.

## Privacidade

O sistema trata dados pessoais de crianças e adolescentes, inclusive dados de saúde. Ele foi construído para seguir a LGPD: o acesso exige login, cada perfil vê só o que precisa e as alterações ficam registradas.

Este repositório não contém dados reais de participantes, senhas nem chaves. Para relatar uma vulnerabilidade, veja [`SECURITY.md`](SECURITY.md).

## Tecnologias

- Java 25 e Spring Boot (web, segurança e acesso a dados)
- Thymeleaf, HTML, CSS e JavaScript
- Banco de dados H2
- Hospedagem no Azure App Service, com deploy pelo GitHub Actions

A identidade visual segue a marca oficial do Instituto; veja [`docs/IDENTIDADE_VISUAL.md`](docs/IDENTIDADE_VISUAL.md).

## Autores

Bruno Cappellette e Tiago Guedes, na disciplina IBM4024 - Projeto em Ciência de Dados II, IBMEC, 2026.2.
