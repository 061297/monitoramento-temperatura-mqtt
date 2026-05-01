# Roteiro de Apresentação do Projeto (YouTube)

## Duração sugerida
Entre 5 e 8 minutos.

## Estrutura do vídeo

### 1. Abertura (30-45s)
- Apresentação do tema: monitoramento de temperatura de geladeira de medicamentos.
- Contexto acadêmico: disciplina Objetos Inteligentes Conectados.
- Objetivo do protótipo e relevância prática.

### 2. Problema e motivação (45-60s)
- Importância de manter faixa térmica adequada para medicamentos.
- Riscos de falha de monitoramento manual.
- Como IoT com MQTT pode reduzir esses riscos.

### 3. Arquitetura da solução (60-90s)
- Mostrar diagrama da arquitetura (dispositivo, broker, Node-RED, atuador).
- Explicar rapidamente os papéis de cada componente.
- Destacar os tópicos MQTT usados no projeto.

### 4. Hardware montado (60-90s)
- Exibir a placa escolhida (Arduino UNO ou NodeMCU).
- Mostrar sensor de temperatura e atuador (LED/buzzer).
- Explicar ligações gerais e cuidados básicos.

### 5. Software e fluxo no Node-RED (60-120s)
- Mostrar o fluxo configurado no Node-RED.
- Demonstrar leitura recebida no tópico de temperatura.
- Mostrar condição de alerta e publicação em tópico específico.
- Exibir dashboard com indicador e status.

### 6. Demonstração prática (60-90s)
- Simular cenário normal (temperatura dentro da faixa).
- Simular cenário crítico (temperatura fora da faixa).
- Mostrar acionamento do alerta no dashboard e no atuador.

### 7. Resultados e próximos passos (45-60s)
- Informar que métricas finais serão consolidadas após testes.
- Citar melhorias futuras (persistência, notificação remota, redundância).

### 8. Encerramento (20-30s)
- Recapitular objetivo e benefícios da solução.
- Agradecer e indicar onde consultar documentação/código.

## Checklist antes de gravar
- Verificar áudio e iluminação.
- Deixar broker e Node-RED em execução.
- Conferir conectividade Wi-Fi da placa.
- Preparar roteiro resumido para fala natural.
- Testar uma execução completa antes da gravação oficial.
