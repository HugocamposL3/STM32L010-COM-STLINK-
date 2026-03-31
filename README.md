# STM32L010-COM-STLINK

Autor: Hugo Lara Campos 

# Objetivo 

Como carregar um código em um chip STM32L010F4P6, utilizando o ST-LINK de forma externa.

## Softwares Necessário:

* STM32CubeIDE [link](https://www.st.com/en/development-tools/stm32cubeide.html)

## Introdução:

Nesse tutorial iremos carregar um código em que objetivo será de piscar um led, toda a inicialização e programação vai ser realizada pelo o software Software CubeIDE.

## Materiais Utilizados:

* Protoboard
* Jumpers
* Micrcontrolador STM32L010F4P6
* ST-LINK
* Led Branco
* Resistor de 220R
* Adaptador de SMD - SOP-4/SSOP-4 para DIP20

 # Inicializando o CubeIDE:
 - **1º Passo:** Abra o CubeIDE e crie um novo projeto seguindo o caminho **File** -> **New Project** -> **STM32 Project**.
   
![Image](https://github.com/user-attachments/assets/889c2ded-44c1-4410-9d53-c8541283c836)

- **2º Passo:** Com a aba **MCU/MPU SELECTOR** selecionada vá em **Comercial Part Number** e procure pelo o microncontrolador STM32L010F4P6 e selecione o chip e clique em **Next**.

![Image](https://github.com/user-attachments/assets/a7379041-f3e9-4e35-8750-9223374bfddf)

- **3º Passo:** Salve o projeto com um nome que você queira na parte de **Project Name** e aperte **Next** e depois clique em **Finish**.

- **4º Passo:** A parte de **Pinout & Configuration**  irá abrir automaticamente, clique na porta **PA14** do chip e selecione **SYS_SWCLK**, duas portas do chip irão ficar verde.

![Image](https://github.com/user-attachments/assets/098899dd-7d59-432c-a1aa-2b13d3838223)

- **5º Passo:** Agora selecione a porta **PA4** e clique em **GPIO_Output**.

![Image](https://github.com/user-attachments/assets/d7a6cd4f-b85a-4163-a759-4e4cfa1e4fa6)

- **6 Passo:** Com essa parte da configuração feita, vá até o disquete e clique nele, o projeto irá salvar as mudanças e automaticamente voltará para a parte de edição de código, já com as inicializações realizadas. 

![Image](https://github.com/user-attachments/assets/9908c361-a1dc-43c7-8688-9aafade4ccbb)

 # Inicializando o Código e Compilando:

 - Esse código será bem simples e só iremos adicionar duas linhas de comando, na linha 95 do **main.c** estará escrito **while (1)** e embaixo na linha 96 uma chave estará aberta, entre essa chave onde está escrito **/* USER CODE END WHILE*/** escreva o texto abaixo:

```javascript
HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_4);	
HAL_Delay(500);
```
- De acordo com a imagem abaixo:
  
  <img width="437" height="107" alt="Image" src="https://github.com/user-attachments/assets/9625b087-16dc-4e80-92de-19bed24c327b" />

- Pronto nosso código foi feito, agora do lado do martelo que tem na parte de cima da página, terá um icone com uma folha escrito **010** se você passar o mouser por cima, vai aparecer **build all** clique nesse icone e espere até o CubeIDE pare de carregar, essa parte o programa irá verificar se o seu código não tem nenhum warning ou erro.

![Image](https://github.com/user-attachments/assets/91198d00-710b-4811-9456-7a43f13ebb69)

- Finalizando essa parte, agora iremos para a montagem do hardware, mas não feche o CubeIDE pois iremos voltar nele daqui a pouco.

  # Montando o Circuito:
  
- Nessa etapa nós iremos precisar daqueles materiais que estão escrito no inicio da nossa documentação e realizar a soldagem do chip STM32L010F4P6 no adaptador de SMD e utilizar ele na protoboard.

- Deverá ficar conforme a imagem abaixo, a única diferença é que o adaptador SMD utilizado nesse tutorial é para o chip de 28 pinos, porém ele também vai fucncionar. 

<div align="center">
<img src="https://github.com/user-attachments/assets/04d34963-d474-4ce2-80fa-726a11064f32" width="300px" />
</div>


- Agora seguindo o esquemático abaixo, monte o seu circuito:
  

<img width="3000" height="2738" alt="Image" src="https://github.com/user-attachments/assets/63d9bc08-7b84-4534-a01f-b09ad9fb9caa" />

<img width="953" height="811" alt="Image" src="https://github.com/user-attachments/assets/209c625d-3eea-44b3-a393-ba9e28b97936" />

# Testando o Código e Montagem 

- Vamos agora compilar o código na nosso chip STM32L010F4P6, voltaremos para o software STM32 CubeIDE e seguiremos os passos abaixo:

 - **1º Passo:** Plugue o cabo USB conectado ao computador já com a montagem (ST-LINK + Chip) conectados.
   
 - **2º Passo:** No STM32 CubeIDE haverá um icone de **Play Verde (Run)** clique na seta ao lado dele e vá até **Run As** e depois **STM32 C/C++ Application**.

   ![Image](https://github.com/user-attachments/assets/f0cad309-7cee-4bb2-88fd-dc60960bf5ff)
   
 - **3º Passo:** Na tela **Edit Configuration** clique na aba **Debugger**, selecione **ST-LINK S/N** e aperte o botão de **Scan**, um número vai ser reconhecido, selecione esse número e após isso clique em **Apply** e depois **Ok**.

   ![Image](https://github.com/user-attachments/assets/668ddfd2-9acd-40d3-9510-d1acadba852d)
   
 - O código vai ser carregado no chip automaticamente e se a montagem estiver correta o led deverá piscar de acordo com o GIF abaixo.

![Image](https://github.com/user-attachments/assets/a0bcb0ed-b183-4ac3-9515-d9dce996bab1)

# Conclusão

Pronto, agora você já é capaz de carregar um código em um chip usando o ST-LINK, verifique os nossos outros tutoriais e caso tenha alguma duvida com relação a nossa documentação ou projeto entre em contato com o autor por via e-mail camposhugo029@gmail.com e bons projetos para você.












































