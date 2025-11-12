# Casos de uso

![Diagrama sem nome(1)](https://github.com/user-attachments/assets/028f6b59-cdf5-4803-af86-a8131a842ffa)

##  UC-01: Usuário master concede permissões
### Fluxo principal
1. Usuário insere login e senha
2. Usuário master autenticado busca o usuário
3. Usuário master seleciona o usuário
4. Usuário master remove ou adiciona permissões

### Fluxo alternativo
1. Usuário insere login e senha
2. Sistema rejeita usuários (credenciais inválidos)

## UC-02: Usuário master consulta os logs de atividades dos usuários

### Fluxo Principal
1. Usuário master acessa o sistema.
2. Sistema exibe opções de controle.
3. Usuário seleciona “Consultar logs”.
4. Sistema exibe lista de logs filtráveis por data, usuário ou tipo de ação.

### Fluxo Alternativo
1. Não há logs registrados. O sistema exibe a mensagem: “Nenhuma atividade encontrada”.

## UC-03: Usuário chama elevador

### Fluxo Principal
1. Usuário pressiona botão de chamada no andar desejado.
2. Sistema identifica o elevador mais próximo disponível.
3. Elevador se desloca até o andar.
4. Sistema acende indicador luminoso “Elevador vindo”.

### Fluxo Alternativo
1. Todos os elevadores ocupados. O sistema exibe “Aguarde”.

## UC-04: Usuário seleciona o destino

### Fluxo Principal
1. Usuário entra no elevador e seleciona andar.
2. Sistema registra o destino.
3. Elevador inicia movimento e mostra andar atual e destino.

### Fluxo Alternativo
1. Andar VIP e usuário não autorizado, acesso negado, mensagem no painel.

## UC-05: Elevadores deslocam ao térreo (segurança de incêndio)
1. Elevadores cancelam o trajeto atual
2. Elevadores se deslocam para o térreo
3. Elevadores abrem a porta
4. Elevadores permanecem parados

## UC-06: Usuário master gerencia conjunto de andares por elevador

### Fluxo Principal
1. Usuário master acessa “Configuração de elevadores”.
2. Seleciona elevador.
3. Define faixa de andares atendidos.
4. Sistema salva alterações.

### Fluxo Alternativo
1. Andar fora do limite permitido. O sistema exibe erro.

## UC-07: Elevador pausa o funcionamento (Segurança de carga)

### Fluxo Principal
1. Painel emite aviso de carga excedida
3. Portas se abrem
3. Elevador permanece parado enquanto o limite de carga é excedido

## UC-08: Elevador desloca ao andar mais próximo

### Fluxo Principal
1. Elevador cancela o trajeto
2. Elevador se desloca ao andar mais próximo
3. Portas se abrem e permanecem até a saída de todos os passageiros
4. Portas se fecham
