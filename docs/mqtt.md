# Estrutura MQTT do Projeto

## Visão geral
O MQTT será o protocolo de comunicação principal entre dispositivo embarcado, broker e Node-RED, no modelo publish/subscribe.

## Tópicos sugeridos

### 1) `geladeira/medicamentos/temperatura`
Finalidade:
- publicar leituras periódicas do sensor de temperatura.

Payload sugerido:
```json
{
  "valor": 5.4,
  "unidade": "C",
  "timestamp": "preencher após implementação",
  "origem": "sensor_01"
}
```

### 2) `geladeira/medicamentos/alerta`
Finalidade:
- informar eventos de temperatura fora da faixa de segurança.

Payload sugerido:
```json
{
  "tipo": "temperatura_fora_da_faixa",
  "valor": 9.2,
  "limite_min": 2,
  "limite_max": 8,
  "timestamp": "preencher após implementação"
}
```

### 3) `geladeira/medicamentos/status`
Finalidade:
- indicar estado de operação do dispositivo e conectividade.

Payload sugerido:
```json
{
  "dispositivo": "node_01",
  "estado": "online",
  "uptime_segundos": "preencher após implementação",
  "timestamp": "preencher após implementação"
}
```

## Boas práticas recomendadas
- padronizar payload em JSON;
- incluir `timestamp` em todas as mensagens;
- definir QoS de acordo com criticidade dos dados;
- manter nomes de tópicos consistentes e descritivos;
- documentar mudanças de estrutura antes de alterar firmware e fluxos.
