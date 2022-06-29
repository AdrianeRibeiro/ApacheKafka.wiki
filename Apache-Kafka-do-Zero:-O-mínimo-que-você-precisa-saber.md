### Apache Kafka:
- Sistema de streams de dados.
- Velocidade enorme, escalável, alta disponibilidade.
- Ele armazena esses dados. É muito rápido na gravação e leitura de dados.
- Recebe os dados. Na ordem que recebe ele persiste. Os dados são imutáveis. Não muda nada. 
- Os dados vão estar um atrás do outro.
- Tópico: Um tópico tem um conjunto de logs que ele fica guardando. Fica dentro de um broker do kafka (máquina)


### Message brokers: 
- Ferramentas que ajudam a mandar a mensagem (são dados) de um lado A para um lado B

```
checkout -> broker -> payment (demora um 1 s para processar)

Toda vez que a mensagem cai no broker do kafka, ela é guardada no log por um período de retenção.

broker -> LOG
```

```
Um tópico pode ter vários consumidores
É possível ler as mensagens desde o início

producer -> tópico <- consumidor A
                      consumidor B
                      consumidor C
```


### Como funciona o kafka:

**Fonte: FullCycle**
![image](https://user-images.githubusercontent.com/52608531/176418843-d8db0d5c-385f-43f5-a892-7693ff261e9b.png)


