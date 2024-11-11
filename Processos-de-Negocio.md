# Processos de Negócio

Esta seção descreve os principais processos de negócio do PSC.

## Processo de Solicitação de Serviço

```mermaid
graph LR
A[Motorista busca prestadores] --> B{Prestador encontrado?};
B -- Sim --> C[Motorista seleciona um prestador];
C --> D[Motorista visualiza detalhes do prestador];
D --> E[Motorista solicita o serviço];
E --> F[Sistema envia solicitação ao prestador];
F --> G{Prestador aceita?};
G -- Sim --> H[Prestador inicia o serviço];
H --> I[Prestador conclui o serviço];
I --> J[Motorista avalia o prestador];
G -- Não --> K[Solicitação recusada];
B -- Não --> L[Sistema exibe mensagem "Nenhum prestador encontrado"];
```

Motorista busca prestadores: O motorista utiliza os filtros de busca para encontrar prestadores.

Prestador encontrado?: O sistema verifica se existem prestadores que atendem aos critérios de busca.

Motorista seleciona um prestador: O motorista escolhe um prestador da lista de resultados.

Motorista visualiza detalhes do prestador: O motorista visualiza as informações detalhadas do prestador.

Motorista solicita o serviço: O motorista envia a solicitação de serviço.

Sistema envia solicitação ao prestador: O sistema notifica o prestador sobre a nova solicitação.

Prestador aceita?: O prestador decide se aceita ou recusa a solicitação.

Prestador inicia o serviço: O prestador inicia o atendimento.

Prestador conclui o serviço: O prestador finaliza o atendimento.

Motorista avalia o prestador: O motorista avalia o serviço prestado.

Solicitação recusada: O prestador recusa a solicitação, informando o motivo (opcional).

Sistema exibe mensagem "Nenhum prestador encontrado": O sistema informa ao motorista que não foram encontrados prestadores que atendam aos critérios.