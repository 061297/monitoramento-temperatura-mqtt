# Proposta de Hardware

## Visão geral
Esta proposta define os componentes físicos mínimos para o protótipo de monitoramento de temperatura de geladeira de medicamentos.

## Sensor de temperatura
Opções recomendadas:
- **DHT11**: baixo custo, menor precisão;
- **DHT22**: melhor faixa e precisão;
- **DS18B20**: sensor digital robusto e muito usado em aplicações de temperatura.

Critérios para escolha:
- faixa de operação necessária para medicamentos;
- precisão mínima aceitável;
- facilidade de integração com a placa escolhida.

## Atuador de alerta (LED ou buzzer)
- **LED**: alerta visual simples, ideal para protótipo inicial;
- **Buzzer**: alerta sonoro para maior percepção em ambiente de laboratório.

Lógica sugerida:
- temperatura na faixa segura: LED apagado / buzzer desligado;
- temperatura fora da faixa: LED piscando e/ou buzzer intermitente.

## Placa de desenvolvimento
Opção 1:
- **Arduino UNO**
- Pode exigir módulo Wi-Fi externo para MQTT (ex.: ESP-01/ESP8266).

Opção 2:
- **NodeMCU (ESP8266 ou ESP32)**
- Já possui conectividade Wi-Fi integrada, simplificando a arquitetura.

> **Observação:** definir a placa final antes da implementação do firmware para evitar retrabalho em bibliotecas, pinos e configuração de rede.

## Ligações gerais
Exemplo conceitual de conexão:
1. Sensor de temperatura ligado aos pinos de alimentação (VCC/GND) e sinal digital/analógico.
2. LED com resistor (220 ohms a 330 ohms) conectado a um pino digital.
3. Buzzer (opcional) conectado a outro pino digital e GND.
4. Placa conectada ao computador para gravação e depuração serial.

Boas práticas:
- organizar cabos na protoboard para reduzir ruído e falhas de contato;
- validar tensão de alimentação correta de cada componente;
- testar sensor e atuador separadamente antes da integração MQTT.
