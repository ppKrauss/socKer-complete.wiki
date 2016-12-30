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

## Agent-relationships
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

And 

![](https://yuml.me/414cd342)

```
[AgentRelation]1---*[RelatContactPoint]

[RelatContactPoint]^---isa[RPlacePoint]
[RelatContactPoint]^---isa[RTelcomPoint]

[RTelcomPoint]*----1[Telcom]
[RPlacePoint|info]*----1[Place]
```