# Arduino – Guia Teórico e Prático

## Apresentação

O Arduino é uma plataforma eletrônica de código aberto desenvolvida para facilitar a criação de projetos tecnológicos. Ele permite programar uma placa microcontroladora para interagir com diversos componentes eletrônicos, como LEDs, sensores, motores e displays.

Por ser simples de utilizar e possuir uma grande comunidade, o Arduino é amplamente empregado em projetos educacionais, automação, robótica e desenvolvimento de protótipos.

---

# Origem do Arduino

O projeto Arduino foi criado na Itália em 2005 com o objetivo de disponibilizar uma ferramenta acessível para o ensino de programação e eletrônica.

Com o passar dos anos, tornou-se uma das plataformas mais utilizadas no mundo para desenvolvimento de projetos eletrônicos.

---

# Principais Vantagens

- Fácil aprendizado para iniciantes.
- Plataforma de baixo custo.
- Grande variedade de componentes compatíveis.
- Linguagem de programação simples.
- Documentação abundante na internet.
- Hardware e software livres para uso e modificação.

---

# Modelos Mais Conhecidos

## Arduino Uno

É a placa mais utilizada para estudos e desenvolvimento de projetos básicos.

Características:

- Microcontrolador ATmega328P
- 14 pinos digitais
- 6 entradas analógicas
- Clock de 16 MHz
- Alimentação via USB ou fonte externa

## Arduino Nano

Versão reduzida do Arduino Uno.

Características:

- Tamanho compacto
- Ideal para projetos pequenos
- Mesmos recursos principais do Uno

## Arduino Mega

Placa voltada para aplicações mais robustas.

Características:

- 54 pinos digitais
- 16 entradas analógicas
- Maior capacidade de expansão

---

# Conhecendo a Placa Arduino

A placa possui diversos elementos responsáveis pelo funcionamento do sistema.

## Microcontrolador

Responsável por executar o programa gravado na placa e controlar todos os dispositivos conectados.

## Pinos Digitais

Utilizados para enviar ou receber sinais digitais.

Estados possíveis:

- HIGH (ativo)
- LOW (inativo)

## Entradas Analógicas

Responsáveis pela leitura de sensores que fornecem valores variáveis.

Faixa de leitura:

- 0 a 1023

## Conexão USB

Permite:

- Transferência do código para a placa.
- Comunicação com o computador.
- Alimentação elétrica do Arduino.

## Alimentação Externa

Possibilita o uso de baterias ou fontes para funcionamento independente do computador.

---

# Ambiente de Programação (Arduino IDE)

A Arduino IDE é o software oficial utilizado para desenvolver programas para a placa.

Por meio dela é possível:

- Criar códigos.
- Editar projetos.
- Compilar programas.
- Transferir o código para o Arduino.
- Visualizar informações pelo Monitor Serial.

---

# Estrutura de um Programa

Todo código Arduino é composto por duas funções principais:

```cpp
void setup() {

}

void loop() {

}
```

## Função setup()

Executada apenas uma vez quando a placa é ligada ou reiniciada.

Normalmente utilizada para:

- Configurar pinos.
- Inicializar sensores.
- Iniciar comunicação serial.

Exemplo:

```cpp
void setup() {
  pinMode(13, OUTPUT);
}
```

## Função loop()

Executada continuamente enquanto o Arduino estiver energizado.

Exemplo:

```cpp
void loop() {
  digitalWrite(13, HIGH);
}
```

---

# Comandos Mais Utilizados

## pinMode()

Define a função de um pino.

```cpp
pinMode(13, OUTPUT);
```

Modos disponíveis:

- INPUT
- OUTPUT
- INPUT_PULLUP

---

## digitalWrite()

Envia um sinal digital para um pino.

```cpp
digitalWrite(13, HIGH);
```

---

## digitalRead()

Obtém o estado de um pino configurado como entrada.

```cpp
int valor = digitalRead(2);
```

---

## analogRead()

Realiza a leitura de sinais analógicos.

```cpp
int sensor = analogRead(A0);
```

---

## analogWrite()

Gera um sinal PWM em pinos compatíveis.

```cpp
analogWrite(9, 128);
```

---

## delay()

Interrompe temporariamente a execução do programa.

```cpp
delay(1000);
```

Nesse exemplo, a pausa é de 1 segundo.

---

# Componentes Utilizados em Projetos Arduino

## LED

