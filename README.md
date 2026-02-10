RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS
Data: 10 de fevereiro de 2026

Empresa: Abstergo Industries

Responsável: Luan Do amparo pereira

Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Luan Do amparo pereira. O objetivo do projeto foi elencar 3 serviços AWS com a finalidade de realizar a diminuição de custos imediatos e otimização de recursos em nuvem.

Descrição do Projeto
O projeto focou na transição de recursos subutilizados para modelos de pagamento por uso e automação de escala. As etapas foram divididas da seguinte forma:

Etapa 1: Amazon EC2 Spot Instances
Foco da ferramenta: Redução de custos em instâncias de computação.

Descrição de caso de uso: Utilização de instâncias Spot para ambientes de desenvolvimento e testes, além de processamento de cargas de trabalho em lote (batch processing). Isso permite uma economia de até 90% em comparação aos preços de instâncias On-Demand, aproveitando a capacidade ociosa da AWS.

Etapa 2: AWS Lambda (Serverless)
Foco da ferramenta: Execução de código sem gerenciamento de servidores.

Descrição de caso de uso: Migração de microserviços de baixa frequência e tarefas agendadas (CRON jobs) para uma arquitetura Serverless. Com o Lambda, a Abstergo Industries paga apenas pelo tempo de execução do código (milisegundos), eliminando o custo fixo de manter servidores ligados 24/7 para tarefas esporádicas.

Etapa 3: Amazon S3 Intelligent-Tiering
Foco da ferramenta: Otimização automática de custos de armazenamento.

Descrição de caso de uso: Implementação desta classe de armazenamento para os dados de backup e arquivos de mídia. A ferramenta move automaticamente os dados entre duas camadas de acesso (frequente e infrequente) com base nos padrões de uso, sem impactar a performance e garantindo que arquivos raramente acessados custem menos.

Conclusão
A implementação das ferramentas na empresa Abstergo Industries tem como esperado uma redução significativa na fatura mensal de cloud e maior agilidade operacional. Ao adotar instâncias Spot, arquitetura Serverless e camadas de armazenamento inteligentes, a empresa aumenta sua eficiência e produtividade, garantindo que o orçamento de TI seja direcionado para inovação e não apenas manutenção de infraestrutura.
