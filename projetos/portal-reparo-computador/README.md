# Portal de Reparo de Computadores

Projeto de treino: pedido de reparo de equipamentos, do portal ao encerramento, construído em sprints. Status: em desenvolvimento.

## O problema

Pedidos de reparo chegavam por e-mail, mensagem ou planilha, sem rastreio nem padrão.

## A solução

```text
Usuário abre o pedido no portal (endereço preenchido pelo CEP)
  ↓
Flow Designer pede a aprovação do gestor
  ├── Aprovado → cria a tarefa para a TI → reparo → usuário é avisado
  └── Rejeitado → pedido encerrado → usuário é avisado
```

## O que já está pronto

- Item de catálogo com UI Policies
- Endereço pelo CEP de duas formas: GlideAjax com Script Include consumindo a API ViaCEP, e uma Action reutilizável no IntegrationHub
- Aprovação do gestor no Flow Designer, com tarefa para a equipe de TI
- Notificações ao usuário em cada etapa

Próximos passos: Import Sets para a carga de ativos e um Workspace para a equipe.

## Onde está

- [scripts/](scripts/): o Script Include foi recuperado de prints do código original; o Client Script é uma implementação de referência, porque o original não entrou no update set
- [update-sets/](update-sets/): o update set da integração de CEP pelo IntegrationHub (PRC-03B); os das outras sprints foram exportados vazios, como explica a [arquitetura](docs/arquitetura.md)
- [docs/arquitetura.md](docs/arquitetura.md): decisões técnicas
