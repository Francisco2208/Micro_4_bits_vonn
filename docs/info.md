<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

El tt_um_von_neumann_cpu4 es un microprocesador Von Neumann de 4 bits ultracompacto diseñado específicamente para la fabricación de silicio mediante Tiny Tapeout.

Arquitectura compacta (55 flip-flops): integra un contador de programa (PC) de 8 bits, un acumulador primario (A), un registro auxiliar/índice (B), un puntero alto (PTR_H) para direccionamiento indirecto, un registro de instrucciones (IR) y banderas de estado (cero y acarreo).

Bus externo multiplexado sin fallos: multiplexa direcciones de 8 bits a través de un bus de 4 bits (ADDR_MUX) utilizando una señal ALE para controlar un pestillo externo 74HC373, direccionando hasta 256 nibbles divididos entre EEPROM (0x00–0x7F, protegido contra escritura de forma predeterminada) y SRAM (0x80–0xFF), con soporte de estado WAIT por hardware.

Máquina de estados finitos de 8 estados y ALU unificada: Gestiona instrucciones de longitud variable (1, 2 o 3 nibbles), una ALU unificada de un solo sumador y una secuencia de escritura paso a paso registrada (Configuración -> Pulso -> Retención) para evitar la contención del bus o fallos en las memorias externas.

ISA y E/S de 16 instrucciones: Admite operaciones aritméticas/lógicas (ADD, ADC, SUB, AND, XOR, SHR), acceso a memoria directo (LDA, STA) e indirecto (LDX, STX), saltos condicionales (JMP, JZ, JC), puertos de entrada dedicados y un puerto GPIO de 4 bits con control de dirección por pin.

## How to test

Conecte la memoria externa: utilice un latch 74HC373 controlado por ALE (uo_out[4]) y ADDR_MUX (uo_out[3:0]) para reconstruir el bus de direcciones de 8 bits. Conecte una EEPROM de 4 bits (0x00–0x7F a través de /ROM_CS en uo_out[5]) y una SRAM (0x80–0xFF a través de /RAM_CS en uo_out[6]) en paralelo, compartiendo R/W# (uo_out[7]) y el bus de datos bidireccional uio[3:0].

Cargar el programa: Almacenar instrucciones de nibble de 4 bits en la EEPROM a partir de 0x00 (1 nibble para operaciones de ALU/registro 0x0–0x7, 2 nibbles para INP/OUT/LDI 0x8–0xA y 3 nibbles para memoria/saltos 0xB–0xF).

Arranca la CPU: Establece ena = 1 y WAIT (ui_in[7]) en 0. Mantén rst_n = 0 durante al menos 2 ciclos de reloj, luego establece rst_n = 1 para comenzar la ejecución desde 0x00.

Uso de E/S: Lea las entradas dedicadas a través de ui_in[6:0], o configure las direcciones de los pines GPIO[3:0] (uio[7:4]) con OUT 1 (0x9, 0x1) antes de escribir los datos de salida con OUT 0 (0x9, 0x0).

## External hardware

74HC373 Latch transparente: Engancha el nibble de dirección superior (ADDR[7:4]) de uo_out[3:0] (ADDR_MUX) usando la señal ALE (uo_out[4]).

EEPROM paralela de 4 bits (0x00–0x7F): Almacena instrucciones y constantes del programa; seleccionada a través de /ROM_CS (uo_out[5]), controlada por R/W# (uo_out[7]) y conectada al bus de datos bidireccional de 4 bits (uio[3:0]).

SRAM paralela de 4 bits (0x80–0xFF): Proporciona memoria de datos de lectura/escritura; seleccionada a través de /RAM_CS (uo_out[6]), compartiendo el bus de direcciones reconstruido de 8 bits, R/W# y uio[3:0].

Periféricos de E/S opcionales: pulsadores/interruptores en ui_in[6:0] (IN_PORT0 e IN_PORT1), LED o sensores digitales en uio[7:4] (GPIO[3:0]) y una resistencia pull-down (o circuito de espera de memoria lenta) en ui_in[7] (WAIT).
