# Gabriel Pontel de Mori

Faço Bacharelado em Ciência da Computação no IFSP, câmpus Presidente Epitácio, e sou bolsista de Iniciação Científica (PIBIFSP). Estou procurando estágio em desenvolvimento de software.

O que mais me prende é entender o que acontece por baixo da abstração. Por isso boa parte do que está aqui é feito "na mão": um sistema de arquivos com inodes, um servidor HTTP em C e o mesmo validador de CPF/CNPJ escrito três vezes, com sockets, SOAP e gRPC, só para comparar como cada um conversa pela rede. No dia a dia também desenvolvo web e mobile com Angular, Ionic e Spring Boot.

[LinkedIn](https://www.linkedin.com/in/gabriel-pontel/) · [gbpontel@gmail.com](mailto:gbpontel@gmail.com)

## O que estou fazendo agora

Na IC estou estabilizando uma viga com dois motores brushless controlados por um ESP32. O firmware parte do dRehmFlight, um controlador de voo open-source, e eu adaptei para a minha bancada. O PID final (Kp 0,31, Ki 0,4, Kd 0,14) saiu de Ziegler-Nichols seguido de refinamento em teste, e todos os ensaios estão no repositório em CSV.

A parte que mais me ensinou foi comparar sensores. Testei o MPU6050 por I2C e o BMI323 por I2C e por SPI, com o mesmo PID e o mesmo acelerador. No I2C o laço não alcançava o alvo de 2 kHz e estourava o tempo dezenas de vezes por segundo; no SPI os estouros sumiram.

Repositório: [Estabilizacao-PID-ESP32-dRehmFlight](https://github.com/GabrielPontel/Estabilizacao-PID-ESP32-dRehmFlight)

## Outros projetos

- [Sistema de Arquivos](https://github.com/GabrielPontel/Sistema-de-Arquivos): sistema de arquivos simulado em C, com inodes, blocos, controle de espaço livre e um shell próprio.
- [Servidor Web](https://github.com/GabrielPontel/ServidorWeb): servidor HTTP/1.1 em C com Winsock2, keep-alive e uma thread por conexão.
- Validador de documentos em três versões:
  [sockets](https://github.com/GabrielPontel/Validador-Documentos-Utilizando-Socket) (servidor Python, cliente C#),
  [SOAP](https://github.com/GabrielPontel/Validador-Documentos-Utilizando-SOAP) (Spring Boot com XSD gerado por JAXB, cliente Python) e
  [gRPC](https://github.com/GabrielPontel/Validador-Documentos-Utilizando-GRPC) (servidor Python, cliente Node.js).
- [Web com Angular e Spring Boot](https://github.com/GabrielPontel/Web-Angular-SpringBoot): aplicação completa com PrimeNG no front e Spring Security no back.
- [Análise de Algoritmos](https://github.com/GabrielPontel/Programa-para-Analise-e-Complexidade-de-Algoritmos): algoritmos clássicos em Python contando operações, para ver a complexidade na prática e não só no papel.
- [Estrutura de Dados](https://github.com/GabrielPontel/Estrutura-de-Dados): listas, pilhas, filas, deques e árvores em C, estáticas e dinâmicas.

Das disciplinas também ficaram [POO em Java](https://github.com/GabrielPontel/Programacao-Orientada-a-Objetos), [Banco de Dados](https://github.com/GabrielPontel/Banco-de-Dados), [Mobile com Ionic](https://github.com/GabrielPontel/Mobile-Ionic-Angular), [Assembly](https://github.com/GabrielPontel/Linguagem-de-Montagem), [Lógica em C](https://github.com/GabrielPontel/Algoritmo-e-Logica-de-Programacao) e [Python](https://github.com/GabrielPontel/Introducao-a-Python).

## Ferramentas

Programo principalmente em C, C++, Java e Python, e uso TypeScript no front. No back-end trabalho com Spring Boot e Node.js, PostgreSQL e MySQL, e já usei gRPC e SOAP. Em embarcados, ESP32 com Arduino/C++.
