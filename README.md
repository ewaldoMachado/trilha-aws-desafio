# Relatório de Implementação de Serviços Cloud AWS
**Data:** 08/08/2025 

**Empresa:** Abstergo Industries

**Responsável:** Ewaldo Machado 

## Introdução
Em um mercado cada vez mais competitivo, a capacidade de responder com agilidade às demandas de farmácias e revendedores é um diferencial estratégico para a Abstergo Industries. Reconhecendo as limitações e os custos operacionais da sua infraestrutura local, a empresa embarca em uma jornada de transformação digital, migrando suas operações críticas para a nuvem da AWS. Este relatório detalha a estratégia adotada para construir uma arquitetura moderna, focada em resiliência, escalabilidade e otimização de custos. O objetivo transcende a simples substituição de servidores; trata-se de reinventar a forma como gerenciamos dados, respondemos a picos de demanda e automatizamos processos-chave, garantindo que a Abstergo Industries não apenas reduza suas despesas, mas também fortaleça sua capacidade de inovação e serviço no setor.

## Descrição Geral do Projeto
O projeto visa migrar a infraestrutura de TI da Abstergo Industries do ambiente local para a nuvem AWS, adotando práticas modernas de governança, elasticidade e alta disponibilidade. A iniciativa está estruturada em três etapas principais: 
- implantação de servidores virtuais com EC2 e Auto Scaling para garantir desempenho e escalabilidade automática; 
- utilização do Amazon RDS para bancos de dados relacionais e do Amazon S3 para armazenamento de objetos, otimizando custos e organização dos dados; 
- adoção do AWS Lambda para automação e análise inteligente de dados em arquitetura serverless.  

O objetivo central é reduzir custos operacionais, aumentar a eficiência e proporcionar maior agilidade e resiliência aos processos da empresa, promovendo uma transição segura e eficiente para a nuvem.

## Etapas de Implementação
#### **Etapa 1: AWS EC2 + AWS Auto Scaling**
#### Foco da Ferramenta 
Implemetar servidores virtuais com **EC2** à base da aplicação utilizando **Auto Scaling** para permitir que o número de instâncias EC2 cresça e diminua automaticamente conforme demanda do serviço.

#### Descrição de Caso de Uso
Uma plataforma de **e-commerce** que utiliza **instancias EC2** para hospedar sua aplicação web e serviços de backend. Durante campanhas promocionais como **Black Friday**, ou **Dia das Mães**, o tráfego aumenta significativamente. O **Auto Scaling** entra em ação para iniciar novas instâncias EC2 automaticamente, garantindo que o sistema continue performando sem quedas.

#### Como Reduz Custos 
Elimina provisionamento fixo e excessivo de servidores ociosos, garantindo pagamento apenas pelas instâncias realmente necessárias em cada momento. Pode ser otimizado com **instâncias spot** ou **reservadas** para cenários específicos, reduzindo ainda mais os custos.

#### Ganho Principal 
**Alta disponibilidade** e resposta imediata a variações de carga, sem intervenção manual.   
**Desempenho consistente** para o usuario final, mesmo em momentos de tráfego intenso.

#### **Etapa 2: Amazon RDS + Amazon S3**
#### Foco da Ferramenta
Utilizar o **Amazon RDS** para gerenciar bancos de dados relacionais com alta disponibilidade e escalabilidade, e o **Amazon S3** para armazenamento de objetos como arquivos de mídia, documentos e backups com camadas de custo (Standard, Infrequent Access, Glacier) e políticas de ciclo de vida.

#### Descrição de Caso de Uso 
Uma aplicação de e-commerce que utiliza dados transacionais (pedidos, usuários, produtos...) em um banco relacional **MySQL/PostgreeSQL** no **RDS**, enquanto imagens de produtos, vídeos promocionais e backups são armazenados no **Amazon S3**, movendo dados antigos automaticamente para camadas mais econômicas. Essa separação garante performance, organização e escalabilidade.

#### Como Reduz Custos 
**RDS** elimina a necessidade de gerenciar servidores de banco de dados, com cobrança baseada em instância e armazenamento.
**S3** oferece camadas de custo otimizadas (S3 IA e Glacier), com até 70% de economia ao migrar arquivos pouco acessados, eliminando gastos com armazenamento local.
Redução de custos operacionais com **automação de backups**, escalabilidade e manutenção mínima.

#### Ganho Principal
**Separação clara** entre dados estruturados (**RDS**) e não estruturados (**S3**), facilitando a gestão.  
**Alta disponibilidade** e **resiliência** com Multi-AZ e replicação.  
**Escalabilidade horizontal** para objetos e vertical para banco de dados, conforme demanda da aplicação.  
O **S3** oferece um armazenamento praticamente ilimitado, com suporte a objetos de até 5TB cada e escalabilidade para exabytes de dados sem necessidade de gestão de hardware.

#### **Etapa 3: AWS Lambda**
#### Foco da Ferramenta 
Execução de código em arquitetura serverless, disparado por eventos (API Gateway, S3, SNS ou EventBridge), focado em análise de dados de distribuição e demanda, usando AWS Lambda como motor de automação e inteligência.


#### Descrição de Caso de Uso 
A empresa farmacêutica recebe pedidos de diversas farmácias e empresas diariamente. Esses dados são armazenados em sistemas internos ou enviados via APIs. A análise desses pedidos é essencial para:
- Prever demanda por região e período.
- Otimizar o estoque nos centros de distribuição.
- Reduzir perdas por vencimento ou excesso de produtos.
- Identificar padrões de consumo por tipo de medicamento

#### Como Reduz Custos 
Cobrança por milissegundo de execução sob demanda e contagem de requisições, sem custo de instância reservada ou óciosa.  
Automatiza tarefas que antes exigiam intervenção.  Escala automaticamente sem custos de provisionamento.

#### Ganho Principal
Decisão mais rápida e precisa sobre distribuição de medicamentos, com menor custo operacional e maior agilidade na resposta ao mercado. Isso se traduz em:
- Menos produtos vencidos.
- Estoque mais enxuto e eficiente.
- Maior satisfação dos clientes finais (farmácias e empresas).
- Capacidade de reagir rapidamente a surtos, campanhas ou mudanças de demanda.  Isso deve-se ao desenvolvimento ágil de funcionalidades, sem precisar gerenciar servidores manualmente, e escalabilidade instantânea conforme demanda.

## Conclusão
Este relatório apresenta a aplicação das ferramentas de forma integrada. Com a combinação desses serviços, a **Abstergo Industries** alcançará um ambiente AWS otimizado, com governança de custos rigorosa que promovem economia direta nos gastos operacionais, e ganhos substanciais em agilidade, escalabilidade e resiliência para a empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.


