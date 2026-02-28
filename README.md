# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 27/02/2026  
Empresa: FarmaDistribuição
Responsável: Alex Reis

---

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa PharmaDistribuição Hub, realizado por Alex Reis. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos, garantindo eficiência operacional, segurança e escalabilidade para o ambiente da empresa farmacêutica.

---

## Descrição do Projeto

O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

---

### Etapa 1:
- **Nome da ferramenta:** AWS Cost Explorer  
- **Foco da ferramenta:** Monitoramento e análise de custos  
- **Descrição de caso de uso:**  

A primeira etapa consiste em implementar o AWS Cost Explorer para identificar padrões de consumo, recursos subutilizados e desperdícios.

Com essa ferramenta é possível:
- Analisar gastos por serviço, região e período
- Identificar instâncias ociosas
- Detectar picos de consumo desnecessários
- Criar relatórios de tendência

**Redução de custo:**  
Identificação e desligamento de recursos não utilizados e redimensionamento de instâncias superdimensionadas.

**Principal ganho:**  
Transparência financeira e governança de custos baseada em dados.

---

### Etapa 2:
- **Nome da ferramenta:** Amazon EC2 Auto Scaling  
- **Foco da ferramenta:** Escalabilidade automática e otimização de recursos  
- **Descrição de caso de uso:**  

Como a empresa é um hub de distribuição farmacêutica, a demanda pode variar conforme horários comerciais, campanhas ou sazonalidade.

O uso do Auto Scaling permite:
- Aumentar servidores em horários de pico
- Reduzir servidores em horários de baixa demanda
- Pagar apenas pelo que realmente está sendo utilizado

**Redução de custo:**  
Eliminação de servidores ociosos durante períodos de baixa demanda.

**Principal ganho:**  
Eficiência operacional e elasticidade automática sem necessidade de intervenção manual.

---

### Etapa 3:
- **Nome da ferramenta:** Amazon S3 Intelligent-Tiering  
- **Foco da ferramenta:** Otimização automática de armazenamento  
- **Descrição de caso de uso:**  

A empresa farmacêutica precisa armazenar:
- Notas fiscais
- Documentação regulatória
- Relatórios de distribuição
- Histórico de pedidos

O S3 Intelligent-Tiering move automaticamente os dados entre camadas de armazenamento conforme o padrão de acesso, sem necessidade de intervenção manual.

**Redução de custo:**  
Arquivos pouco acessados são movidos para camadas mais baratas automaticamente.

**Principal ganho:**  
Redução automática de custos de armazenamento sem impactar a disponibilidade dos dados.

---

## Conclusão

A implementação de ferramentas na empresa *PharmaDistribuição Hub* tem como esperado a redução significativa de desperdícios financeiros, maior controle orçamentário e otimização automática dos recursos de infraestrutura.

Os principais benefícios esperados são:

- Melhor governança financeira
- Escalabilidade inteligente
- Armazenamento otimizado
- Redução de custos operacionais recorrentes

Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa, como Reserved Instances e Savings Plans para otimização adicional de custos.

---

## Anexos

- Relatório de análise inicial de custos
- Simulação de economia com Auto Scaling
- Projeção de economia com S3 Intelligent-Tiering
- Plano de implementação em fases

---

Assinatura do Responsável pelo Projeto:

Alex Reis
