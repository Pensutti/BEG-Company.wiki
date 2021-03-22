<ul>
<li> Autor: Guilherme Heitor Alvarenga Pensutti</li>
<li> TIA: 4192170-4</li>
</ul>

***

## Visão do Administrador
<table>
        <tr>
            <td>Identificador</td>
            <td>US02</td>
        </tr>
        <tr>
            <td>Nome</td>
            <td>Conceder acesso ao cliente.</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Administrador do sistema.</td>
        </tr>
        <tr>
            <td>Sumário</td>
            <td>Conceder ao cliente o acesso às ferramentas da plataforma.</td>
        </tr>
        <tr>
            <td>Complexidade</td>
            <td>Alto</td>
        </tr>
        <tr>
            <td>Pré-Condições</td>
            <td>Cadastro e pagamento do plano devidamente realizados.</td>
        </tr>
        <tr>
            <td>Pós-Condição</td>
            <td>Armazenamento de dados da loja no sistema e acesso as ferramentas entregue ao cliente.</td>
        </tr>
        <tr>
            <td>Pontos de Inclusão</td>
            <td>N/A</td>
        </tr>
        <tr>
            <td>Pontos de Extensão</td>
            <td>N/A</td>
        </tr>
</table>

***

## Fluxo Principal
<table>
        <tr>
            <td>Ações do Ator</td>
            <td>Ações do Sistema</td>
        </tr>
        <tr>
            <td></td>
            <td>1) Sistema envia informações cadastradas (nome, e-mail, CPF, data de aniversário) e confirmação de pagamento/forma de pagamento ao administrador.</td>
        </tr>
        <tr>
            <td>2) Administrador entra no sistema da plataforma e analisa os dados recebidos por ele.</td>
            <td></td>
        </tr>
        <tr>
            <td>3) Administrador aprova cadastro do cliente (loja) e concede acesso às ferramentas/recursos da plataforma.</td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td>4) Sistema encaminha e-mail ao usuário (cliente), informando a aprovação de cadastro e acesso às ferramentas/recursos da plataforma.</td>
        </tr>
        <tr>
            <td></td>
            <td>5) Sistema confirma o envio do e-mail ao administrador.</td>
        </tr>
</table>

***

## Fluxo Alternativo

<table>
        <tr>
            <td>Ações do Ator</td>
            <td>Ações do Sistema</td>
        </tr>
        <tr>
            <td>1) Cliente solicita recuperação de senha.</td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td>2) Sistema recebe solicitação e envia um e-mail ao usuário com as instruções.</td>
        </tr>
        <tr>
            <td>3) Cliente segue instruções recebidas, inserindo a nova seja desejada e confirma.</td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td>4) Sistema valida senha inserida, recebe e armazena no banco de dados.</td>
        </tr>
</table>

***

## Pré-Condição:

### Descrição: 
Para a liberação do acesso às ferramentas e recursos da plataforma ser aprovada, o cliente (usuário) deve realizar devidamente o cadastro de seus dados e o pagamento do plano solicitado para sua loja.

***

## Pós-Condição:

### Descrição: 
Após processos realizados, o sistema deve ter permitido o acesso do cliente às ferramentas e recursos da plataforma, o informando por e-mail sobre a liberação de seu acesso.

***
## Informações Gerais:

<ul>
    <li>Nome: Conceder acesso ao cliente.</li>
    <li>Atores Envolvidos: Administrador</li>
    <li>Descrição: Administrador verifica e libera acesso do cliente (usuário) às ferramentas/recursos da plataforma.</li>
</ul>

***

## Diagrama

Coming soon :)