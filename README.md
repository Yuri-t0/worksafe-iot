# WorkSafe Sensor Hub – IoT aplicado ao Futuro do Trabalho

## Visão Geral

O **WorkSafe Sensor Hub** é um protótipo IoT que monitora condições de trabalho em tempo real, com foco em ergonomia, conforto e bem-estar de profissionais em regime remoto, híbrido ou presencial. 
A solução coleta dados de sensores (luminosidade, ruído, temperatura, umidade e postura simulada), publica mensagens via **MQTT** em formato **JSON** e exibe os resultados em um **dashboard conectado ao Node-RED**.

## Objetivo

Demonstrar, na prática, como arquiteturas IoT podem apoiar o Futuro do Trabalho, permitindo que empresas acompanhem condições do ambiente de trabalho, gerem alertas e atuem preventivamente sobre risco ergonômico e fadiga.

## Arquitetura da Solução

```text
[Sensores / Wokwi / ESP32]
        ↓  (MQTT - JSON)
   [Broker MQTT público]
        ↓
      [Node-RED]
        ↓
[Dashboard (charts, gauges, status)]
```

- **Hardware / Simulação**: ESP32 (físico ou simulado no Wokwi)
- **Gateway**: Node-RED
- **Protocolo**: MQTT (tópico `worksafe/sensorhub/data`)
- **Formato de mensagem**: JSON
- **Dashboard**: Node-RED Dashboard

### Estrutura de Mensagem (JSON)

```json
{
  "temperature": 24.8,
  "humidity": 48,
  "light": 410,
  "noise": 65,
  "posture": "ok",
  "timestamp": "123456789"
}
```

## Execução

### 1. Wokwi / ESP32

1. Criar um projeto ESP32 no Wokwi.
2. Substituir o código padrão pelo conteúdo do arquivo `esp32_worksafe.ino` deste repositório.
3. Configurar o Wi-Fi (se estiver usando hardware real) ou manter a rede padrão do Wokwi.
4. Executar o projeto – os dados serão publicados no tópico MQTT `worksafe/sensorhub/data` no broker público HiveMQ.

### 2. Node-RED

1. Abrir o Node-RED.
2. Ir em **Menu → Import → Clipboard**.
3. Colar o conteúdo de `nodered_flow_worksafe.json`.
4. Clicar em **Import** e depois em **Deploy**.
5. Abrir a aba de dashboard (UI) e acompanhar as leituras em tempo real (status, gauge de luminosidade, gráfico de temperatura etc.).

## Fluxos Node-RED

### Fluxo 1 – Recepção e Tratamento

- **mqtt in** – assina o tópico `worksafe/sensorhub/data`.
- **json** – converte o payload da string recebida para objeto JSON.
- **function Classificar Status** – avalia postura, luz, ruído e temperatura, e gera um campo de `status` consolidado.
- **debug** – exibe mensagens completas para fins de teste.

### Fluxo 2 – Dashboard

- **ui_text** – mostra o status geral (OK, Postura inadequada, Luz insuficiente, etc.).
- **ui_gauge** – mostra luminosidade em tempo real.
- **ui_chart** – plota a evolução da temperatura.

## Testes

- Simule variações nos sensores (alterando valores no Wokwi ou no hardware real) e verifique:
  - Atualização dos gráficos em tempo real;
  - Mudança de status (OK / Atenção / Alerta);
  - Coerência dos valores exibidos no dashboard.

## Integrantes

- Adão Yuri Ferreira da Silva – RM 559223  
- Guilherme Jun Conheci – RM 559986  
- João Vitor Lopes Santana – RM 560781  

## Licença

Projeto acadêmico desenvolvido para a disciplina **Disruptive Architectures: IoT, IoB & Generative IA – FIAP**.
