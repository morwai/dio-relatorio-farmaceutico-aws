# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 07/03/2026
Empresa: Abstergo Industries 
Responsável: Ilana Morgon

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Ilana Morgon. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1: 
- Amazon EC2 Auto Scaling
- Substituição de servidores físicos e otimização de recursos computacionais
- A Abstergo opera atualmente com servidores físicos que geram custos fixos elevados de aquisição, manutenção periódica e consumo energético, além de apresentarem capacidade computacional ociosa e crescente obsolescência. A migração para instâncias Amazon EC2 com Auto Scaling elimina esses custos fixos e garante que a empresa pague exclusivamente pelos recursos efetivamente utilizados. O Auto Scaling ajusta automaticamente a capacidade de acordo com a demanda, tornando a infraestrutura mais resiliente, segura e preparada para suportar o crescimento do negócio sem novos investimentos em hardware

Etapa 2: 
- Amazon S3 Intelligent-Tiering
- Armazenamento de dados históricos e backups em nuvem
- O acervo de arquivos históricos, documentos de conformidade regulatória e backups da empresa está hoje distribuído em estrutura de armazenamento físico, replicando os mesmos problemas de custo fixo e risco operacional observados na infraestrutura de servidores. A implementação do Amazon S3 Intelligent-Tiering transfere automaticamente os dados entre camadas de armazenamento com base nos padrões de acesso, sem necessidade de intervenção manual. Isso garante otimização contínua de custos sem sobrecarga operacional, com alta durabilidade e disponibilidade, especialmente relevante para dados sensíveis do setor farmacêutico.
  
Etapa 3: 
- Amazon Aurora
- Armazenamento e gerenciamento de dados relacionais
- A base de dados relacional da empresa sustenta processos críticos de gestão, rastreabilidade de produtos e conformidade regulatória. Sua migração para o Amazon Aurora proporciona alto desempenho, alta disponibilidade com replicação automática e modelo de cobrança por uso, eliminando os custos e riscos associados à gestão de banco de dados em servidores locais. O Amazon Aurora oferece compatibilidade com MySQL e PostgreSQL, facilitando a migração sem reescrita de aplicações, e disponibiliza mecanismos nativos de backup, recuperação e escalabilidade, fundamentais para operações ininterruptas no ambiente farmacêutico.

## Conclusão
A implementação de ferramentas na empresa Abstergo Industries tem como esperado a redução significativa de custos operacionais com infraestrutura física, maior escalabilidade e disponibilidade dos sistemas, e o fortalecimento da posição da empresa como revendedora de soluções em nuvem para o setor farmacêutico, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

## Anexos
- Manual de configuração do Amazon EC2 Auto Scaling
- Política de ciclo de vida do Amazon S3 Intelligent-Tiering
- Plano de migração do banco de dados para Amazon Aurora  
- Planilha de projeção de redução de custos (12 meses)
- Relatório de avaliação de riscos e plano de contingência


Assinatura do Responsável pelo Projeto:

Ilana Morgon