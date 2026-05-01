# Plano de Testes e Medições

## Objetivo
Registrar medições de tempo de resposta e comportamento do sistema durante os testes do protótipo.

## Tabela modelo para medições de tempo

| Número da medição | Evento medido | Tempo de resposta | Média final |
| --- | --- | --- | --- |
| 1 | Publicação do sensor até chegada no Node-RED | preencher após teste | preencher após teste |
| 2 | Detecção de temperatura fora da faixa até geração de alerta MQTT | preencher após teste | preencher após teste |
| 3 | Recebimento do alerta até acionamento do atuador | preencher após teste | preencher após teste |
| 4 | Atualização do dashboard após nova leitura | preencher após teste | preencher após teste |

## Procedimento sugerido
1. Definir cenário de teste e condição inicial (temperatura normal ou crítica).
2. Registrar horário de início do evento.
3. Registrar horário de processamento no destino (Node-RED/atuador).
4. Calcular o tempo de resposta para cada medição.
5. Repetir pelo menos 5 vezes por cenário para obter média e variabilidade.

## Observações
- Não substituir valores estimados por resultados fictícios.
- Preencher os campos apenas após execução dos testes reais.
- Anotar interferências de rede (Wi-Fi instável, perda de pacote, reconexões etc.).
