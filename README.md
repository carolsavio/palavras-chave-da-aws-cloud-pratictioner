# Estudos de Palavras-Chave AWS Cloud Pratictioner

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow?style=for-the-badge)

Consolidei em um **guia estratégico de palavras-chave** dos serviços AWS para a Certificação Cloud Praticioner. 
Este material foi desenhado para acelerar seu raciocínio e ajudar você a identificar as respostas certas com mais agilidade durante a prova.

---
<details open>
<summary>Serviços de Computação</summary>

| **Serviço**               | **Palavras chaves**                                            |
|---------------------------|----------------------------------------------------------------|
| **AWS Lambda**            | "Gatilhos" de mudança,  Função, Serveless                      |
| **Amazon EC2**            | Auto Scaling, Escalavel, IaaS, Paga pelo uso                   |
| **AWS Elastic Beanstalk** | Ambiente gerenciavel, Escalabilidade automatica, Monitoramento |
| **Amazon Lightsail**      | Aplicações simples, Baixo custo, Preço mensal Previsivel, VPS  |
| **AWS Batch**             | Agendamento de jobs, Grandes volumes, Processamento em lote    |
| **AWS Fargate**           | Containers, ECS, Tarefasa conteinerizadas, serverless          |
| **AWS Outposts**          | Baixa-latencia local, Datacenter local, Híbrido, On-Premisses  |                                            
</details>
<details open>
<summary>Compra e Precificação</summary>
  
| **Serviço**               | **Palavras chaves**                                                                                     |
|---------------------------|---------------------------------------------------------------------------------------------------------|
| **On-Demand**             | Cargas imprevisíveis, Flexibilidade, Pague pelo uso, Sem compromisso, Sem contratos longos, sem upfront |
| **Instancias Reservadas** | Compromisso de 1 a 3 anos, Estável                                                                      |
| **Instancias Spot**       | Interrompivel, batch, flexivel, mais barato de todos, tolerante a falhas                                |
| **Savings Plans**         | Compromisso de 1 a 3 anos, Economico, Flexível, desconto                                                |
| **Hosts Dedicados**       | Host físico, Licenciamento                                                                              |
| **Instancias Dedicadas**  | hardware dedicado                                                                                       |
</details>

<details open>
<summary>Analytics</summary>

| **Serviço**                   | **Palavras chaves**                                                   |
|-------------------------------|-----------------------------------------------------------------------|
| **Amazon Athena**             | Consulta SQL, Dados do S3, Serverless                                 |
| **Amazon Glue**               | ETL, Extrair, Integração de dados, Preparação de dados, Transformar   |
| **Amazon Kinesis**            | Coletar, Processar dados em tempo real, Streaming                     |
| **Amazon Redshift**           | Data Warehouse, Grandes volumes                                       |
| **Amazon OpenSearch Service** | Analise de logs, Observabilidade, Pesquisa/Indexação                  |
| **Amazon SageMaker AI**       | Machine Learning, Processar dados em tempo real, Treinar              |
| **Amazon Rekognition**        | Analise de imagens e vídeos, Integração de dados, Visão Computacional |
| **Amazon Textract**           | Documentos, Extração d e texto, OCR Inteligente                       |
| **Amazon Transcribe**         | Speech-to-text, Transcrição de texto                                  |
| **Amazon  Translate**         |                                                                       |
| **Amazon Comprehend**         | Analise de texto, Detectar sentimentos, NLP                           |
| **Amazon Lex**                | Alexa, Bot, Chatbot, Interface conversacional                         |
| **Amazon Polly**              | Text-to-speech, Texto para a fala                                     |
| **Amazon Kendra**             | Busca inteligente e mpresarial, Corporativa, enterprise               |
| **Amazon QuickSight**         | BI, Dashboards, Observabilidade, Visualização de d ados               |

</details>

<details open>
<summary>Armazenamento</summary>

| **Serviço**                          | **Palavras chaves**                                                                                                            |
|--------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| **Amazon S3**                        | 99999999999 % de durabilidade, Armazenamento de Objetos, alta durabilidade, backups, bucket, estaticos, varios tipos de mídias |
| **Amazon S3 Glacier**                | Arquivamento, backup a longo prazo, baixo custo                                                                                |
| **Amazon EBS**                       | Amexado ao EC2, Armazenamento em bloco, Baixa latência, volume                                                                 |
| **Amazon Elastic File System (EFS)** | Elastico, Linux, Múltiplas instâncias, NFS, Sistema de arquivos                                                                |
| **Amazon FSx**                       | Arquivos especializados, Windows                                                                                               |
| **AWS Backup**                       | automatização, backups, conformidade                                                                                           |
| **AWS Storage Gateway**              | Armazenamento Híbrido, On-Premisses                                                                                            |
| **AWS Elastic Disarter Recovery**    | Recuperação de desastres, replicação contínua                                                                                  |

</details>

<details open>
<summary>Banco de Dados</summary>

