#### Basics

The process of trading/exchanging is abstructed by `message.TradeMessage` and  `message.TradeNegotiation`.

Each instance of `message.TradeNegotiation` contains IDs of the two parties on the table, items they would like to offer and their demand from the counterparty.

An Agent can use `ItemType` and `MinValue` fields of `TradeDemand` to specify what it want from counter party.

#### Example

The following digram illustrasts a trade between `Agent 1` and `Agent 2`.

```mermaid
sequenceDiagram
		autonumber
		
    participant Agent 1
    participant Infrastructure
    participant Agent 2
    
    Agent 1 ->> Agent 2 : message.TradeRequest
    Agent 2 ->> Agent 1 : message.TradeBargain
    Agent 1 ->> Agent 2 : message.TradeBargain
    Agent 2 ->> Agent 1 : message.TradeAccept
```

#### Breakdown of trade stage

To prevent agent from tampering with trades, message flow is separated into two domains where agents use `message.TradeMessage` to tell infra how they would like to modify a trade, and    infra uses `message.TradeNegotiation` to inform any ongoing trade. 

1. At start of each round, a trade info will be sent to each agent with its tradeable items and its ongoing trade negotiations.
2. Before timeout of each round, a agent can only send back one message to main thread. This message can be a `TradeRequest` to start a new trade or a `TradeResponse` to one of its ongoing trade negotiations.
3. At the end of each round, main thread updates ongoing negotiations between agents,
   1. validate items involved in each negotiation
   2. filter out expired trades, and make involved items available for their owner to trade in next round
   3. filter out rejected trades, and make involved items available for their owner to trade in next round
   4. execute accepted trades, and make involved items available for their new owner to trade in next round

```mermaid
sequenceDiagram
    participant Agent 1
    participant Infra
    participant Agent 2
    
    loop Every Round
      par Infra to Agent 1
      Infra   ->> Agent 1 : message.TradeInfo
      Agent 1 ->> Infra   : message.TradeMessage
      and Infra to Agent 2
      Infra   ->> Agent 2 : message.TradeInfo
      Agent 2 ->> Infra   : message.TradeMessage
      end
		end
```

#### Termination Conditions

A trade will be terminated if any of the three condition is satisfied:

1. round limit is reached, each `message.TradeNegotiation` has an associated `roundNum` field which increments for each round.
2. One party decide to reject this trade.
3. One party decide to accept the trade after two rounds, i.e. after both parties had the chance to make offer and demand.

#### Validation via infrastructure

Infrastructure does the following checks to make sure fair trading

1. Check the ownship of any offered item
2. Check no expired negotiation is still on the table
3. Check both parties had the chance to make offer and demand