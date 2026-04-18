# Classificador de Nível de Herói

Projeto desenvolvido como parte de um desafio da DIO, com o objetivo de praticar lógica de programação utilizando JavaScript.

## Descrição

Este projeto recebe o nome de um herói e a quantidade de experiência (XP) que ele possui. Com base nesses dados, o sistema classifica o herói em um nível específico.

## Lógica Utilizada

A classificação é feita através de estruturas condicionais (`if / else if`), seguindo a tabela abaixo:

| XP do Herói       | Nível       |
|------------------|------------|
| Menor que 1000   | Ferro      |
| 1001 - 2000      | Bronze     |
| 2001 - 5000      | Prata      |
| 5001 - 7000      | Ouro       |
| 7001 - 8000      | Platina    |
| 8001 - 9000      | Ascendente |
| 9001 - 10000     | Imortal    |
| 10001 ou mais    | Radiante   |
