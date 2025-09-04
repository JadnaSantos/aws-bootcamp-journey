## 🏗️ Introducão à AWS e conceitos básicos

1. [Infraestrutura global](#infraestrutura-global)
2. [Provisionando recursos da AWS](#provisionando-recursos-da-aws)
3. [Precificação dos serviços](#precificação-dos-serviços)
4. [IAM Identity Access Management](#iam-identity-access-management)
   - [Policies](#policies)
   - [Users](#users)
   - [Groups](#groups)
   - [Roles](#roles)
6. [Serviço de computação](#serviço-de-computação)
   - [EC2](#ec2)
     - [Tipos de instâncias](#tipos-de-instâncias)
   - [IP](#ip)
7. [Armazenamento](#armazenamento)
   - [EBS](#ebs)
     - [Tipos de discos do EBS](#tipos-de-discos-do-ebs)
     - [Snapshot](#snapshot)
   - [S3](#s3)
     - [Classes de armazenamento](#classes-de-armazenamento)
       - [S3-Standard](#s3-standard)
       - [Intelligent Tiering](#intelligent-tiering)
       - [Standard IA](#standard-ia)
       - [S3 Glacier Instant Retrieval](#s3-glacier-instant-retrieval)
       - [S3 Glacier Deep Archive](#s3-glacier-deep-archive)  



## Infraestrutura global

A infraestutura global da AWS é a mais segura, abrangente e confiável plataforma de nuvem. 

- Regions:
    - São áreas geográficas onde estão localizados os data centers;
    - Cada região é formada por vários datacenters. Então cada região é formada por zonas de disponibilidade independentes;
    - O nome da região é dado pela localização dessa região + id de identificação
      Se tiver mais de uma região na mesma localização, elas são diferenciadas por esse ID. Esse número de identificação diz qual é das regiões existentes naquela área.
      <img width="1043" height="453" alt="Captura de Tela 2025-09-04 às 15 57 11" src="https://github.com/user-attachments/assets/24b173ad-b1e5-41d7-b99b-5f6c8f0ddc2e" />
      
- Availability Zones (AZs): São **data centers** independentes fisicamente, mas conectados logicamente para garantir alta disponibilidade.
    - Servem para aumentar a disponibilidade dos serviços e servirem como backup de uma para outra;
    - Não são construidas muito perto, para evitar que um desatre impacte a disponibilidade;
    - Essas zonas são interligadas via fibra ótica de altíssima velocidade para reduzir a latência entre a comunicação entre elas

- Local Zones: Servidores, que são utilizados para alto desempenho de performance
    - Elas possuem menos recursos computacionais;
    - Podemos colocar cache de respostas mais retornadas pelo nosso servidor mais próximo dos nossos usuários;
    - Realizar a cópia em cache dos dados e deixá-los mais próximos dos clientes em todo o mundo utiliza o conceito de CDNs → CDN = Content Delivery Network
 
 - Wavelength: Serviços utilizados entre dispositivos dos usuários (mobile)
    - Todas as vezes que algum cliente tenta acessar algum serviço que está hospedado na AWS, ao invés de realizar a comunicação comum, será feito a comunicação direta que a AWS disponibilizou pras telecoms.
      
- Outspots: Serviço que executar a infraestrutura da AWS on presence (servidor fisico local)
    - Quando um empresa precisa de alta performance.
    - Informações confidenciais que precisam ser utilizadas na rede local

 ## Provisionando recursos da AWS
 Nós podemos fazer essa interação com a AWS de várias formas

- Através do AWS Management Console
- Através da CLI
- Através dos SDKs
- CloudFormation
- AWS Elastic Beanstalk
- varios outros

## Precificação dos serviços

- AWS princing calculator
  - Estima o custo estimado para uma aplicação
 
- AWS Cost Explorer
  - CostExplorer a visualização, e a gerencia dos custos e uso da AWS ao longo do tempo
 
- AWS Budget
  - Permite definir orçamentos personalizados para rastrear custos e usos de serviços da AWS

- AWS Cost Anomaly
  - Permite configurar alertas para quando houver alguma anomalia
 
## IAM Identity Access Management

- Serve para controlar os acessos a nossa AWS Account e aos serviços dentro dela
- Privilégios e permissões
- Gerenciamento de usuários
- Controle de autenticação MFA
- Gerenciar chaves de acesso via CLI ou SDK


### Policies

Objetos JSON que servem para configurar o permissionamento.


### Users

Conseguimos criar usuários dentro do IAM

- cada usuário tem um nome
- esse usuário pode acessar a AWS via console, API, CLI
- quando criamos um usuário ele vem por default com zero privilégios

### Groups

- Criados para organizar os usuários e seus privilégios. Útil para agrupar usuários com os mesmos privilégios exemplo:

- Developer → privilégio de criação de instâncias e leitura, porém não pode excluir

- Manager → tudo que o developer tem + privilégio para excluir instâncias

- Admin → pode criar novos usuários


### Roles

As roles não são aplicadas a usuários e sim A SERVIÇOS e APLICAÇÕES

- Servem para que a gente dê permissão para os serviços da AWS tenham acesso a outros serviços
- Roles são fornecidas a recursos e aplicações que não são usuários da conta mas que desejam fazer acesso
- serve para aplicações terceiras também


## ARN 
Identificador do recurso criados dentro da AWS

```bash
Estrutura: arn:partition:service:region:accountId

arn:aws:lambda:us-east-1:3232323:function:placeOrder
```
Partitions:
	- Governo americano: arn:aws-us-gov
	- China: arn:aws-cn
	- Regions: arn: aws


## Serviço de computação
Serviço da AWS que é usado para criação de servidores virtual

### EC2
permite usuários que provisionem e gerenciem máquinas virtuais na nuvem, 
conhecidas como "instâncias EC2". Essas instâncias podem ser configuradas com diferentes
recursos de CPU, memória, armazenamento e outros, atendendo a uma variedade de necessidades de computação.

### Tipos de instâncias
Para escolher a instância ideal, é necessário identificar os objetivos da sua aplicação. Como dito anteriormente, há três tipos principais de instâncias, as e uso geral, as de uso intensivo de memória e as de uso intensivo de processamento (CPU).

<img width="808" height="462" alt="Captura de Tela 2025-09-04 às 16 57 35" src="https://github.com/user-attachments/assets/abb6e1cd-af23-4a85-8f75-40a6cb0ddb2d" />

Algumas perguntas que te auxiliam a identificar sua aplicação:

- Qual é o sistema operacional que minha aplicação precisa?
- Quanta CPU, memória e armazenamento minha aplicação precisa?
- Qual é o tipo de workload (carga de trabalho / demanda) da minha aplicação?
- A minha aplicação precisa de recursos específicos como GPUs (Graphic Process Unit - Unidade de Processamento Gráfico)?
- Qual o meu orçamento?
- Qual a minha experiência com instâncias?

### IP
Cada instância recebe um endereço de IP público e privado quando criado

Esse IP público é alterado toda vez que a máquina for reiniciada

Mas podemos fazer uma configuração de ***elastic ip*** para manter esse endereçamento de IP fixo.


## Armazenamento

### EBS
EBS - Elastic Block Store é uma storage altamente confiável que pode ser anexado em qualquer instancia EC2,  com o EBS conseguimos ter capacidade de expansão de forma rápida.

Exemplo de uso:

- Armazenamento para banco de dado, como MySQL, PostgreSQL e Oracle.
- Armazenar dados para aplicativos web e logs de sistemas.

Eles são HDs SEPARADOS do instance store volumes e NÃO ESTÃO directly attach ao host onde está rodando sua instância

**O EBS DEVE ESTAR DENTRO DA MESMA AZ DO EC2**


### Tipos de discos do EBS

- **SSD**
 - Mais rápido e MUITO mais caro
 - Sistemas operacionais das instâncias costumam ficar em SSD

- HDD
    - Mais lento e mais barato
 
### Snapshot
“Tira uma foto” do disco atual e então conseguimos iniciar outro disco com as mesmas informações em outra zona

Eles também funcionam para **backup**


## S3
É um serviço de armazenamento de objetos (object storage)

**Amazon Simple Storage Service (SSS = S3)**

Não tem limite de espaço para armazenamento

Durabilidade = %99.999999999

Disponibilidade = %99.95 ~ %99.99

Toda vez que você muda um objeto, ele faz todo o re-upload do objeto do zero, alterando tudo.


### Classes de armazenamento

### S3 Standard
99.9999999% durability

**o mais caro de todos**

Serve para empresas que fazem o upload e download de arquivos com frequência

Baixa latência

Não PAGA POR DOWNLOAD DOS ARQUIVOS

Os arquivos são armazenados em no mínimo 3 instalações


### Intelligent Tiering

Essa classe reduz AUTOMATICAMENTE os custos de armazenamento de um objeto ao observar sua frequência de acesso.

**Ideal para dados com padrões de acesso desconhecidos, variáveis ou imprevisíveis.**

Então esse objeto começa na classe S3 Standard, se o S3 observar que esse objeto ficou muito tempo parado sem acesso, ele automaticamente move ele para classes inferiores de infrequent access.

Nível de custo 68% mais baixo

### Standard IA
Mesma coisa que o Standard IA, só que com a diferença que esse seu dado só estará replicado em uma zona, então se essa zona estiver indisponível você não conseguirá acessa-lo. Isso o torna mais barato

Latência de milissegundos

### S3 Glacier Instant Retrieval
Dados de arquivo de longa duração acessados uma ou duas vezes por trimestre porém que **exigem ACESSO RÁPIDO.**

Latência de milissegundos

Oferece a mesma performance de baixa latência e alta throughput das classes de armazenamento S3 Standard e S3 Standard-IA

### S3 Glacier Deep Archive

Dados de arquivo de longa duração acessados MENOS de UMA VEZ POR ANO com tempos de **RECUPERAÇÃO de HORAS**

Latência variando entre 12 a 48 horas
