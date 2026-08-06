# Arquitetura AWS para Plataforma Farmacêutica

Estudo de arquitetura em nuvem desenvolvido no **Bootcamp Santander 2025 — AWS, da Digital Innovation One (DIO)**. O projeto propõe a modernização da infraestrutura de uma plataforma farmacêutica fictícia, a **Abstergo Industries**, utilizando serviços gerenciados da Amazon Web Services.

A solução foi organizada em três frentes: banco de dados, hospedagem da aplicação e armazenamento/distribuição de conteúdo estático.

> **Escopo:** proposta arquitetural educacional. O repositório documenta serviços e casos de uso, mas não contém uma aplicação implantada nem recursos provisionados em uma conta AWS.

## Problema de negócio

O cenário considera uma empresa que precisa:

- reduzir a dependência de infraestrutura física;
- centralizar dados de clientes, produtos e pedidos;
- simplificar a publicação e a manutenção da aplicação;
- responder a variações de demanda;
- armazenar imagens de produtos com eficiência;
- distribuir conteúdo estático com menor latência.

## Solução proposta

| Frente | Serviço AWS | Responsabilidade |
|---|---|---|
| Banco de dados | **Amazon RDS** | Hospedar uma base relacional MySQL ou PostgreSQL com gerenciamento, backups e opções de alta disponibilidade |
| Aplicação | **AWS Elastic Beanstalk** | Automatizar o provisionamento e o deploy da aplicação web |
| Objetos | **Amazon S3** | Armazenar imagens de produtos e outros arquivos estáticos |
| Distribuição | **Amazon CloudFront** | Entregar o conteúdo do S3 por meio de uma CDN |

## Arquitetura conceitual

```mermaid
flowchart LR
    U["Usuário"] --> CF["Amazon CloudFront"]
    CF --> S3["Amazon S3"]
    U --> EB["Elastic Beanstalk"]
    EB --> RDS["Amazon RDS"]
```

O fluxo separa conteúdo estático e operações da aplicação:

1. imagens e arquivos são solicitados ao CloudFront e obtidos no S3;
2. requisições de negócio chegam à aplicação hospedada pelo Elastic Beanstalk;
3. a aplicação consulta e atualiza os dados relacionais no Amazon RDS.

## Etapas do projeto

### 1. Banco de dados gerenciado

O Amazon RDS foi selecionado para centralizar dados de clientes, produtos e pedidos. A proposta considera a substituição de um servidor local por um serviço gerenciado, com recursos como backups automatizados e alternativas de alta disponibilidade.

### 2. Hospedagem da aplicação

O Elastic Beanstalk foi escolhido para abstrair parte do provisionamento da infraestrutura. O serviço permite publicar a aplicação e integrar componentes de capacidade, balanceamento e monitoramento, conforme a configuração adotada.

### 3. Armazenamento e distribuição

O Amazon S3 é responsável pelos objetos estáticos, enquanto o CloudFront funciona como camada de distribuição. Essa composição procura reduzir a carga sobre a aplicação e melhorar a entrega das imagens aos usuários.

## Benefícios esperados

- menor esforço operacional na administração de servidores e banco de dados;
- possibilidade de expansão da capacidade conforme a demanda;
- separação entre aplicação, persistência e arquivos estáticos;
- distribuição de conteúdo com menor latência;
- backups gerenciados para a base relacional;
- evolução gradual da arquitetura.

Os benefícios são expectativas da solução proposta e dependem de configuração, região, volume de uso, políticas de segurança e análise de custos.

## Decisões e cuidados técnicos

### Segurança

Uma implementação real deve incluir:

- princípio do menor privilégio com AWS IAM;
- banco RDS em sub-redes privadas;
- regras restritivas em security groups;
- criptografia em trânsito e em repouso;
- bloqueio do acesso público ao bucket S3;
- acesso do CloudFront ao S3 por mecanismo privado;
- gestão segura de credenciais e segredos.

### Disponibilidade e observabilidade

Para ambientes críticos, devem ser avaliados:

- implantação Multi-AZ do RDS;
- políticas de escalabilidade e balanceamento;
- métricas, logs e alarmes com Amazon CloudWatch;
- testes de restauração dos backups;
- definição de objetivos de disponibilidade e recuperação.

### Custos

A adoção de serviços gerenciados reduz tarefas operacionais, mas não garante economia automaticamente. A arquitetura deve ser estimada na AWS Pricing Calculator e acompanhada com orçamentos, alertas e análise de consumo.

## Documento principal

- [Relatório de Implementação de Serviços AWS](RELATÓRIO%20DE%20IMPLEMENTAÇÃO%20DE%20SERVIÇOS%20AWS) — descrição original das etapas e dos serviços selecionados.

## Estrutura atual

```text
.
├── README.md
└── RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS
```

## Competências demonstradas

- levantamento de necessidades de infraestrutura;
- associação entre requisitos e serviços AWS;
- desenho de arquitetura em camadas;
- seleção de banco de dados relacional gerenciado;
- hospedagem de aplicações em nuvem;
- armazenamento de objetos e distribuição via CDN;
- análise inicial de escalabilidade, disponibilidade, segurança e custos;
- documentação de uma proposta técnica.

## Limitações

Este repositório apresenta uma arquitetura conceitual. Ainda não estão disponíveis:

- código da aplicação;
- infraestrutura como código;
- scripts ou modelo do banco de dados;
- evidências de provisionamento e testes na AWS;
- estimativa detalhada de custos;
- diagrama exportado como imagem;
- documentação do Figma ou diretórios de anexos mencionados no relatório.

## Próximas melhorias

- criar o diagrama detalhado da arquitetura;
- desenvolver uma aplicação mínima para demonstrar o fluxo;
- modelar o banco de dados de produtos, clientes e pedidos;
- provisionar a infraestrutura com AWS CloudFormation ou Terraform;
- adicionar IAM, redes privadas e gerenciamento de segredos;
- configurar logs, métricas e alarmes no CloudWatch;
- elaborar uma estimativa de custos por ambiente;
- documentar implantação, testes e procedimento de remoção dos recursos.

## Autor

**Pablo Sena**

Portfólio de estudos em computação em nuvem, engenharia e análise de dados.

[GitHub](https://github.com/pablosena28)