| **Serviço**            | **Palavras chaves**                                                                             |
|------------------------|-------------------------------------------------------------------------------------------------|
| **Amazon RDS**         | Gerenciado, Multi-AZ, Relacional, SQL                                                           |
| **Amazon Aurora**      | Relacional, SQL, alto desempenho, disponibilidade alta                                          |
| **Amazon DynamoDB**    | NoSQL, alta performance, key-value, latencia de milissegundos, serveless, totalmente gerenciado |
| **Amazon ElastiCache** | Cache em memória, Diminuir latência, Melhorar desempenho, Microssegundos                        |
| **Amazon DocumentDB**  | Banmco de documentos, JSON, MongoDB                                                             |
| **Amazon Neptune**     | Bilhões de relacionamentos, Grafos, Otimizado, Redes sociais, totalmente gerenciado             |

</details>

<details open>
<summary>Conteineres</summary>

| **Serviço**    | **Palavras chaves**                                                                                |
|----------------|----------------------------------------------------------------------------------------------------|
| **Amazon ECS** | Armazenar, confiavel, disponibilizar imagens de containers, escalavel, gerenciar, registro, seguro |
| **Amazon EKS** | Kubernets gerenciados, kubernets, open source                                                      |
| **Amazon ECR** | AWS native, Orquestração de containers, deploy, serviço gerenciado                                 |

</details>

<details open>
<summary>Custo e Suporte</summary>

| **Serviço**                          | **Palavras chaves**                                                                        |
|--------------------------------------|--------------------------------------------------------------------------------------------|
| **AWS Cost  Explorer**               | Analisar uso, Forecast, Prever, Visualizar custos                                          |
| **AWS Budgets**                      | ALertas, Limites de uso, Metricas RI, Orçamento                                            |
| **AWS Cost and Usage Reports (CUR)** | Linha a linha, Relatório detalhado, S3, Uso e cobrança, hora/dia/mês                       |
| **AWS Marketplace**                  | Catálogo digital, comprar e implantar, curadoria para software, dados, serviços, terceiros |
| **AWS Support**                      | Orientação, Planos de suporte, Suporte tecnico                                             |

</details>

<details open>
<summary>Integração e Mesageria</summary>



</details>

<details open>
<summary>Migração</summary>

| **Serviço**                           | **Palavras chaves**                                                                             |
|---------------------------------------|-------------------------------------------------------------------------------------------------|
| **AWS DMS**                           | Baixa indisponibilidade, Migração de  banco de dados, NoSQL, Relacional, Replicação             |
| **AWS Application Migration Service** | Altamente automatizada, Aplicações, Migração de servidores                                      |
| **AWS Migration Hub**                 | Lugar único, Planejar migrações, rastreamento                                                   |
| **AWS Snow Family**                   | Baixa indisponibilidade, Grandes volumes de dados, TB, Transferencia offline, Transporte físico |
| **AWS SCT**                           | Conversão Schema                                                                                |
| **AWS Application Discovery Service** | Coleta de dados, Descoberta, Inventário On-Premises                                             |

</details>

<details open>
<summary>Monitoramento e Governança</summary>

| **Serviço**                   | **Palavras chaves**                                                                                                             | ****                                                                                                                      | ****                                                            |
|-------------------------------|---------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| **Amazon CloudWatch**         | ECR, Monitorar Instâncias, Utilização de CPU e Rede                                                                             |                                                                                                                           |                                                                 |
| **AWS CloudTrail**            | Auditoria, Histórico de atividades, Quem fez o quê, Registro de chamada API                                                     |                                                                                                                           |                                                                 |
| **AWS CloudFormation**        | provisionar e gerenciar recursos da AWS de forma automatizada e repetível por meio de arquivos de texto em formato JSON ou YAML | funcionando como uma ""planta arquitetônica"" para criar e atualizar pilhas (stacks) de recursos de maneira coordenada."  | Automação de recursos, Infraestrutura como código, padronização |
| **AWS Organizations**         | Controle de serviço (SCPs), Controle eficaz de despesas, Fatura consolidada                                                     |                                                                                                                           |                                                                 |
| **AWS Trusted Advisor**       | Dicas, Recomendações, Verificações básicas (core checks) para todos os usuários                                                 |                                                                                                                           |                                                                 |
| **AWS Config**                | Auditar, Compliance, Inventário, Recursos                                                                                       |                                                                                                                           |                                                                 |
| **AWS Control Tower**         | utilizando as melhores práticas para criar uma ""Landing Zone"" automatizada                                                    | aplicar regras de governança (guardrails) e gerenciar centralizadamente o acesso e a conformidade em toda a organização." | Ambiente seguro, Organizations, multi-conta                     |
| **AWS System Manager**        | Operações centralizadas, Patching, automação, gestão de servidores                                                              |                                                                                                                           |                                                                 |
| **AWS Health Dashboard**      | Avsos operacionais, Eventos de saúde, Interrupções                                                                              |                                                                                                                           |                                                                 |
| **AWS Auto Scaling**          | Ajuste de capacidade, Demanda variável, Escalabilidade automatica, custo otimizado, elasticidade                                |                                                                                                                           |                                                                 |
| **AWS Well-Architected Tool** | Excelência operacional, Pilares, Recuperação de falhas                                                                          |                                                                                                                           |                                                                 |
| **Services Quotas**           | Capacidade Maxima, Govevrnança Operacional, Limite de serviço, Quota                                                            |                                                                                                                           |                                                                 |
| **AWS Management Console**    | Console grafico, Interface web, Painel Aws                                                                                      |                                                                                                                           |                                                                 |

