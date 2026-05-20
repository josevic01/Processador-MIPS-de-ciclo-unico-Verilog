# Processador MIPS Monociclo em Verilog

Projeto desenvolvido em Verilog com o objetivo de implementar um processador MIPS monociclo utilizando arquitetura modular e os principais componentes presentes em uma CPU básica.

O processador foi dividido em módulos independentes para facilitar a organização, manutenção e entendimento da arquitetura, simulando o funcionamento de instruções do conjunto MIPS. Entre os componentes implementados estão unidade de controle, banco de registradores, memória de dados, ULA, multiplexadores, extensores de sinal, somadores e unidade de busca de instruções.

As simulações do projeto foram realizadas utilizando o [Icarus Verilog](https://steveicarus.github.io/iverilog/?utm_source=chatgpt.com) para compilação e execução dos testes, enquanto a visualização dos sinais e análise temporal do processador foram feitas através do [GTKWave](https://gtkwave.sourceforge.net/?utm_source=chatgpt.com).

## Funcionalidades

* Execução de instruções do conjunto MIPS
* Arquitetura monociclo
* Unidade de Controle
* Banco de Registradores
* ULA (ALU)
* Memória de Dados
* Unidade de Busca de Instruções
* Operações de desvio (Branch)
* Operações de salto (Jump)
* Extensão de sinal
* Manipulação de endereços
* Arquitetura modular em Verilog

## Componentes implementados

* Fetch Unit
* Control Unit
* ALU
* ALU Control
* Data Memory
* Register File
* Sign Extend
* Multiplexadores
* Adders
* Shift Left

## Tecnologias utilizadas

* Verilog HDL
* [Icarus Verilog](https://steveicarus.github.io/iverilog/?utm_source=chatgpt.com)
* [GTKWave](https://gtkwave.sourceforge.net/?utm_source=chatgpt.com)
* Arquitetura de Computadores
* Organização de Computadores
* Circuitos Digitais
* Projeto de Hardware

## Objetivo do projeto

O projeto foi desenvolvido com foco no estudo e implementação prática da arquitetura MIPS, permitindo compreender o funcionamento interno de um processador, execução de instruções, fluxo de dados e controle em arquiteturas monociclo.
