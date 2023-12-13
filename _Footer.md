# EngSoft1

## 1.1 Resumo do Projeto (Descrição textual)

O projeto consiste no desenvolvimento de um sistema de compra e venda de AUTOS. O sistema é dividido em duas partes: a compra pode ser realizada totalmente online, através da escolha do AUTO e pagamento online, ou presencialmente em uma revenda.

## 1.2 Plataforma de Desenvolvimento

As tecnologias para o desenvolvimento do sistema podem incluir:

- Linguagens de programação: Dependendo da escolha de tecnologia, como Java, Python, ou outra.
- Banco de dados: MySQL, PostgreSQL ou outro sistema de gerenciamento de banco de dados.
- Frameworks: Pode ser usado um framework de desenvolvimento web, como Django ou Spring Boot.
- Ambiente de desenvolvimento: Um ambiente de desenvolvimento integrado (IDE) compatível com as linguagens de programação escolhidas.



## 1.3 Plataforma de Operação

Os clientes podem utilizar o sistema em diferentes plataformas:

- Presencial: Para a compra do AUTO no balcão de atendimento da empresa.
- Online: Através de um aplicativo para dispositivos móveis ou uma interface web para a compra de autos.

## 1.5.1 Modos de Operação

O sistema oferece dois modos de operação principais:

- Presencial: Os clientes compram da empresa com o auxílio de um atendente.
- Online: Os clientes usam um aplicativo para dispositivos móveis ou uma interface web para compras e negociações de forma digital.

## 1.6 Funções do Produto

Principais funções do sistema:

### Presencial

- R1.1 - Verificar a disponibilidade de carros a seu gosto.
- R1.2 - Efetuar pagamento: O cliente paga pelo auto em dinheiro, cartão, transferência ou financiamento bancário ao atendente.

### Online

- R2.1 - Abrir o aplicativo: O cliente acessa o aplicativo usando suas credenciais.
- R2.2 - Logar com seus dados: O cliente faz login com seus dados pessoais.
- R2.3 - Procurar o carro desejado e verificar disponibilidade.
- R2.4 - Informar o meio de pagamento e proposta de valor.
- R2.5 - Efetuar pagamento: O cliente paga digitalmente por meio de PIX, cartão, transferência ou financiamento bancário.

## 1.7 Características dos Usuários

Os principais grupos de usuários esperados para o sistema incluem:

- Atendente: Responsável por auxiliar os clientes na compra de AUTOS presencialmente.
- Cliente: Pessoas que desejam adquirir o AUTO.

Nível de Instrução: Varia, dependendo do cliente ou atendente.
Proficiência em Informática: Varia de acordo com o usuário, mas é esperado um nível básico a avançado de proficiência para o uso do sistema, dependendo da ação (presencial ou digital).

## 2.2.1 Diagramas de Casos de Uso (Modelo UML de Casos de Uso)