</details>

<details open>
<summary>Redes</summary>



</details>

<details open>
<summary>Segurança</summary>



</details>

<details open>
<summary>Outros</summary>

| **Serviço**        | **Palavras chaves**                                                                    |
|--------------------|----------------------------------------------------------------------------------------|
| **AWS CodeCommit** | Segurança, Versionamento                                                               |
| **AWS CodeBuild**  | Artefatos, Compila Código-Fonte, Implantação, Testes de unidade, Totalmente gerenciado |
| **AWS X-Ray**      | Rastreamento                                                                           |

</details>

---
### Box de explicações extras - O que são alguns termos frequentes?
#### Além das palavras-chave, existem termos frequentemente usados nos principais serviços da AWS.

**On-Premisses:** On-premises na AWS refere-se à infraestrutura de TI local da sua empresa (servidores físicos, data center próprio) conectada ou gerenciada pela nuvem da Amazon Web Services.

**Serverless:** Serverless da AWS é um modelo em que você roda aplicações sem precisar criar, configurar ou administrar servidores manualmente. Ou seja, sem gerenciar servidor.

**Stateful:** É algo que mantém estado entre uma interação e outra. Ou seja, ele “lembra” oque você já fez.

**Stateless:** cada requisição é tratada como nova, sem memória embutida da anterior.

**Elasticidade na Nuvem:** elasticidade na nuvem é a capacidade de aumentar e diminuir recursos sob demanda / Facilidade com que os recursos podem ser criados.

**Versionamento de objetos:** Previne sobrescrita e exclusão acidentais.

**Hypervisor:** É a camada de virtualização que permite executar várias máquinas virtuais isoladas no mesmo servidor físico. Hoje, o principal é o Nitro Hypervisor. Ou seja → Responsabilidade da AWS

**Localização de bordas:** Conteúdo próximo aos usuários / Cache para reduzir trafego.

**Failover:** É a troca automática de um recurso principal que falhou por outro recurso de backup.

**Firmware:** é um software de baixo nível gravado em hardware, que controla o funcionamento básico de um dispositivo.

**Responsabilidade compartilhada cliente e AWS:**

  **Aws →** Infraestrutura global, hardware, software base, rede e data centers.

  **Cliente →** segurança na nuvem, dados, IAM/permissões, SO, configurações, criptografia e apps/workloads.

**VPC Peering:** conexão privada direta entre 2 VPCs via rede da AWS, sem passar pela internet, VPN ou Transit Gateway.

**PCI DSS na AWS:** padrão de segurança para dados de cartão; a AWS possui serviços em escopo PCI e disponibiliza evidências/compliance reports no AWS Artifact. [responsabilidade compartilhada, AWS protege a infraestrutura, cliente protege dados/configurações/acessos, escopo PCI do ambiente. ]

**Data Lake:** repositório central que armazena grandes volumes de dados estruturados, semiestruturados e não estruturados em formato bruto.

**Clientes do Enterprise Support recebem:** Acesso a um Gerente Técnico de Conta (Technical Account Manager) - Também pode aparecer como TAM

**Tags de alocação de custos:** Uma empresa pode usar para determinar qual unidade de negócio está usando recursos específicos da AWS.

**Kits de desenvolvimento de software (SDKs) da AWS:** bibliotecas para linguagens como Python, Java, JavaScript, .NET, Go, PHP, Ruby, C++ que facilitam acessar serviços AWS via APIs no código.

**Alterar o plano de Suporte é nivel root!**

**Compliance:** É um conjunto de práticas, certificações e ferramentas que garantem que a infraestrutura e os dados na nuvem.

**Criptografia em repouso:** É a criptografia aplicada aos dados armazenados. (S3, EBS. RDS, backups…)

**Criptografia em trânsito:** É a criptografia aplicada aos dados enquanto eles estão sendo transmitidos entre um ponto e outro. ((TTL/SSL, HTTPS, VPNs…)

**Autenticação não é a mesma coisa que autorização.**

**CapEx:** Capital Expenditure = despesa de capital. É o gasto para comprar, ampliar ou melhorar um ativo de longo prazo.

**OpEx:** Operational Expenditure = despesa operacional. É o gasto para operar o negócio no dia a dia.

**Nuvem híbrida:** Modelo que combina ambiente local com recursos na nuvem. É usado quando parte do sistema fica local e parte vai para a AWS.

**Serviço gerenciado:** Serviço em que a AWS cuida de boa parte da operação e manutenção. Você administra menos infraestrutura.

**Boletins de Segurança da AWS:** MAIS EFICAZ para se manter atualizado sobre os anúncios de segurança da AWS.

**Acoplamento Fraco:** É uma prática de arquitetura Well-Archicterd Framework que reduz a dependência entre componentes, permitindo que sistemas funcionem de forma independente, aumentando a resiliência e a escalabilidade.
