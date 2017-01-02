yUML scripts

## Main
Store specialized JSON person and organization informations, relating with ContactPoint's.
 
![](https://yuml.me/227ac5e6)

LEGEND: _isa_ and _ispart_ in the class-inheritances denotes "is a" and "is part of" forms. A digit after it, as "isa2", is a label for group the childs. The indications "dj" and "ov" in a group, as "isa1dj" indicates that childs are disjoint or overlaped sets. Similarly "of" in cardinality is a label for "participation group", and can be "of1", "of2", "of1dj", "of1ov", etc.

```
[Agent|agId;agType;legaltype;name;status]^---isa1dj[Person|vatID;info|person_valid(vatID)]
[Agent]^---isa1dj[Organization|vatID;info|org_valid(vatID)]

[Agent]1---* of1ov[ContactPoint|ctId;ismain]

[ContactPoint]^---isa1dj[PlacePoint]
[ContactPoint]^---isa1dj[TelcomPoint]

[TelcomPoint]*----1[Telcom|ttype;tvalue|valid()]
[PlacePoint|info]*----1[Place|ptype;info|valid()]

// optionals
[ContactPoint]^---isa2[Ownership|info]
[Agent]^---isa1dj[Group|urn;info|valid(urn)]
[Agent]^---isa1dj[Robot|urn;info|valid(urn)]
```

And can add optionals,

```
[Agent]^---isa1dj[Group|urn;info]
[Agent]^---isa1dj[Robot|urn;info]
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

![](https://yuml.me/220b81bf)

```
// primary
[Agent|agId;agType;legaltype;name;status]^---isa1dj[Person|vatID;info|person_valid(vatID)]
[Agent]^---isa1dj[Organization|vatID;info|org_valid(vatID)]
[Agent]^---isa1dj[Group|urn;info]
[Agent]^---isa1dj[Robot|urn;info]

[Agent]1---* of1ov[ContactPoint|ctId;ismain]

[ContactPoint]^---isa1dj[PlacePoint]
[ContactPoint]^---isa1dj[TelcomPoint]
[ContactPoint]^---isa2[Ownership|info]

[TelcomPoint]*----1[Telcom|ttype;tvalue|valid()]
[PlacePoint|info]*----1[Place|ptype;info|valid()]

// secondary
[AgentsRelation|info]*--->1[RuleType|id;def_url;valid_pairs;iscommutative;legaltype;info]
[Agent]1----*[AgentsRelation]
[Agent]1----*[AgentsRelation]

[AgentsRelation|ruletype_accepts()]1---* of1ov[ContactPoint]
```