![Diagrama de Casos de Uso](https://github.com/Putzz2/EngSoft1/assets/126510497/d9cd41e9-3c62-4a6c-a298-83945fda14bf)

**Descrição dos Casos de Uso:**

1. **Seleção de Autos:**
   - Ator: Cliente
   - Fluxo Principal:
      - O cliente pesquisa veículos por marca, modelo, ano, etc.
      - O cliente visualiza detalhes e imagens dos veículos.
   - Fluxo Alternativo: 
      - Nenhum veículo encontrado.

2. **Processo de Compra:**
   - Ator: Cliente
   - Fluxo Principal:
      - O cliente escolhe a opção de compra online.
      - Seleção de opções de financiamento.
      - Integração de métodos de pagamento online.
   - Fluxo Alternativo: 
      - Transação não concluída.

3. **Entrega ou Retirada:**
   - Ator: Cliente
   - Fluxo Principal:
      - O cliente escolhe entre entrega ou retirada.
      - Opções de agendamento são disponibilizadas.
   - Fluxo Alternativo: 
      - Nenhuma opção de agendamento disponível.

4. **Agendamento de Visita:**
   - Ator: Cliente
   - Fluxo Principal:
      - Cliente agenda visita presencial à revenda.
      - Possibilidade de test drive e inspeção física.
   - Fluxo Alternativo: 
      - Visita não confirmada.

5. **Atendimento na Revenda:**
   - Ator: Equipe de Vendas
   - Fluxo Principal:
      - Equipe auxilia o cliente na escolha e compra.
      - Oferta de opções de financiamento e pagamento.
   - Fluxo Alternativo: 
      - Cliente não satisfeito com atendimento.

6. **Documentação e Transação:**
   - Ator: Equipe de Vendas
   - Fluxo Principal:
      - Coleta de documentos necessários para a transação.
      - Processo de pagamento e formalização da compra.
   - Fluxo Alternativo: 
      - Documentação incompleta.

**Observações:**
- As linhas contínuas representam o fluxo principal.
- As linhas tracejadas representam fluxos alternativos ou excepcionais.
- Os atores estão destacados no topo.
- Cada caso de uso está numerado e tem uma breve descrição associada.

## 2.2.2 Fluxos dos Casos de Uso (Casos de Uso Expandidos e Diagramas de Atividades)

![Fluxos dos Casos de Uso](https://github.com/Putzz2/EngSoft1/assets/126510497/6d979001-3462-4675-afc2-ef9545ab37b5)

Cliente chega à loja e solicita um veículo dentro de uma faixa de preço específica. O atendente apresenta todas as opções disponíveis na faixa de preço desejada e aguarda a escolha do cliente. O atendente então elabora um contrato de venda do carro, entrega-o ao cliente e, após a assinatura do contrato por parte do cliente, conclui a transação com o pagamento do valor do automóvel e a transferência dos documentos.

**Ator:**
- Cliente
- Atendente

**Ações:**
1. Cliente chega à loja e solicita um veículo dentro de uma faixa de preço específica.
2. Atendente apresenta todas as opções disponíveis na faixa de preço desejada e aguarda a escolha do cliente.
3. Atendente elabora contrato de venda.
4. Atendente entregacontrato ao cliente.
5. Cliente examina e assina o contrato.
6. Atendente conclui a transação.
7. Cliente paga o valor do veículo.
8. Atendente inicia transferência de documentos.

# 2.4 Objetos/Classes

## 2.4.1 Modelo Conceitual/Classes de Análise/Modelo de Domínio

Nesta seção, exploraremos o modelo conceitual do sistema de venda de AUTOS, identificando as principais classes, associações, nomes das associações, multiplicidades e atributos.

![hLN1Rjim3BtdAmIVjWKfjgiFGxi60teOMg1RxupD6CGaqQCaRzYmVn-TE7BYD442p9V05Fdu-CJdt8O84fEpirbb8GJpJ26YWtjshS0B-XhkKcJpPsRqcHloL178cxUbwPZgsTzTtRqbz167n8NnxB0qpr78DqD8OSbEOX4jhjaVfivDY-57eW3oWbGboo4tt9uBWgNV85kQZzwInsDETr](https://github.com/Putzz2/EngSoft1/assets/126510497/1984ea2d-e950-4883-9f22-cff1dcb475f0)


@startuml

class SistemaCompraVendaAuto {
    + iniciar(): void
}

class Cliente {
    - nome: String
    - email: String
    - telefone: String
    + pesquisarVeiculos(): void
    + realizarCompraOnline(): void
}

class Atendente {
    - nome: String
    + auxiliarClienteCompra(): void
    + elaborarContrato(): void
    + concluirTransacao(): void
}

class Veiculo {
    - marca: String
    - modelo: String
    - ano: int
    - preco: Double
}

class Transacao {
    - data: Date
    - valor: Double
    - status: String
}

class PlataformaDesenvolvimento {
    - linguagemProgramacao: String
    - bancoDados: String
    - framework: String
    - ambienteDesenvolvimento: String
}

class PlataformaOperacao {
    - presencial: Boolean
    - online: Boolean
}

class ModoOperacao {
    - presencial: Boolean
    - online: Boolean
}

class FuncaoProduto {
    - descricao: String
}

class CaracteristicasUsuarios {
    - gruposUsuarios: String
    - nivelInstrucao: String
    - proficienciaInformatica: String
}

SistemaCompraVendaAuto "1" -- "1..*" Cliente : utiliza >
SistemaCompraVendaAuto "1" -- "1..*" Atendente : utiliza >
Cliente "1" -- "0..*" Veiculo : possui >
Atendente "1" -- "0..*" Veiculo : vende >
Atendente "1" -- "0..*" Transacao : registra >
SistemaCompraVendaAuto "1" -- "1" PlataformaDesenvolvimento : utiliza >
SistemaCompraVendaAuto "1" -- "1" PlataformaOperacao : utiliza >
SistemaCompraVendaAuto "1" -- "1" ModoOperacao : oferece >
SistemaCompraVendaAuto "1" -- "1..*" FuncaoProduto : oferece >
SistemaCompraVendaAuto "1" -- "1" CaracteristicasUsuarios : possui >

@enduml

## 3 Análise de UCP

| Passo 1: Cálculo do UAW (Unadjusted Actor Weight) | |
|---|---|
| Ator Simples: Interage através de uma interface gráfica (UAW = 3) | |
| Ator Médio: Outro sistema acessado interagindo através da rede (UAW = 2) | |
| Total UAW = 3 (Ator Simples) + 2 (Ator Médio) = 5 | |

| Passo 2: Cálculo do UUCW (Unadjusted Use Case Weight) | |
|---|---|
| Caso de Uso Simples: Tem até 3 transações, envolve menos de 5 entidades (UUCW = 5) | |
| Caso de Uso Médio: Tem de 4 a 7 transações, envolve de 5 a 10 entidades (UUCW = 10) | |
| Total UUCW = 5 (Caso de Uso Simples) + 10 (Caso de Uso Médio) = 15 | |

| Passo 3: Cálculo do UUCP (Unadjusted Use Case Points) | |
|---|---|
| UUCP = UAW + UUCW = 5 (UAW) + 15 (UUCW) = 20 | |

| Calculando Fatores de Ajuste: | |
|---|---|
| T1 Sistema distribuído: 3 | |
| T2 Tempo de resposta: 4 | |
| ... (outras linhas de fatores técnicos) | |
| Total Fatores Técnicos = 38 | |
| ... (outras linhas de fatores de ambiente) | |
| Total Fatores de Ambiente = 24 | |

| Passo 5: Cálculo do TCF (Technical Complexity Factor) | |
|---|---|
| TCF = 1.22 | |

| Passo 7: Cálculo do ECF (Environmental Complexity Factor) | |
|---|---|
| ECF = 0.68 | |

| Passo 8: Cálculo dos UCP (Use Case Points) | |
|---|---|
| UCP = 16.5 | |

| Passo 9: Cálculo do tempo de trabalho estimado: | |
|---|---|
| Tempo Estimado = 330 horas | |

| Custo de Desenvolvimento | |
|---|---|
| Custo de Desenvolvimento = R$ 49,500,00 | |
