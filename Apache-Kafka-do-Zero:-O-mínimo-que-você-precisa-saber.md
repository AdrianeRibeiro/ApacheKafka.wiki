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

**Fonte das Imagens: vídeo do fullcycle https://www.youtube.com/watch?v=43d7YWY2w0Y&t=2809s**

![image](https://user-images.githubusercontent.com/52608531/176418843-d8db0d5c-385f-43f5-a892-7693ff261e9b.png)

![image](https://user-images.githubusercontent.com/52608531/176425744-8d41d64b-dec8-4b91-874b-70b5d75128ac.png)

![image](https://user-images.githubusercontent.com/52608531/176425831-aa601727-e519-4c05-9494-87a492dfc1ca.png)

![image](https://user-images.githubusercontent.com/52608531/176425885-efb6a0ed-db68-49f3-9c6d-5ac3532931ed.png)

![image](https://user-images.githubusercontent.com/52608531/176425934-cb33c2ee-7eb6-4440-8678-758d2b09df0b.png)

![image](https://user-images.githubusercontent.com/52608531/177145458-73703b2f-fba4-4f51-9d45-809890e8fde0.png)

![image](https://user-images.githubusercontent.com/52608531/177145495-34849720-5909-4546-be01-9f4a63bb3780.png)

![image](https://user-images.githubusercontent.com/52608531/177145527-b8fc3f86-bc62-4582-b3a0-9f0a21eca28a.png)

![image](https://user-images.githubusercontent.com/52608531/177145577-dac2fac2-31bf-4303-b48d-fc34d99c0d7a.png)
