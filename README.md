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
- **Região:** us-east-1 (N. Virginia)
- **Ferramenta do diagrama:** draw.io
- **Enunciado:** [enunciado/enunciado-desafio-final.pdf](enunciado.pdf)

## 2. Requisitos atendidos

| Requisito do enunciado | Solução na AWS |
|---|---|
| Múltiplas zonas de disponibilidade | 2 AZs (us-east-1a e us-east-1b), com recursos duplicados em cada uma |
| Balanceamento de carga | Application Load Balancer (`alb-desafio`) nas subnets públicas das 2 AZs |
| Escalonamento automático de VMs Linux (mín. 3, máx. 6) | Auto Scaling Group (`asg-app`) com EC2 Linux, mínimo 3, desejado 3, máximo 6 |
| Banco de dados PaaS com alta disponibilidade | Amazon RDS (PostgreSQL) Multi-AZ: Primary na AZ-a e Standby na AZ-b |
| IAM para as VMs lerem/escreverem no banco | IAM Role (Instance Profile) com a permissão `rds-db:connect` e autenticação IAM no RDS |
| Mecanismos de failover | Health check do ALB, reposição pelo Auto Scaling e failover automático do RDS Multi-AZ |

## 3. Diagrama de arquitetura

Diagrama modo escuro

![Diagrama de arquitetura AWS](diagrama/diagramaEscuro.gif)

Diagrama modo claro

![Diagrama de arquitetura AWS com legenda](diagrama/diagramaClaro.gif)

Arquivo editável: [diagrama/desafio-arquitetura-de-solucoes.drawio](diagrama/desafio-arquitetura-de-solucoes.drawio)

**Como ler:** Siga as bolinhas, quando algum evento que não está no esperado acontece, a linhas tracejadas mostram a ação que é realizada.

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

## 7. Segurança

- **Subnets privadas:** VMs e banco não têm acesso direto pela internet.
- **Security Groups** (firewall por camada):
  - `sg-alb`: aceita HTTP/HTTPS da internet
  - `sg-app`: aceita tráfego apenas do `sg-alb`
  - `sg-db`: aceita a porta 5432 apenas do `sg-app`
- **IAM Role:** nenhuma senha do banco fica guardada nas VMs; o token de acesso expira em 15 minutos.

## 8. Decisões de arquitetura

- **AWS:** biblioteca de ícones completa no draw.io e free tier para boa parte do provisionamento.
- **2 AZs:** atende ao requisito de alta disponibilidade e é o mínimo exigido pelo RDS Multi-AZ.
- **RDS Multi-AZ:** failover automático sem alterar a aplicação.
- **IAM Role em vez de usuário/senha:** elimina credenciais fixas nas máquinas.

## 9. Estrutura do repositório

```
├── README.md
├── enunciado/          # PDF do desafio
├── diagrama/           # .drawio e imagem do diagrama
└── provisionamento/    # prints das configurações (etapa opcional - fazerei no decorrer do tempo)
```
