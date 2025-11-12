# Casos de uso

![Diagrama sem nome](https://github.com/user-attachments/assets/94d7065e-ccce-4355-be33-bb470ba7205a)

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
2. Cancela o trajeto do elevador
3. Portas se abrem
3. Elevador permanece parado enquanto o limite de carga é excedido

## UC-08: Elevador desloca ao andar mais próximo

### Fluxo Principal
1. Elevador cancela o trajeto
2. Elevador se desloca ao andar mais próximo
3. Portas se abrem e permanecem até a saída de todos os passageiros
4. Portas se fecham

# Diagrama de Classes

```mermaid

classDiagram
direction TB
    class Elevador {
	    +andarAtual : string
        +andarDeDestino : string
        +conjuntoDeAndaresAtendidos : int[]
        +situacaoDeEmergencia : booolean
        +destinos : int[] 
        +direcao : string
        +estado : string
        +verificarPeso()
        +adicionarAndarDestino(andar)
        +calcularProximoAndar()
        +chegouNoAndarDestino()
        +removerAndarDestino()
        +abrirPorta()
        +fecharPorta()
    }

    class Andares{
        +andaresCadastrados : Dicionario<int, boolean>
        +andarEhVip(numeroAndar)
        +cadastrarAndar(numeroAndar, ehVip)

    }

    class Biometria{
        +usuarioReconhecido : boolean
        +usuarioTemPermissao : boolean
        +dadosBiometricos : string
        +escanearFace(dadosBiometricos)
        +validarAcesso(usuario)
    }

    class Usuario{
        +nome : string
        +dadosBiometricos : string
        +usuarioVip : boolean
        +autenticarUsuario(dadosBiometricos)
    }

    class UsuarioMaster{
        -usuarios : Usuario[]
        +adicionarUsuario(usuario)
        +removerUsuario(usuario)
        +alterarPermissao(usuario, permissao)
        +consultarLogs()
    }

class Log {
    +id : int
    +dataHora : datetime
    +usuario : string
    +acao : string
    +descricao : string
    +registrarAcao(usuario, acao, descricao)
    +mostrarLogs()
}

class PainelExterno {
    -elevador : Elevador
    +solicitaElevador()
    +exibePosicaoDoElevador()
}

class PainelInterno {
    -elevador : Elevador
    +selecionaAndarDestino()
    +exibeDestino()
    +exibePosicaoDoElevador()
}

class Sensores {
    - pesoAtual : int
    - pesoMaximo: int
    - situacaoDeIncendio: boolean
    - situacaoDeEmergenciaGenerica: boolean
    + executaProtocoloDeEmergencia(protocolo)
}


UsuarioMaster --> Log : consulta
Usuario --> Log : gera
Usuario --> Biometria : autentica com
Biometria --> Elevador : autoriza uso
Elevador --> Andares : acessa andares

```

# Diagrama de Estados

## Elevador

<img width="790" height="306" alt="image" src="https://github.com/user-attachments/assets/cc85d251-1f4e-423b-af2a-7ba0eb9b074e" />

## Biometria

<img width="617" height="293" alt="image" src="https://github.com/user-attachments/assets/13e73647-3b6a-4e15-a6c5-f791232f42da" />

## Usuario

Não possui diagrama de estados pois:

 * Representa dados estáticos de uma pessoa (nome, biometria, se é VIP etc.).
 * Não tem um ciclo de vida com estados mutáveis — o usuário não “muda de estado”, ele apenas é consultado ou autenticado.
 * Motivo: É uma classe essencialmente de entidade, não de comportamento dinâmico.

## Usuario Master

Não possui diagrama de estados pois:

* Atua mais como um controlador ou gestor de usuários, executando ações pontuais: adicionar, remover, alterar permissões, consultar logs.
* Essas ações não representam uma sequência de estados, mas apenas operações independentes.
* Motivo: Não há uma transição de “estados internos” — o objeto só executa funções administrativas.

## Log

Não possui diagrama de estados pois:

* Armazena registros de eventos (quem fez o quê, quando e onde).
* Cada log é um dado imutável, criado uma vez e nunca mais muda de estado.
* Motivo: Não há comportamento dinâmico — o log não evolui, apenas é persistido e consultado.

## Andares

Não possui diagrama de estados pois:

* Contém apenas informações estruturais (quais andares existem, quais são VIP etc.).
* Não muda de estado ao longo do tempo, apenas é consultada ou atualizada quando um novo andar é cadastrado.
* Motivo: Atua como estrutura de dados, sem comportamento que justifique um diagrama de estados.