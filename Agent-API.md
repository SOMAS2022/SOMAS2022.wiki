# Introduction

This page outlines how agents can be implemented. Agent implementations are stored in `pkg/infra/game/agent`. Here an example agent file `random.go` can be found which implements `RandomAgent`. This guide will walk through the steps of implementing `RandomAgent` from scratch - the same principles can be applied to your own agents but with custom logic.

# Creating an agent

An agent implements the stategy interface. This interface contains several methods that will be run on different message types and within these methods agents can send messages to other agents. Messages are split into two types "InfoMessages" and "RequestMessages". The methods that process incoming RequestMessages must return the specified InfoMessage response. The FightRoundStartMessage is sent to an agent at the start of the round with pointers to the current previous round info which can be stored by the agent, when this message is received the "ProcessStartOfRound" method in Stategy is called. 

Agents can send messages to other agents within the methods used to process received messages. This can be done by using the "baseAgent.sendBlockingMessage" method. All messages sent are given a unique UUID automatically, however, messages sent in response to request messages are given the same UUID as the sent message and so can be matched by the receiver of the response to the original request. 

## Setup

1. Create a go file with a name that makes sense, i.e. the name of your agent: `random.go`
2. Add `package strategy` at the start of your file
3. Import any files you need - these are explained here (TODO). As a minimum you should have:
```go
import (
	"github.com/benbjohnson/immutable"
	"infra/game/commons"
	"infra/game/decision"
	"infra/game/message"
	"infra/game/state"
        "infra/game/agent"
        "infra/game/strategy"
	"infra/logging"
)
```
4. Create a struct for your agent. This implments `stategy.Strategy`. _Private variables should be stored in this struct._
```go
type RandomAgent struct {
	bravery int
}
```
5. Create a constructor for your agent type. This can be used to initialise any variables in your agent struct and should return a reference to the agent strategy.
```go
func NewRandomAgent() *RandomAgent {
	return &RandomAgent{bravery: 0}
}
```

## Tips and Tricks
A few tips and tricks that might not be immediately obvious.
### Logging
Each agent has access to a `log` method that must be used for logging. For example if `r` is an instance of `RandomAgent`, the logging method can accessed at `r.BaseAgent.log()`. It takes 3 parameters: `loggingLevel`, `loggingFields` and a message.  
For the logging level, only `logging.Trace` or `logging.Debug` should be used for agent development. Run the game with `make runDebug` to see these logs. Fields to be logged can be provided in key, value pairs in a `logging.LogField{}` object. The message is just a string. For example:
```go
r.BaseAgent.log(logging.Trace, logging.LogField{"bravery": r.bravery}, "Cowering")
```
### Access to states and logs
For game integrity, agents only have access to 'views' of the game state/logs. This is to prevent agents from changing them. This includes immutable maps which can't be accessed directly but values can be retrieved with the `.Get()` method.

## Game Stages
**This is subject to change and should be updated when loot and governance are added**
### Fight Decisions
Every level the agents must decide what `FightAction` they want to take. This type is defined in `pkg/infra/decision/decision.go`. They have to choose between `Attack`, `Defend`, `Cower` or `Undecided`. Most of the logic should be in a method called `GenerateActionDecision`. This method is called once every time a message is processed by an agent and once an agent has made a decision it can no longer change its mind.

If the agent hasn't decided what it should do yet, it should return `decision.Undecided`, and if it has then it can return one of the other decisions.


### Loot
Three types of equipment can be obtained from the loot,
1. potion for health point and stamina
2. shield for bonus defense
3. weapon for bonus attack

Each agent can have 1 potion, 1 shield and 1 weapon in effect, and it can have the rest of its equipment store in inventory (limitless capacity).

When loot allocation takes place, 
1. a list of all available equipment $L$ will be broadcast to all agents  
2. agents can ask for equipments in $L$
3. when there are clashes between agents:
   1. clashes are solved by the leader, if the current leader has the power to override loot allocation
   2. clashes are solved randomly otherwise

### Governance
TODO

## Adding your agent to the game 
Once your agent is ready to be implemented in the game, perform the following steps to integrate your agents into the game:
1. In `pkg/infra/main.go`, update `InitAgentMap` to include the name of your agent (you can make this up) and the constructor for your agent like so:
```go
var InitAgentMap = map[commons.ID]agent.Strategy{
	"RANDOM": agent.NewRandomAgent(),
}
```
2. We now need to tell the game how many agents of each type in `InitAgentMap` it should spawn in the game. This is done from the `.env` file in the root of the repo. Add a line that has the following format `AGENT_${NAME_IN_InitAgentMap}_QUANTITY=${X}` - replacing the '${}' with your values - for example: `AGENT_RANDOM_QUANTITY=100`

# Experiments

You can perform experiments in your own team where only your own agents play against one another, without being affected by other teams agents. You can choose to run the game as is, or modify some of the game rules (eg allocation or initial health etc) if you wish. Feel free to copy the `infra/teams/team0/` folder into your own teamX folder and start experimenting from there.

You would need to also look at the file `infra/game/stages/stages.go` and add to the switch statements to call your own functions.

## Creating your own agent map

For your team experiments you might want to create your map of agent strategies in your own team folder to avoid issues with merging or keeping local copies of the main file.

An example of this is shown in `infra/teams/team0/init.go`

```go
/**
 * This is an example of a private experiment:
 *
 * Try running this several times (set `MODE=0` in .env) and observe the final levels reached.
 * Now uncomment the "DefensiveAgent" amd comment out the "AggressiveAgent", what differences
 * do you observe?
 */
var InitAgentMap = map[commons.ID]agent.Strategy{
	"RANDOM":          agent.NewRandomAgent(),
	"AggressiveAgent": NewProbabilisticAgent(0.1, 0.8, 0.1),
	//	"DefensiveAgent": NewProbabilisticAgent(0.1, 0.8, 0.1),
	"CowardlyAgent": NewProbabilisticAgent(0.9, 0.05, 0.05),
}
```

## Changing behavior of current stages

In `infra/game/stages/stages.go`, there are functions that can be overwritten for your team to perform experiments with different default behaviors. An example is shown where an imaginary `Team 0` has chosen to specialise both the `AgentLootDecisions()` and `AgentFightDecisions()` function.

At the top of this file we see the `mode` variable declared and later used to select with function to call during runtime. In the example below a speciaL function belonging to team 0, `t0.AllDefend(agents)` is called when `mode` is `"0"`. 

```go
func AgentFightDecisions(state *state.View, agents map[commons.ID]agent.Agent, previousDecisions immutable.Map[commons.ID, decision.FightAction], channelsMap map[commons.ID]chan message.TaggedMessage) map[commons.ID]decision.FightAction {
	switch Mode {
	case "0":
		//? Not necessary to use all function arguments
		return t0.AllDefend(agents)
	default:
		return fight.AgentFightDecisions(state, agents, previousDecisions, channelsMap)
	}
}
```

`t0` was declared in the import at the top of the file, where you would need to add you own imports:
```go
import(
...
	t0 "infra/teams/team0"
)
```
and the `mode` string is set in the `.env` file:
```bash
MODE=0
```
If you need to specialize more functions than those listed here please create an issue in github, or create a PR if you are able to implement one.
