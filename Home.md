yUML scripts

## Main
Store specialized JSON person and organization informations, relating with ContactPoint's.
 
![](https://yuml.me/5308ec31)
 
```
[Agent|agId;agType;status]^---isa[Person|vatID;info|person_valid(vatID)]
[Agent]^---isa[Organization|vatID;info|org_valid(vatID)]
[Agent]1---*[AgentContactPoint|ctId;ismain;isowner]

[AgentContactPoint]^---isa[PlacePoint]
[AgentContactPoint]^---isa[TelcomPoint]

[TelcomPoint]*----1[Telcom|ttype;tvalue|valid()]
[PlacePoint|info]*----1[Place|ptype;info|valid()]
```

## Agent-agent relationships

![](https://yuml.me/5656b1e1)

```
[AgentsRelation|info]*---1[RuleType|id;def_url;valid_pairs;iscommutative;info]
[Agent]1----*[AgentsRelation]
[Agent]1----*[AgentsRelation]
```

And 

![](https://yuml.me/b48630a2)

```
[AgentsRelation|ruletype_accepts()]1---*[AgentContactPoint]
```

## Or rewriting for AgentsRelation ##

![](https://yuml.me/07b9ca20)

```
[Agent|agId;agType;status]^---isa[Person|vatID;info|person_valid(vatID)]
[Agent]^---isa[Organization|vatID;info|org_valid(vatID)]

[ContactPoint]^---isa[PlacePoint]
[ContactPoint]^---isa[TelcomPoint]

[ContactPoint]^---isa[AgentPoint]
[ContactPoint]^---isa[RelationPoint]

[TelcomPoint]*----1[Telcom|ttype;tvalue|valid()]
[PlacePoint|info]*----1[Place|ptype;info|valid()]

[AgentsRelation|info]*--->1[RuleType|id;def_url;valid_pairs;iscommutative;info]
[Agent]1----*[AgentsRelation]
[Agent]1----*[AgentsRelation]


[Agent]1---*[AgentPoint|ctId;ismain;isowner]
[AgentsRelation|ruletype_accepts()]1---*[RelationPoint]
```