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
    +exibeAlertaPeso()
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
PainelExterno --> Elevador : solicita
PainelInterno --> Elevador: controla
Sensores --> Elevador: monitoram

```