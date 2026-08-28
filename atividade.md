# Atividade Prática de Pesquisa — Arquitetura IoT na AWS

## Tópico 1 — Hospedagem do Node-RED

Para hospedar o Node-RED, escolhemos utilizar uma **instância EC2 com Docker**. A EC2 fornece a máquina virtual e o Docker permite executar o Node-RED dentro de um container, deixando a aplicação mais organizada e facilitando atualizações e manutenção.

A arquitetura seria basicamente:

```text
EC2 → Ubuntu → Docker → Node-RED
```

Utilizaríamos uma instância **`t3.small`**, que possui 2 vCPUs e 2 GiB de memória RAM.

Ela foi escolhida no lugar da `t3.micro` porque possui mais memória e dá uma margem melhor para o Node-RED, principalmente se forem adicionados vários fluxos, dashboards ou outros nós no projeto. Mesmo assim, ainda é uma instância de baixo custo para uma aplicação pequena.

Como sistema operacional, utilizaríamos o **Ubuntu Server 22.04 LTS**, por ser estável, possuir bastante documentação e funcionar bem com Docker e Node.js.

### Persistência dos fluxos

Os arquivos principais do Node-RED ficam dentro do diretório:

```text
/data
```

Se o container for removido e criado novamente sem armazenamento persistente, os fluxos podem ser perdidos.

Para evitar isso, podemos mapear `/data` para uma pasta da própria EC2, armazenada no volume EBS.

Exemplo:

```bash
docker run -d \
  --name node-red \
  -p 1880:1880 \
  -v /home/ubuntu/node-red-data:/data \
  --restart unless-stopped \
  nodered/node-red
```

Assim, mesmo que o container seja recriado, os arquivos continuam salvos no **Amazon EBS**.

---

## Tópico 2 — Broker MQTT na AWS

Para trabalhar com MQTT, analisamos duas possibilidades: instalar o **Eclipse Mosquitto em uma EC2** ou utilizar o **AWS IoT Core**.

| Critério       | Mosquitto na EC2            | AWS IoT Core                  |
| -------------- | --------------------------- | ----------------------------- |
| Arquitetura    | IaaS                        | Serviço gerenciado            |
| Gerenciamento  | Feito pela equipe           | Feito pela AWS                |
| Atualizações   | Responsabilidade da equipe  | AWS realiza                   |
| Escalabilidade | Deve ser configurada        | Gerenciada pela AWS           |
| Cobrança       | Custo da EC2                | De acordo com uso             |
| Segurança      | TLS configurado manualmente | Certificados X.509 integrados |

Para o projeto da fábrica, escolheríamos o **AWS IoT Core**.

O principal motivo é a facilidade de gerenciamento. Utilizando Mosquitto em uma EC2, teríamos que cuidar do sistema operacional, atualizações, certificados, segurança e disponibilidade do broker.

No IoT Core, boa parte dessa infraestrutura é gerenciada pela própria AWS. A equipe continua responsável por configurar corretamente os dispositivos, certificados e permissões.

Isso também está relacionado ao **Modelo de Responsabilidade Compartilhada da AWS**. Quanto mais gerenciado é o serviço, menor é a parte da infraestrutura que precisa ser administrada diretamente pela empresa.

Além disso, se futuramente a fábrica aumentar a quantidade de sensores e equipamentos conectados, o IoT Core facilita a expansão da solução.

---

## Tópico 3 — Segurança e Rede

### Região AWS

Escolhemos utilizar a região:

```text
sa-east-1 — São Paulo
```

A região `us-east-1`, localizada no Norte da Virgínia, geralmente possui preços menores, porém está fisicamente mais distante da fábrica.

Como os sensores e equipamentos estarão no Brasil, utilizar `sa-east-1` pode reduzir a latência da comunicação entre os dispositivos e os serviços na nuvem.

Outro ponto considerado é a **LGPD**. A lei não impede que dados sejam armazenados fora do Brasil, mas utilizar uma região brasileira pode simplificar questões relacionadas à localização e governança dos dados.

Por esses motivos, mesmo com um custo um pouco maior, escolhemos a região de São Paulo.

### Security Group

As regras de entrada devem permitir somente os acessos necessários.

| Porta | Protocolo | Serviço      | Origem recomendada        | Justificativa                                   |
| ----: | --------- | ------------ | ------------------------- | ----------------------------------------------- |
|    22 | TCP       | SSH          | Meu IP / VPN              | Evitar acesso SSH aberto para toda a Internet   |
|    80 | TCP       | HTTP / Nginx | Rede local ou Internet    | Pode ser usado para redirecionamento para HTTPS |
|  1880 | TCP       | Node-RED     | IP do administrador / VPN | O editor não deve ficar público                 |
|  1883 | TCP       | MQTT sem TLS | Rede interna              | Somente em rede privada                         |
|  8883 | TCP       | MQTT com TLS | Sensores autorizados      | Comunicação MQTT criptografada                  |
|   443 | TCP       | HTTPS        | Internet, se necessário   | Comunicação web segura                          |

Como escolhemos utilizar o **AWS IoT Core**, os sensores se conectam diretamente ao serviço da AWS pela porta `8883`.

Por isso, não é necessário abrir a porta `8883` na EC2 para receber MQTT. Essa regra seria necessária principalmente se o Mosquitto estivesse instalado dentro da própria EC2.

A porta `1880`, utilizada pelo Node-RED, também deve ficar restrita ao administrador ou à VPN da empresa.

---

## Tópico 4 — Diagrama da Solução

```text
        CHÃO DE FÁBRICA / ON-PREMISES

┌───────────────────────────────┐
│ Sensores de Temperatura       │
│ Pressão / Umidade             │
│              │                │
│              ▼                │
│      CLPs / Gateway Edge      │
└──────────────┬────────────────┘
               │
               │ MQTT + TLS
               │ Porta 8883
               ▼

        ┌─────────────────────────────┐
        │        NUVEM AWS            │
        │     Região sa-east-1        │
        │        São Paulo            │
        │                             │
        │   ┌─────────────────────┐   │
        │   │    AWS IoT Core     │   │
        │   │ Broker MQTT - PaaS  │   │
        │   │ Certificados X.509  │   │
        │   └──────────┬──────────┘   │
        │              │              │
        │              ▼              │
        │   ┌─────────────────────┐   │
        │   │ Amazon EC2 - IaaS   │   │
        │   │ t3.small            │   │
        │   │ Ubuntu 22.04        │   │
        │   │                     │   │
        │   │ Docker              │   │
        │   │   ↓                 │   │
        │   │ Node-RED            │   │
        │   │ Porta 1880          │   │
        │   │                     │   │
        │   │ /data → EBS         │   │
        │   └──────────┬──────────┘   │
        │              │              │
        └──────────────┼──────────────┘
                       │
                       │ HTTPS
                       │ Porta 443
                       ▼

             ┌──────────────────────┐
             │ Operadores           │
             │ Dashboard Web        │
             │ Aplicativo Mobile    │
             └──────────────────────┘
```

## Conclusão

A solução escolhida utiliza o **Node-RED dentro de um container Docker em uma EC2 `t3.small`**, com os dados dos fluxos armazenados de forma persistente no EBS.

Para o MQTT, escolhemos o **AWS IoT Core**, principalmente pela facilidade de gerenciamento, segurança e possibilidade de crescimento da solução.

A infraestrutura ficará na região **`sa-east-1`**, buscando reduzir a latência para os equipamentos da fábrica no Brasil.

Com isso, conseguimos combinar a flexibilidade da EC2 com a facilidade de um serviço MQTT gerenciado pela AWS.