Componente responsável pela emissão de luz.

Aplicações:

- Indicadores visuais.
- Sistemas de sinalização.
- Projetos educacionais.

---

## Resistor

Tem a função de controlar a passagem de corrente elétrica em um circuito.

Sua utilização evita danos aos componentes eletrônicos.

---

## Botão (Push Button)

Dispositivo utilizado para enviar comandos ao sistema.

Exemplos de uso:

- Acionamento de LEDs.
- Controle de equipamentos.
- Interação com menus.

---

## Protoboard

Placa de montagem utilizada para construir circuitos sem a necessidade de soldagem.

Benefícios:

- Facilidade de montagem.
- Reutilização dos componentes.
- Ideal para prototipagem.

---

## Sensor Ultrassônico HC-SR04

Sensor utilizado para calcular distâncias.

Princípio de funcionamento:

1. Emite uma onda sonora.
2. Recebe o eco refletido.
3. Calcula a distância com base no tempo de retorno.

Utilizações:

- Robôs.
- Sensores de obstáculos.
- Controle de nível.

---

## Sensor LDR

Sensor que mede a quantidade de luz presente no ambiente.

Aplicações:

- Sistemas de iluminação automática.
- Monitoramento de luminosidade.

---

# Projeto 1 – LED Piscando

## Objetivo

Criar um sistema simples onde um LED acende e apaga continuamente.

### Código

```cpp
int led = 13;

void setup() {
  pinMode(led, OUTPUT);
}

void loop() {
  digitalWrite(led, HIGH);
  delay(1000);

  digitalWrite(led, LOW);
  delay(1000);
}
```

Resultado:

O LED permanece aceso durante 1 segundo e apagado durante 1 segundo.

---

# Projeto 2 – Controle de LED por Botão

## Objetivo

Acender um LED somente enquanto o botão estiver pressionado.

### Código

```cpp
int led = 13;
int botao = 2;

void setup() {
  pinMode(led, OUTPUT);
  pinMode(botao, INPUT);
}

void loop() {

  if(digitalRead(botao) == HIGH) {
    digitalWrite(led, HIGH);
  }
  else {
    digitalWrite(led, LOW);
  }

}
```

Resultado:

Ao pressionar o botão, o LED acende. Quando o botão é liberado, o LED apaga.

---

# Projeto 3 – Simulação de Semáforo

## Objetivo

Representar o funcionamento básico de um semáforo utilizando três LEDs.

### Código

```cpp
int verde = 2;
int amarelo = 3;
int vermelho = 4;

void setup() {
  pinMode(verde, OUTPUT);
  pinMode(amarelo, OUTPUT);
  pinMode(vermelho, OUTPUT);
}

void loop() {

  digitalWrite(verde, HIGH);
  delay(5000);

  digitalWrite(verde, LOW);

  digitalWrite(amarelo, HIGH);
  delay(2000);

  digitalWrite(amarelo, LOW);

  digitalWrite(vermelho, HIGH);
  delay(5000);

  digitalWrite(vermelho, LOW);

}
```

Funcionamento:

- Luz verde ativa por 5 segundos.
- Luz amarela ativa por 2 segundos.
- Luz vermelha ativa por 5 segundos.

O processo ocorre de forma contínua.

---

# Processamento de Informações no Arduino

O Arduino recebe dados através de dispositivos de entrada, processa essas informações de acordo com o programa desenvolvido e executa uma ação em dispositivos de saída.

Fluxo básico:

```text
Entrada → Processamento → Resposta
```

Exemplo:

```text
Botão → Arduino → LED
```

Etapas:

1. O botão envia um sinal elétrico.
2. O Arduino identifica o sinal.
3. O programa toma uma decisão.
4. O LED recebe o comando para ligar ou desligar.

Outro exemplo:

```text
Sensor → Arduino → Computador
```

Etapas:

1. O sensor coleta informações.
2. O Arduino processa os dados recebidos.
3. Os resultados são enviados ao Monitor Serial.
4. O usuário visualiza as informações.

---

# Considerações Finais

O Arduino é uma ferramenta extremamente importante para o desenvolvimento de conhecimentos em eletrônica e programação. Sua simplicidade permite criar projetos básicos para aprendizado e também aplicações mais avançadas envolvendo sensores, automação e sistemas inteligentes.

A integração entre componentes físicos e software torna o Arduino uma excelente plataforma para transformar ideias em projetos reais e funcionais.
