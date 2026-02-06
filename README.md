# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS  
## Redução de Custos em Farmácias – HUB de Distribuição

**Data:** [09/02/2026]  
**Empresa:** Abstergo Industries  
**Responsável:** Glaydon Lima

---

## Introdução  

Este relatório apresenta uma proposta de implementação de serviços AWS na empresa **Abstergo Industries**, que atualmente não possui nenhuma solução em cloud computing.  

A empresa atua como um **HUB de distribuição farmacêutica**, conectando diferentes empresas e farmácias que atendem diretamente o cliente final. O objetivo deste projeto é demonstrar como a adoção inicial de serviços AWS pode gerar **redução de custos imediatos**, além de preparar a empresa para crescimento escalável e sustentável.  

O desafio partiu de uma demanda do gestor financeiro, que não possui conhecimento em cloud, mas busca alternativas para reduzir custos operacionais e melhorar o controle sobre a infraestrutura de TI.

---

## Descrição do Projeto  

O projeto foi dividido em **3 etapas**, cada uma utilizando um serviço AWS com foco direto na **redução de custos** e **ganho operacional**.

---

### Etapa 1: Amazon S3 (com Intelligent-Tiering)  

- **Serviço:** Amazon S3  
- **Foco:** Armazenamento de dados com otimização automática de custos  

**Caso de uso:**  
A empresa gera grande volume de dados, como:
- Relatórios de distribuição  
- Histórico de pedidos  
- Registros de estoque  
- Documentos fiscais e logs de auditoria  

O Amazon S3 permite armazenar esses dados de forma segura e altamente disponível, eliminando custos com servidores locais, manutenção e backups manuais.  

Com o uso do **S3 Intelligent-Tiering**, os arquivos são automaticamente movidos entre camadas de armazenamento conforme a frequência de acesso, garantindo economia principalmente para dados históricos que não precisam ser acessados com frequência.

**Principal ganho:**  
- Redução de custos com infraestrutura física  
- Armazenamento escalável e seguro  
- Pagamento apenas pelo uso real  

---

### Etapa 2: AWS Lambda + Amazon EventBridge  

- **Serviço:** AWS Lambda  
- **Foco:** Automação de processos sem servidores (serverless)  

**Caso de uso:**  
Como HUB de distribuição, a empresa executa diversos processos repetitivos, como:
- Atualização de estoque entre sistemas  
- Processamento de pedidos de farmácias parceiras  
- Geração automática de relatórios  
- Notificações de status para parceiros  

Utilizando **AWS Lambda**, essas rotinas podem ser automatizadas sem a necessidade de manter servidores ligados 24/7. O **Amazon EventBridge** permite que essas funções sejam acionadas automaticamente a partir de eventos, como a entrada de um novo pedido ou atualização de estoque.

Essa abordagem reduz custos, pois a empresa paga apenas pelo tempo de execução das funções, além de diminuir falhas humanas e aumentar a eficiência operacional.

**Principal ganho:**  
- Eliminação de custos com servidores ociosos  
- Automação de processos operacionais  
- Maior confiabilidade e escalabilidade  

---

### Etapa 3: Amazon CloudWatch + AWS Cost Explorer  

- **Serviço:** Amazon CloudWatch + AWS Cost Explorer  
- **Foco:** Monitoramento e controle de custos em cloud  

**Caso de uso:**  
Para um gestor financeiro que não possui familiaridade com cloud, é essencial ter **visibilidade clara dos gastos**.  

O **Amazon CloudWatch** permite monitorar o uso de recursos em tempo real, enquanto o **AWS Cost Explorer** oferece relatórios detalhados de consumo por serviço, período e projeto.  

Com o uso de **AWS Budgets**, é possível definir limites de gastos e receber alertas automáticos, evitando surpresas na fatura mensal e permitindo decisões mais assertivas sobre otimização de recursos.

**Principal ganho:**  
- Controle financeiro da infraestrutura em nuvem  
- Identificação rápida de desperdícios  
- Planejamento orçamentário mais eficiente  

---

## Conclusão  

A implementação dos serviços AWS propostos para a **Abstergo Industries** tem como principal benefício a **redução imediata de custos operacionais**, aliada a maior eficiência, automação de processos e controle financeiro.  

Além disso, essas soluções criam uma base tecnológica escalável, preparada para o crescimento da empresa como HUB de distribuição e futura revendedora de serviços para outras farmácias e empresas parceiras.  

Recomenda-se a continuidade da adoção de serviços AWS, explorando futuramente soluções de análise de dados, integração via APIs e ferramentas de previsão de demanda, visando otimização de estoque e melhoria no atendimento ao cliente final.

---

## Anexos  

- Diagrama de arquitetura AWS  
- Comparativo de custos (on-premise x cloud)  
- Documentação básica dos serviços AWS utilizados  

---

**Assinatura do Responsável pelo Projeto:**  

**Glaydon Lima**
