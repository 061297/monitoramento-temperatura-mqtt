# Proposta de Software

## Node-RED
O Node-RED será utilizado como camada de integração e visualização do projeto, com:
- nós MQTT para entrada e saída de mensagens;
- regras de processamento para análise de temperatura;
- dashboard para exibir valor atual, histórico básico e alertas.

Fluxo inicial sugerido no Node-RED:
1. nó `mqtt in` inscrito no tópico de temperatura;
2. nó de função para validação de faixa segura;
3. nós de dashboard (gauge, chart, text);
4. nó `mqtt out` para publicação de alerta/status quando necessário.

## Broker MQTT
Broker recomendado para protótipo:
- **Eclipse Mosquitto** (local ou em rede interna).

Configurações mínimas:
- host/IP do broker;
- porta padrão `1883` (sem TLS) para ambiente de laboratório;
- usuário/senha, se habilitado;
- política de QoS conforme necessidade do teste.

## Fluxo Publish/Subscribe
Modelo de comunicação:
- o dispositivo embarcado publica a temperatura periodicamente;
- o Node-RED assina o tópico de temperatura para processar os dados;
- o Node-RED e/ou dispositivo podem publicar em tópicos de alerta e status;
- consumidores adicionais (dashboards, scripts) podem assinar os mesmos tópicos sem alterar o firmware.

Vantagem:
- desacoplamento entre aquisição de dados e visualização.

## Lógica de alerta
Faixa inicial de referência:
- mínimo: 2 C
- máximo: 8 C

Regra de negócio proposta:
- se `temperatura >= 2` e `temperatura <= 8`: status normal;
- se fora da faixa: gerar alerta e acionar atuador.

Saídas possíveis de alerta:
- mensagem MQTT no tópico de alerta;
- destaque visual no dashboard;
- acionamento do pino do LED/buzzer.

> **Observação:** os limites de temperatura devem ser validados com o requisito real da medicação armazenada.
