# SISTEMA DE AGENDAMENTO E ORÇAMENTO DE EVENTOS

## Descrição
Este é um sistema simples desenvolvido em linguagem C para agendamento e orçamento de eventos. O programa permite ao usuário inserir dados de um evento (como tipo de solenidade, data, número de convidados e espaço escolhido), calcular o valor total com base no preço por convidado de espaços pré-definidos, exibir um orçamento e confirmar ou cancelar a reserva. Utiliza structs para organizar os dados de espaços e eventos, proporcionando uma interface básica via terminal.

## Funcionalidades Principais
- **Solicitação de dados do evento**: Coleta informações como tipo de solenidade, data, número de convidados e escolha de espaço.
- **Cálculo de orçamento**: Calcula o valor total baseado no número de convidados e no preço do espaço selecionado (BELLE VUE: R$50,00; UNIQUE PALACE: R$45,00; PORT VITTORIA: R$40,00).
- **Exibição de orçamento**: Mostra um resumo com solenidade, número de convidados e valor total.
- **Confirmação de agendamento**: Permite ao usuário confirmar ou cancelar a reserva, exibindo detalhes finais se confirmado.
- **Menu principal**: Exibe uma mensagem de boas-vindas ao iniciar o programa.

## Conteúdos de C Utilizados
- **Structs**: Definidas para `Espaco` (código, nome e preço por convidado) e `Evento` (solenidade, data, número de convidados, espaço, valor total e status de confirmação).
- **Arrays**: Array estático de structs para armazenar os espaços disponíveis.
- **Funções**: Modularização com funções como `solicitarDadosEvento`, `calcularValor`, `mostrarOrcamento`, etc.
- **Entrada/Saída**: Uso de `printf` e `scanf` para interação via terminal.
- **Bibliotecas padrão**: `<stdio.h>` para I/O, `<stdlib.h>` para funções gerais e `<string.h>` para manipulação de strings (embora não usada intensivamente aqui).
- **Controle de fluxo**: Estruturas condicionais (`if/else`) para validação e cálculo.
- **Constantes**: Definição de macros para limites de string e registros.

## Instruções de Compilação e Execução
### Pré-requisitos
- Um compilador C instalado (ex.: GCC no Linux/Windows ou Xcode no macOS).
- Sistema operacional compatível: Linux, Windows ou macOS.

### Execução
Após a compilação, execute o programa:
- Siga as instruções no terminal para inserir os dados do evento e confirmar.

## Estrutura das Pastas- 
O projeto é simples e contém 3 pastas, sendo elas: scr, projeto e programa, contendo na de src toda a modularização do código. 

## Autor
Arthur Gabriel e Lorrany Gabrielly

## Observações Adicionais
- **Data de criação**: 09/11/2025.
- Este projeto é uma implementação básica para fins educacionais , sem persistência de dados.
- O programa usa `fflush(stdin)` para limpar o buffer de entrada, o que pode não ser portável em todos os compiladores — teste em seu ambiente.
- Contribuições são bem-vindas.
- Licença: Nenhuma.
