# projeto-final-EngenhariaDeRequisitos
# SmartClinic

Protótipo de um sistema de gestão de consultórios médicos, desenvolvido como Trabalho de Conclusão da Disciplina de Engenharia de Requisitos (Engenharia de Software, CEUB, 2026).

> Projeto acadêmico. Todos os dados são fictícios. Não use informações de pacientes reais.

## Funcionalidades

| Funcionalidade | Secretária | Médico |
| --- | :---: | :---: |
| Painel com resumo do consultório | ✅ | ✅ |
| Agendamento de consultas | ✅ | ✅ |
| Autorização de encaixe | | ✅ |
| Cadastro e busca de pacientes | ✅ | |
| Receita e atestado de demonstração | | ✅ |
| Busca em uma amostra da CID-10 | | ✅ |
| Faturamento por convênio e período | ✅ | ✅ |

Regras demonstradas:

- cada consulta dura 30 minutos, sem sobreposição para o mesmo médico, salvo encaixe;
- somente consultas realizadas entram no faturamento;
- o CID só entra no atestado com autorização do paciente;
- não é permitido cadastrar CPF repetido.

## Tecnologias

HTML, CSS e JavaScript, em um único arquivo (`index.html`), sem dependências.

## Como executar

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` no navegador.
3. Escolha o perfil **Secretária** ou **Médico**.

Os dados ficam salvos no próprio navegador. **Restaurar exemplo** volta aos dados iniciais, e **Apagar tudo** remove pacientes e consultas.

## Engenharia de Requisitos

O trabalho escrito reúne:

- 11 requisitos funcionais, 8 não funcionais e 7 regras de negócio;
- priorização MoSCoW;
- diagramas UML de casos de uso, classes, atividades, sequência e pacotes;
- especificação com estrutura baseada na IEEE 830;
- matriz de rastreabilidade e controle de versões.

As entrevistas, o brainstorming e a validação foram **simulados**, para fins didáticos.

## Limitações

- Login simulado, sem senha ou proteção de dados.
- Sem servidor ou banco de dados.
- Sem geração de PDF e sem consulta à CBHPM.
- Sem cadastro de médicos, secretárias ou convênios.
- Documentos gerados não têm validade.