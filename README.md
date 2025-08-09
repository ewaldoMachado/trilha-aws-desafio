# Relatório de Implementação de Serviços Cloud AWS
**Data:** 08/08/2025 

**Empresa:** Abstergo Industries

**Responsável:** Ewaldo Machado 

## Introdução
Este relatório, realizado por Ewaldo Machado, apresenta o processo de migração da infraestrutura on-premises da Abstergo Industries para a nuvem AWS, implantando práticas e serviços que garantam governança de custos, elasticidade e alta disponibilidade. Através de análise detalhada do consumo atual e da aplicação de ferramentas-chave da AWS, buscamos reduzir despesas operacionais, otimizar recursos e oferecer maior agilidade para atender farmácias e revendedores com custo controlado. A migração envolverá avaliação de workloads, escolha de regiões e zonas de disponibilidade para garantir alta resiliência e a adoção de um modelo híbrido durante a fase de transição, até que todas as cargas estejam estabilizadas em nuvem.

## Descrição Geral do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas e tem como objetivo transferir aplicações web, bancos de dados e rotinas de processamento para a AWS, adotando boas práticas de arquitetura de referência (Well-Architected Framework). As etapas principais incluem:

- Inventário e análise de dependências das aplicações locais
- Prova de conceito em ambiente de desenvolvimento na AWS
- Migração faseada dos servidores e dados
- Ajuste fino de performance, segurança e custos

## Etapas de Implementação
#### **Etapa 1: AWS EC2 + AWS Auto Scaling**
#### Foco da Ferramenta 
Implemetar servidores virtuais com **EC2** a base da aplicação utilizando **Auto Scaling** para permitir que o número de instâncias EC2 cresça e diminua automaticamente conforme demanda do serviço.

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

