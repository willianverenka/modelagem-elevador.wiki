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

* UC-02: Usuário master consulta os logs de atividades dos usuários
* UC-03: Usuário chama elevador
* UC-04: Usuário seleciona o destino
* UC-05: Usuário consulta a posição e o destino do elevador (interno)
* UC-06: Usuário master gerencia conjunto de andares por elevador
* UC-07: Usuário consulta a direção e a posição do elevador (externo)

```mermaid

classDiagram
direction TB
    class Elevador {
	    +andarAtual : string
        +andarDeDestino : string
        +conjuntoDeAndaresAtendidos : int[]
        +destinos : int[] 
        +pesoAtual : int
        +verificarPeso()
        +calcularProximoAndar()
        +removerAndarDestino()
        +abrirPorta()
        +fecharPorta()
    }

    class Andares{
        +andaresCadastrados : Dicionario<int, booleano>
        +andarEhVip(numeroAndar)

    }

    class Biometria{
        +usuarioReconhecido : bool
        +usuarioTemPermissao : bool
        +dadosBiometricos : string
        +escanearFace(dadosBiometricos)
    }

    class Usuario{
        +nome : string
        +dadosBiometricos : string
        +usuarioVip : boolean
        +autenticarUsuario(dadosBiometricos)
    }

    class UsuarioMaster{
        -usuarios : Usuario[]
    }

```