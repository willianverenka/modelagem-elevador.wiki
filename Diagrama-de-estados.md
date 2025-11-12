# Diagrama de Estados

## Elevador

<img width="790" height="306" alt="image" src="https://github.com/user-attachments/assets/cc85d251-1f4e-423b-af2a-7ba0eb9b074e" />

## Biometria

<img width="617" height="293" alt="image" src="https://github.com/user-attachments/assets/13e73647-3b6a-4e15-a6c5-f791232f42da" />

## Sensores

<img width="1432" height="340" alt="image" src="https://github.com/user-attachments/assets/3c96c8a7-f20a-4cd8-8c20-f0a6d44072c8" />

## PainelInterno

<img width="1793" height="374" alt="image" src="https://github.com/user-attachments/assets/347e7576-9a50-409b-abc5-06b27ccb2816" />

## PainelExterno

<img width="1260" height="345" alt="image" src="https://github.com/user-attachments/assets/981edd9a-fff9-4037-8099-b79b64fb8faa" />



## Usuario

Não possui diagrama de estados pois:

 * Representa dados estáticos de uma pessoa (nome, biometria, se é VIP etc.).
 * Não tem um ciclo de vida com estados mutáveis.
 * Motivo: É uma classe essencialmente de entidade, não de comportamento dinâmico.

## Usuario Master

Não possui diagrama de estados pois:

* Atua mais como um controlador ou gestor de usuários, executando ações pontuais: adicionar, remover, alterar permissões, consultar logs.
* Essas ações não representam uma sequência de estados, mas apenas operações independentes.
* Motivo: Não há uma transição de estados internos, o objeto só executa funções administrativas.

## Log

Não possui diagrama de estados pois:

* Armazena registros de eventos (quem fez o quê, quando e onde).
* Cada log é um dado imutável, criado uma vez e nunca mais muda de estado.
* Motivo: Não há comportamento dinâmico

## Andares

Não possui diagrama de estados pois:

* Contém apenas informações estruturais (quais andares existem, quais são VIP etc.).
* Não muda de estado ao longo do tempo, apenas é consultada ou atualizada quando um novo andar é cadastrado.
* Motivo: Atua como estrutura de dados