# Introduction

This page outlines how agents can be implemented. Agent implementations are stored in `pkg/infra/game/agent`. Here an example agent file `random.go` can be found which implements `RandomAgent`. This guide will walk through the steps of implementing `RandomAgent` from scratch - the same principles can be applied to your own agents but with custom logic.

# Creating an agent

## Setup

1. Create a go file with a name that makes sense, i.e. the name of your agent: `random.go`
2. Add `package agent` at the start of your file
3. Import any files you need - these are explained here (TODO). As a minimum you should have:
```go
import (
	"github.com/benbjohnson/immutable"
	"infra/game/commons"
	"infra/game/decision"
	"infra/game/message"
	"infra/game/state"
	"infra/logging"
)
```
4. Create a struct for your agent. This implments `agent.Strategy`. _Private variables should be stored in this struct._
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
Every level the agents must decide what `FightAction` they want to take. This type is defined in `pkg/infra/decision/decision.go`. They have to choose between `Attack`, `Defend`, `Cower` or `Undecided`. Most of the logic should be in a method called `HandleFightMessage` that for `RandomAgent` would have this signature:
```go
func (r RandomAgent) HandleFightMessage(m message.TaggedMessage, view *state.View, agent BaseAgent, log *immutable.Map[commons.ID, decision.FightAction]) decision.FightAction {}
```
If the agent hasn't decided what it should do yet, it should return `decision.Undecided`, and if it has then it can return one of the other decisions. An example implementation for `RandomAgent` looks like this:
```go
func (r RandomAgent) HandleFightMessage(m message.TaggedMessage, view *state.View, agent BaseAgent, log *immutable.Map[commons.ID, decision.FightAction]) decision.FightAction {
	fight := rand.Intn(3)
	switch fight {
	case 0:
		agent.log(logging.Trace, logging.LogField{"bravery": r.bravery}, "Cowering")
		return decision.Cower
	case 1:
		return decision.Attack
	default:
		return decision.Defend
	}
}

```

In the case that an agent hasn't decided yet and the game has decided it's time for the round to end, the `Default()` method will be called. **Do not return `decision.Undecided` from here (likely to be fixed soon).** For example:
```go
func (r RandomAgent) Default() decision.FightAction {
	return decision.Cower
}
```

### Loot
TODO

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
2. We now need to tell the gmae how many agents of each type in `InitAgentMap` it should spawn in the game. This is done from the `.env` file in the root of the repo. Add a line that has the following format `AGENT_${NAME_IN_InitAgentMap}_QUANTITY=${X}` - replacing the '${}' with your values - for example: `AGENT_RANDOM_QUANTITY=100`
