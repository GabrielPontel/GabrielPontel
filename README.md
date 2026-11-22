# Gabriel Pontel de Mori

Estudante de Bacharelado em Ciência da Computação no IFSP, Câmpus Presidente Epitácio, e bolsista de Iniciação Científica (PIBIFSP).

Gosto de entender o que acontece por baixo da abstração. Já escrevi um sistema de arquivos com inodes, um servidor HTTP com threads e o mesmo validador de documentos em três tecnologias de comunicação (sockets, SOAP e gRPC). Na IC, trabalho com sistemas embarcados: controle PID em ESP32 para estabilizar um pêndulo com motores brushless. Também desenvolvo aplicações web e mobile com Angular, Ionic e Spring Boot.

Em busca de estágio em desenvolvimento de software.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gabriel-pontel/) [![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gbpontel@gmail.com)

## Iniciação Científica

**[Projeto-IC](https://github.com/GabrielPontel/Projeto-IC)**: estabilização de um pêndulo com dois motores brushless, controlados por ESP32.

- Firmware em C++ (Arduino) adaptado do controlador de voo open-source dRehmFlight
- Laço de controle a 2 kHz, filtro de Madgwick para estimar o ângulo e PID de ângulo
- Sensores inerciais MPU6050 (I2C) e BMI323 (SPI), além do GY-601N1 com filtro embarcado
- ESCs acionados por PWM a 400 Hz e ajuste dos ganhos ao vivo pela serial

## Projetos em destaque

| Projeto | O que é |
| --- | --- |
| [Sistema de Arquivos](https://github.com/GabrielPontel/Sistema-de-Arquivos) | Sistema de arquivos simulado em C, com inodes, blocos, gerenciamento de espaço livre e shell de comandos |
| [Servidor Web](https://github.com/GabrielPontel/ServidorWeb) | Servidor HTTP/1.1 em C com Winsock2: arquivos estáticos, keep-alive e uma thread por conexão |
| [Validador com Sockets](https://github.com/GabrielPontel/Validador-Documentos-Utilizando-Socket) | Validação de CPF/CNPJ por TCP, com servidor em Python e cliente em C# |
| [Validador com SOAP](https://github.com/GabrielPontel/Validador-Documentos-Utilizando-SOAP) | Web service SOAP em Spring Boot, com o XSD gerado via JAXB, e cliente em Python (Zeep) |
| [Validador com gRPC](https://github.com/GabrielPontel/Validador-Documentos-Utilizando-GRPC) | Mesmo validador com Protocol Buffers: servidor em Python e cliente em Node.js |
| [Análise e Complexidade de Algoritmos](https://github.com/GabrielPontel/Programa-para-Analise-e-Complexidade-de-Algoritmos) | Algoritmos clássicos em Python com contagem de operações, para comparar complexidades na prática |
| [Web com Angular e Spring Boot](https://github.com/GabrielPontel/Web-Angular-SpringBoot) | Stack completa: Angular com PrimeNG no front-end, Spring Boot e Spring Security no back-end |
| [Estrutura de Dados](https://github.com/GabrielPontel/Estrutura-de-Dados) | Listas, pilhas, filas, deques e árvores em C, nas formas estática e dinâmica |

Outros repositórios de disciplinas: [POO em Java](https://github.com/GabrielPontel/Programacao-Orientada-a-Objetos), [Banco de Dados](https://github.com/GabrielPontel/Banco-de-Dados), [Mobile com Ionic](https://github.com/GabrielPontel/Mobile-Ionic-Angular), [Assembly](https://github.com/GabrielPontel/Linguagem-de-Montagem), [Lógica em C](https://github.com/GabrielPontel/Algoritmo-e-Logica-de-Programacao) e [Python](https://github.com/GabrielPontel/Introducao-a-Python).

## Tecnologias

**Linguagens**

<img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white"/> <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"/> <img src="https://img.shields.io/badge/Java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white"/> <img src="https://img.shields.io/badge/Python-14354C?style=for-the-badge&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/> <img src="https://img.shields.io/badge/TypeScript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white"/> <img src="https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E"/> <img src="https://img.shields.io/badge/Assembly-808080?style=for-the-badge&logo=nasm&logoColor=white"/>

**Front-end e mobile**

<img src="https://img.shields.io/badge/Angular-%23DD0031.svg?style=for-the-badge&logo=angular&logoColor=white"/> <img src="https://img.shields.io/badge/Ionic-%233880FF.svg?style=for-the-badge&logo=ionic&logoColor=white"/> <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white"/> <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white"/>

**Back-end, dados e sistemas distribuídos**

<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/> <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"/> <img src="https://img.shields.io/badge/gRPC-244c5a?style=for-the-badge&logo=google&logoColor=white"/> <img src="https://img.shields.io/badge/SOAP-555555?style=for-the-badge"/> <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white"/>

**Embarcados**

<img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white"/> <img src="https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white"/>

**Ferramentas**

<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
