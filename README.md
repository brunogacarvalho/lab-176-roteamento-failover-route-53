# Lab 13 - Lab 176 - Roteamento de Failover do Amazon Route 53

Registro educacional do laboratório prático **Amazon Route 53 Failover Routing**, realizado durante o programa **AWS re/Start** em parceria com a **Escola da Nuvem**.

## 1. Objetivo

Configurar o roteamento de failover DNS no Amazon Route 53 para redirecionar automaticamente o tráfego de uma aplicação web entre duas Zonas de Disponibilidade em caso de indisponibilidade do servidor primário, além de configurar alertas por e-mail via Amazon SNS.

## 2. Arquitetura e Funcionamento

O ambiente inicial provisionado via AWS CloudFormation conta com duas instâncias EC2 (`CafeInstance1` e `CafeInstance2`) executando a pilha LAMP e a aplicação web da cafeteria em Zonas de Disponibilidade distintas (`us-west-2a` e `us-west-2b`), além de uma Hosted Zone pública no Amazon Route 53.

- **Operação normal:** O registro DNS primário encaminha as requisições de `www` para o IP público da `CafeInstance1` (`50.112.29.34`).
- **Monitoramento:** Uma Health Check monitora o endpoint HTTP `/cafe` da instância primária a cada 10 segundos.
- **Failover:** Ao interromper a `CafeInstance1`, a Health Check detecta duas falhas consecutivas, altera o estado para *Unhealthy*, dispara um alarme do CloudWatch para o tópico SNS (enviando notificação por e-mail) e o Route 53 passa a responder com o IP da `CafeInstance2` (`16.146.239.104`).

## 3. Etapas Realizadas

1. **Validação das instâncias e aplicação:** Verificação dos parâmetros do laboratório e acesso às URLs das instâncias `CafeInstance1` e `CafeInstance2`, confirmando o funcionamento do site da cafeteria e o registro de pedidos.
2. **Criação da Health Check (`Primary-Website-Health`):** Configuração do monitoramento por endereço IP (`50.112.29.34`), porta `80`, caminho `/cafe`, intervalo rápido de 10 segundos e limite de falha igual a `2`.
3. **Configuração de notificações:** Criação de alarme associado a um novo tópico do Amazon SNS (`Primary-Website-Health`) e confirmação da assinatura por e-mail.
4. **Criação dos registros DNS de Failover:**
   - **Registro Primário (`FailoverPrimary`):** Tipo `A`, nome `www`, valor `50.112.29.34`, TTL `15s`, política `Failover` (`Primary`), associado à Health Check.
   - **Registro Secundário (`FailoverSecondary`):** Tipo `A`, nome `www`, valor `16.146.239.104`, TTL `15s`, política `Failover` (`Secondary`).
5. **Teste de resolução e simulação de falha:** Acesso ao domínio `www.6039943_1795895793.vocareum.training/cafe/`, interrupção manual da `CafeInstance1` no console EC2, confirmação do status *Unhealthy*, recebimento do alerta por e-mail e validação do redirecionamento automático para a `CafeInstance2` (`us-west-2b`).

## 4. Evidências

### Registros DNS configurados na Hosted Zone
![Registros DNS no Route 53](images/01_route53_hosted_zone_records.png)

### Health Check em estado Unhealthy após falha simulada
![Health Check Unhealthy](images/02_health_check_unhealthy.png)

### Aplicação respondendo pela instância secundária (us-west-2b)
![Failover para instância secundária](images/03_failover_secondary_site.png)

## 5. Serviços AWS Utilizados

- **Amazon Route 53:** Gerenciamento da Hosted Zone, registros DNS com política de Failover e Health Checks.
- **Amazon EC2:** Instâncias web em Zonas de Disponibilidade distintas (`us-west-2a` e `us-west-2b`).
- **Amazon SNS:** Envio de notificações por e-mail quando o endpoint primário fica indisponível.
- **Amazon CloudWatch:** Monitoramento do estado da Health Check e disparo de alarme.

## 6. Conteúdos Interativos

Acesse a [página do laboratório](https://brunogacarvalho.github.io/lab-176-roteamento-failover-route-53/) para revisar os principais conceitos por meio de 8 flashcards interativos.

## 7. Créditos

Laboratório realizado durante a formação em Computação em Nuvem (AWS re/Start) da **Escola da Nuvem**.

- Professor: [Raphael Ohlsen](https://br.linkedin.com/in/raphael-ohlsen)
- Instituição: [Escola da Nuvem](https://escoladanuvem.org/) | [LinkedIn da Escola da Nuvem](https://www.linkedin.com/school/escola-da-nuvem/)

Laboratório realizado como parte da formação em Computação em Nuvem AWS.
