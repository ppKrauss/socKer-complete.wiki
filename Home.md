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

![](https://yuml.me/ed5190c1)

```
[AgentRelation|ruletype_accepts()]1---*[RelatContactPoint]
[RelatContactPoint]^---isa[RPlacePoint]
[RelatContactPoint]^---isa[RTelcomPoint]
[RTelcomPoint]*----1[Telcom]
[RPlacePoint|info]*----1[Place]
```

----

## OLD Agent-relationships
Stores all kind of relations, and offer alternative and/or complementar store for ContantPoint.

![](https://yuml.me/a6e58cfd)

```
[AgentRelation|agAgId;info]*---1[RuleType|agagType;RDF_url;constraints;info]

[Person]1----*[OrgPersRelation]
[Organization]1----*[OrgPersRelation]

[Organization]1----*[OrgOrgRelation]
[Organization]1----*[OrgOrgRelation]

[Agent]1----*[AgAgRelation]
[Agent]1----*[AgAgRelation]

[Person]1----*[PersPersRelation]
[Person]1----*[PersPersRelation]

[AgentRelation]^---[AgAgRelation]

[AgentRelation]^---[PersPersRelation]
[AgentRelation]^---[OrgPersRelation]
[AgentRelation]^---[OrgOrgRelation]
```

