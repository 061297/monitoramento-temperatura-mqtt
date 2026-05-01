# Monitoramento de Temperatura com MQTT

## Descrição
Este projeto acadêmico apresenta a estrutura inicial de um protótipo IoT para monitoramento da temperatura de uma geladeira de medicamentos. A solução utiliza comunicação MQTT para envio de dados e o Node-RED para integração, visualização e geração de alertas.

## Objetivo
Desenvolver e validar uma solução conectada capaz de:
- coletar a temperatura interna da geladeira em intervalos definidos;
- publicar as leituras em um broker MQTT;
- exibir os dados em dashboard no Node-RED;
- acionar um atuador de alerta quando a temperatura sair da faixa segura.

## Arquitetura da solução
A arquitetura proposta é composta por:
- **Camada de sensoriamento**: sensor de temperatura conectado a uma placa de desenvolvimento (Arduino UNO ou NodeMCU);
- **Camada de comunicação**: protocolo MQTT entre dispositivo, broker e Node-RED;
- **Camada de aplicação**: fluxo Node-RED para tratamento, visualização e histórico básico dos dados;
- **Camada de atuação**: acionamento de LED ou buzzer em situações de alerta.

Fluxo simplificado:
1. O sensor mede a temperatura da geladeira.
2. A placa publica o valor no tópico MQTT de temperatura.
3. O Node-RED recebe o dado, exibe no dashboard e avalia limites.
4. Em caso de valor fora da faixa, o sistema publica/consome tópico de alerta e ativa o atuador.

## Componentes utilizados
- Sensor de temperatura (ex.: DHT11, DHT22 ou DS18B20);
- Atuador de alerta (LED e/ou buzzer);
- Placa de desenvolvimento:
  - opção A: Arduino UNO (com módulo Wi-Fi, se necessário);
  - opção B: NodeMCU (ESP8266/ESP32);
- Protoboard e jumpers;
- Fonte de alimentação adequada;
- Computador com Node-RED.

> **Observação importante:** a escolha entre Arduino UNO e NodeMCU impacta a forma de conexão com Wi-Fi/MQTT e bibliotecas utilizadas no firmware.

## Tecnologias utilizadas
- C/C++ para firmware embarcado;
- MQTT como protocolo de mensageria;
- Broker MQTT (Mosquitto ou equivalente);
- Node-RED para integração e dashboard;
- Markdown para documentação do projeto.

## Estrutura MQTT
Tópicos sugeridos:
- `geladeira/medicamentos/temperatura` (publicação periódica de leituras);
- `geladeira/medicamentos/alerta` (eventos de temperatura fora da faixa);
- `geladeira/medicamentos/status` (estado do dispositivo e conectividade).

Formato de payload sugerido (JSON):
```json
{
  "valor": 6.8,
  "unidade": "C",
  "timestamp": "2026-05-01T15:30:00-03:00",
  "origem": "sensor_01"
}
```

## Como executar
1. Instalar e iniciar um broker MQTT local ou remoto (ex.: Mosquitto).
2. Instalar Node-RED e importar o fluxo de monitoramento (a ser criado em `codigo/`).
3. Montar o hardware com sensor + atuador + placa escolhida.
4. Configurar no firmware:
   - SSID e senha Wi-Fi (quando aplicável);
   - endereço e porta do broker MQTT;
   - tópicos de publicação e assinatura.
5. Gravar o firmware na placa e iniciar o monitoramento.
6. Abrir o dashboard do Node-RED para acompanhar leituras e alertas.

## Fluxo de funcionamento
- O dispositivo embarcado realiza leitura em intervalo fixo (ex.: a cada 5 segundos).
- Cada leitura é publicada em `geladeira/medicamentos/temperatura`.
- O Node-RED processa o valor recebido e compara com faixa aceitável (ex.: 2 C a 8 C).
- Se houver desvio, o alerta é registrado e enviado em `geladeira/medicamentos/alerta`.
- O atuador é acionado conforme regra definida (LED piscando, buzzer intermitente etc.).
- O tópico `geladeira/medicamentos/status` pode indicar estado online/offline e saúde do dispositivo.

## Resultados esperados
- Monitoramento contínuo da temperatura com atualização em tempo real no Node-RED;
- Notificação rápida de variações críticas;
- Demonstração funcional de comunicação publish/subscribe via MQTT;
- Base experimental para análises de latência e confiabilidade.

> **Resultados quantitativos:** preencher após teste.

## Melhorias futuras
- Persistência de histórico em banco de dados (InfluxDB, SQLite ou similar);
- Envio de alertas por e-mail/Telegram;
- Redundância de sensoriamento com dois sensores;
- Calibração e validação metrológica;
- Controle ativo de refrigeração com relé.

## Autor
- **Nome:** preencher
- **Curso/Disciplina:** Objetos Inteligentes Conectados - Mackenzie
- **Semestre:** preencher
