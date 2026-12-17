# 🚀 Desafio Final – Bootcamp Arquiteto(a) de Soluções

Arquitetura em nuvem **AWS** de alta disponibilidade, com balanceamento de carga, escalonamento automático de máquinas virtuais Linux, banco de dados gerenciado (PaaS) com failover e controle de acesso via IAM.

## 📑 Sumário

1. [Descrição](#1-descrição)
2. [Requisitos atendidos](#2-requisitos-atendidos)
3. [Diagrama de arquitetura](#3-diagrama-de-arquitetura)
4. [Componentes](#4-componentes)
5. [Fluxo de uma requisição](#5-fluxo-de-uma-requisição)
6. [Cenários de failover](#6-cenários-de-failover)
7. [Segurança](#7-segurança)
8. [Decisões de arquitetura](#8-decisões-de-arquitetura)
9. [Estrutura do repositório](#9-estrutura-do-repositório)

---

## 1. Descrição

Este projeto é a entrega do desafio final do Bootcamp Arquiteto(a) de Soluções. O objetivo é desenhar (e opcionalmente provisionar) um ambiente em nuvem que continue funcionando mesmo quando uma máquina, o banco de dados ou um datacenter inteiro falha.

- **Cloud:** AWS
- **Regiões:** us-east-1 (principal) e us-west-2 (recuperação de desastres)
- **Ferramenta do diagrama:** draw.io
- **Enunciado:** [enunciado/enunciado.pdf](enunciado/enunciado.pdf)

## 2. Requisitos atendidos

| Requisito do enunciado | Solução na AWS |
|---|---|
| Múltiplas zonas de disponibilidade | 2 AZs (us-east-1a e us-east-1b), com recursos duplicados em cada uma |
| Balanceamento de carga | Application Load Balancer (`alb-desafio`) nas subnets públicas das 2 AZs |
| Escalonamento automático de VMs Linux (mín. 3, máx. 6) | Auto Scaling Group (`asg-app`) com EC2 Linux, mínimo 3, desejado 3, máximo 6 |
| Banco de dados PaaS com alta disponibilidade | Amazon RDS (PostgreSQL) Multi-AZ: Primary na AZ-a e Standby na AZ-b |
| IAM para as VMs lerem/escreverem no banco | IAM Role (Instance Profile) com a permissão `rds-db:connect` e autenticação IAM no RDS |
| Mecanismos de failover | Health check do ALB, reposição pelo Auto Scaling e failover automático do RDS Multi-AZ |
| Recuperação de desastres | Réplica do RDS em outra região (us-west-2) e backups automáticos com retenção de 7 dias, copiados para a outra região |
| Monitoramento e logs | CloudWatch (métricas, logs e alarmes) e CloudTrail (auditoria de ações na conta) |

## 3. Diagrama de arquitetura

### Modo escuro

![Diagrama de arquitetura AWS](diagrama/diagramaEscuro.gif)

### Modo claro

![Diagrama de arquitetura AWS com legenda](diagrama/diagramaClaro.gif)

Arquivo editável: [diagrama/desafio-arquitetura-de-solucoes.drawio](diagrama/desafio-arquitetura-de-solucoes.drawio)

**Como ler:** Siga as bolinhas de 1 a 5 para ver o caminho normal de um pedido; as linhas tracejadas vermelhas mostram o que acontece quando algo falha.

## 4. Componentes

| Componente | O que é | Para que serve neste projeto |
|---|---|---|
| **Region us-east-1** | Localização geográfica dos datacenters da AWS | Onde todos os recursos são criados |
| **VPC** (`vpc-desafio`, 10.0.0.0/16) | Rede privada e isolada na AWS | Isolar os recursos e controlar o que entra e sai |
| **Availability Zones** (1a e 1b) | Datacenters fisicamente separados | Manter o sistema no ar se um datacenter falhar |
| **Subnets públicas** (`public-a`, `public-b`) | Parte da rede com acesso à internet | Hospedar o Load Balancer |
| **Subnets privadas de app** (`app-a`, `app-b`) | Parte da rede sem acesso direto da internet | Hospedar as VMs da aplicação |
| **Subnets privadas de dados** (`db-a`, `db-b`) | Parte da rede acessível só pelas VMs | Hospedar o banco de dados |
| **Internet Gateway** | Porta entre a VPC e a internet | Permitir a entrada do tráfego dos usuários |
| **Application Load Balancer** | Distribuidor de requisições | Dividir o tráfego entre as VMs e tirar do rodízio as que não respondem |
| **Auto Scaling Group** | Controlador das VMs | Manter de 3 a 6 VMs rodando e repor as que falharem |
| **EC2 Linux** | Máquina virtual | Executar a aplicação |
| **RDS Primary** | Banco de dados gerenciado (PaaS) | Armazenar os dados; a AWS cuida de backup e atualizações |
| **RDS Standby** | Réplica síncrona em outra AZ | Assumir automaticamente se o Primary falhar |
| **CloudWatch Alarm** | Monitoramento de métricas | Avisar o Auto Scaling quando a CPU passar de 70% |
| **IAM Role** | Conjunto de permissões atribuído às VMs | Permitir acesso ao banco com token temporário, sem senha fixa |
| **NAT Gateway** (um por AZ) | Saída controlada para a internet | Permitir que as VMs privadas baixem atualizações sem ficarem expostas |
| **Réplica cross-region** (us-west-2) | Cópia assíncrona do banco em outra região | Virar o banco principal se a região us-east-1 inteira cair |
| **Backups automáticos** | Snapshots + logs de transação | Restaurar o banco em qualquer minuto dos últimos 7 dias |
| **CloudTrail** | Registro de auditoria | Saber quem alterou o quê na conta AWS |

## 5. Fluxo de uma requisição

1. O usuário acessa o site via HTTPS.
2. A requisição entra na VPC pelo **Internet Gateway**.
3. O **ALB** escolhe uma EC2 saudável e repassa a requisição.
4. A **EC2** executa a aplicação e, usando o token da **IAM Role**, consulta o **RDS Primary**.
5. O RDS grava/lê os dados e replica cada escrita para o **Standby**.
6. A resposta volta pelo mesmo caminho até o usuário.

## 6. Cenários de failover

| Cenário | O que acontece |
|---|---|
| Uma EC2 falha | O ALB detecta pelo health check e para de enviar tráfego; o Auto Scaling cria outra para manter o mínimo de 3 |
| Pico de acesso | O CloudWatch detecta CPU > 70% e o Auto Scaling adiciona VMs (até 6) |
| O banco Primary falha | O RDS promove o Standby a Primary em ~1–2 min; o endpoint (endereço) do banco não muda |
| Uma AZ inteira cai | O ALB envia todo o tráfego para a AZ restante e o Auto Scaling recria as VMs nela |
| A região inteira cai | A réplica em us-west-2 é promovida a banco principal (plano de desastre) |

## 7. Segurança

- **Subnets privadas:** VMs e banco não têm acesso direto pela internet.
- **Security Groups** (firewall por camada):
  - `sg-alb`: aceita HTTP/HTTPS da internet
  - `sg-app`: aceita tráfego apenas do `sg-alb`
  - `sg-db`: aceita a porta 5432 apenas do `sg-app`
- **IAM Role (entrar no banco):** policy permitindo `rds-db:connect` para o usuário `app_user`. A VM gera um token que vale 15 minutos e usa como senha; nenhuma senha fica guardada nas máquinas.
- **Permissões no PostgreSQL (o que fazer lá dentro):**
  ```sql
  CREATE USER app_user;
  GRANT rds_iam TO app_user;
  GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_user;
  ```
  Sem `DROP`/`ALTER`: princípio do menor privilégio.

## 8. Decisões de arquitetura

- **AWS:** biblioteca de ícones completa no draw.io e documentação ampla. Obs.: RDS Multi-AZ, NAT Gateway e réplica entre regiões são cobrados; para testes, desligar após o uso.
- **2 AZs:** atende ao requisito de alta disponibilidade e é o mínimo exigido pelo RDS Multi-AZ.
- **RDS Multi-AZ:** failover automático sem alterar a aplicação.
- **IAM Role em vez de usuário/senha:** elimina credenciais fixas nas máquinas.

## 9. Estrutura do repositório

```
├── README.md
├── enunciado/          # PDF do desafio
├── diagrama/           # .drawio e imagem do diagrama
└── provisionamento/    # prints das configurações (etapa opcional - farei no decorrer do tempo)
```
