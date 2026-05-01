# Texto Base para Artigo Acadêmico

## Objetivo
Este trabalho tem como objetivo propor e implementar um protótipo de Internet das Coisas (IoT) para monitoramento de temperatura em uma geladeira de medicamentos, empregando comunicação MQTT e visualização em Node-RED. A solução busca demonstrar a viabilidade de monitoramento contínuo com alerta em tempo real para apoiar o controle térmico de itens sensíveis.

## Descrição do funcionamento
O sistema é composto por um sensor de temperatura conectado a uma placa de desenvolvimento, responsável por adquirir leituras periódicas do ambiente interno da geladeira. Esses dados são enviados por MQTT para um broker, que distribui as mensagens aos assinantes. O Node-RED recebe as leituras, processa os valores com base em uma faixa de segurança e atualiza um dashboard para visualização do operador. Quando ocorre desvio de temperatura, o sistema gera um alerta e aciona um atuador local (LED ou buzzer), indicando condição crítica.

## Uso do MQTT
O protocolo MQTT foi adotado por sua leveza e eficiência em cenários de IoT com dispositivos embarcados e recursos limitados. A comunicação foi estruturada em tópicos específicos para temperatura, alerta e status operacional. Esse modelo publish/subscribe desacopla os produtores e consumidores de dados, facilitando expansão futura, integração com novos serviços e manutenção da solução. Além disso, o uso de tópicos padronizados favorece rastreabilidade e clareza na troca de mensagens.

## Conclusão inicial
A proposta inicial demonstra aderência aos requisitos de um projeto acadêmico de IoT, contemplando sensoriamento, comunicação MQTT, processamento de regras e atuação local. Como próximos passos, serão realizados testes experimentais para mensurar tempo de resposta, confiabilidade de entrega e estabilidade da solução em operação contínua. Os resultados quantitativos serão preenchidos após a etapa de validação prática.
