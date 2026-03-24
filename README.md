# STM32L010-COM-STLINK

Autor: Hugo Lara Campos 

# Objetivo 

Como carregar um código em um chip STM32L010F4P6, utilizando o ST-LINK de forma externa.

## Softwares Necessário:

* STM32CubeIDE [link](https://www.st.com/en/development-tools/stm32cubeide.html)
* STM32CubeMX  [link](https://www.st.com/en/development-tools/stm32cubemx.html)

## Introdução:

Nesse tutorial iremos carregar um código em que iremos piscar um led, toda a inicialização sera realizada pelo o software CubeMX e a programação esccrita no Software CubeIDE.

## Materiais Utilizados:

* Proboard
* Jumpers
* Micrcontrolador STM32L010F4P6
* ST-LINK
* Led Amarelo
* Resistor de 220R

 # Inicializando o CubeMx:
 - **1º Passo:** Abra o CubeMX e crie um novo projeto seguindo o caminho **File -> New Project**.
   
![Image](https://github.com/user-attachments/assets/ae35605e-aea5-42db-85f7-426acd87450e)

- **2º Passo:** Com a aba **MCU/MPU SELECTOR** selecionada vá em **Comercial Part Number** e procure pelo o microncontrolador STM32L010F4P6 e selecione o chip e clique em **Start Project**.

![Image](https://github.com/user-attachments/assets/87be7aa0-8fc3-4537-84ff-9510c6218c86)

- **3º Passo:** Com a parte de **Pinout & Configuration** aberta, clique na porta PA14 do chip e selecione **SYS_SWCLK**, duas portas do chip irão ficar verde.

![Image](https://github.com/user-attachments/assets/098899dd-7d59-432c-a1aa-2b13d3838223)

- **4º Passo:** Agora selecione a porta PA4 e clique em GPIO_Output.

![Image](https://github.com/user-attachments/assets/d7a6cd4f-b85a-4163-a759-4e4cfa1e4fa6)











































