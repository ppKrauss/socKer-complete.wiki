yUML scripts

## Main
Store specialized JSON person and organization informations, relating with ContactPoint's.
 
![](https://yuml.me/227ac5e6)

LEGEND: _isa_ and _ispart_ in the class-inheritances denotes "is a" and "is part of" forms. A digit after it, as "isa2", is a label for group the childs. The indications "dj" and "ov" in a group, as "isa1dj" indicates that childs are disjoint or overlaped sets. Similarly "of" in cardinality is a label for "participation group", and can be "of1", "of2", "of1dj", "of1ov", etc.

```
[Person|vatID;info|person_valid(vatID)]
[Agent|agId;agType;legaltype;name;status]^---isa1dj[Person]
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

## Agent-agent relationships

![](https://yuml.me/c13464ce)

```
[AgentsRelation|info]*--->1[RuleType|id;def_url;iscommutative;legaltype;valid_pairs;info]
[Agent]1----*[AgentsRelation]
[Agent]1----*[AgentsRelation]
```

And 

![](https://yuml.me/fa4d1bf8)

```
[AgentsRelation|ruletype_accepts()]1---* of1ov[ContactPoint]
```

## Or rewriting full ##

![](https://yuml.me/52c3d326)

```
[Person|vatID;info|person_valid(vatID)]
[Agent|agId;agType;legaltype;name;status]^---isa1dj[Person]
[Agent]^---isa1dj[Organization|vatID;info|org_valid(vatID)]

[Agent]1---* of1ov[ContactPoint|ctId;ismain]

[ContactPoint]^---isa1dj[PlacePoint]
[ContactPoint]^---isa1dj[TelcomPoint]

[TelcomPoint]*----1[Telcom|ttype;tvalue|valid()]
[PlacePoint|info]*----1[Place|ptype;info|valid()]

//
[AgentsRelation|info]*--->1[RuleType|id;def_url;iscommutative;legaltype;valid_pairs;info]
[Agent]1----*[AgentsRelation]
[Agent]1----*[AgentsRelation]

//
[AgentsRelation|ruletype_accepts()]1---* of1ov[ContactPoint]

// optionals
[ContactPoint]^---isa2[Ownership|info]
[Agent]^---isa1dj[Group|urn;info|valid(urn)]
[Agent]^---isa1dj[Robot|urn;info|valid(urn)]
```