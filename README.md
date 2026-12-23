# AgentsMonitor

## Description
AgentsMonitor is an Arduino sketch designed for ESP32 (specifically built for Seeed Studio XIAO Round Display / LVGL) that runs an agent status dashboard on a round TFT screen. It features dynamic status indicators, a built-in software 24-hour HH:MM clock that updates automatically every minute, and full AT command control over serial communication.

## AT Command Examples

### 1. AT
* **Example 1:**
  ```text
  AT
  \r\n
  Response:
  Agent Monitor, by Raul Huertas
  OK
  ```
* **Example 2:**
  ```text
  AT
  \r\n
  Response:
  OK
  ```

### 4. AT+PlaceAgentStatus
* **Example 1:**
  ```text
  AT+PlaceAgentStatus=agent_1,Reviewer,1
  \r\n
  Response:
  OK
  ```
* **Example 2:**
  ```text
  AT+PlaceAgentStatus=agent_2,Builder,0
  \r\n
  Response:
  OK
  ```

### 5. AT+SetTime
* **Example 1:**
  ```text
  AT+SetTime=14:30
  \r\n
  Response:
  OK
  ```
* **Example 2:**
  ```text
  AT+SetTime=08:15
  \r\n
  Response:
  OK
  ```
