# Sensor de cor no Raspberry Pi Pico utilizando o módulo GY-33

Este é um projeto para o Raspberry Pi Pico que utiliza um sensor de cor **GY-33 (TCS34725)** para detectar cores, exibe os valores RGB em um display **OLED SSD1306** e controla um **LED RGB** através do botão A da BitDogLab.



##  Funcionalidades

* **Leitura de Cor em Tempo Real:** Lê continuamente os valores de Vermelho, Verde, Azul e Claridade (Clear) do módulo sensor GY-33.
* **Display OLED:** Exibe os valores de cor lidos em um display SSD1306 de 128x64 pixels, usando uma interface I2C dedicada.
* **Controle de LED RGB:** Um botão de pressão "Botão A" permite alternar o LED RGB entre quatro estados: **Vermelho**, **Amarelo**, **Verde** e **Azul**.
* **Interrupções e Debounce:** Utiliza interrupções de hardware para os botões, com uma lógica de *debounce* para evitar leituras múltiplas em um único aperto.
* **Modo BOOTSEL por Botão:** Inclui uma função para entrar no modo BOOTSEL do Pico pressionando um botão dedicado, facilitando a regravação do firmware.


## Funcionamento do Código

* **`main()`:** A função principal inicializa os pinos GPIO, as duas portas I2C, o sensor de cor e o display. Em seguida, entra em um loop infinito.
* **Loop Principal:** Dentro do `while(1)`, o programa:
    1.  Chama `gy33_read_color()` para obter os valores R, G, B e C.
    2.  Converte os valores numéricos para strings.
    3.  Desenha a interface gráfica e os valores atualizados no buffer do display SSD1306.
    4.  Envia o buffer para o display para atualizar a tela.
    5.  Verifica a variável `led_state` e acende o LED RGB correspondente.
* **`gpio_irq_handler()`:** Esta é a função de callback para as interrupções dos botões:
    * Se a interrupção vier do **Botão A (`GP5`)**, ele avança o estado do LED (`led_state`), aplicando uma lógica de *debounce* de 250ms para garantir uma única leitura por aperto.
    * Se a interrupção vier do **Botão B (`GP6`)**, ele chama `reset_usb_boot()`, reiniciando o Pico em modo BOOTSEL.
