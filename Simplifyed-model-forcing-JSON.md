
[![](https://yuml.me/44d93b7d)](https://yuml.me/44d93b7d)

LEGEND: _isa_ and _ispart_ in the class-inheritances denotes "is a" and "is part of" forms. A digit after it, as "isa2", is a label for group the childs. The indications "dj" and "ov" in a group, as "isa1dj" indicates that childs are disjoint or overlaped sets. Similarly "of" in cardinality is a label for "participation group", and can be "of1", "of2", "of1dj", "of1ov", etc.

```
[Agent|*agId;agType ENUM;legaltype ENUM;isactive;info JSONb;kx_urn text;kx_name text|isValid();isUnique(kx_urn)]
[ContactThing|*thId;thtype  ENUM;kx_urn text;needComplement;info JSONb|isValid();isUnique(kx_urn)]
[RuleType|legaltype ENUM;iscommutative;valid_pairs array;info JSONb]
[ContactPoint|*id;ismain;info JSONb|isValid();validComplement()]

[Agent]0..1---of1ov *[ContactPoint]
[ContactPoint]^---isa[Ownership]
[ContactPoint]*--->1[ContactThing]

[ContactThing]^---isa2dj[Place]
[ContactThing]^---isa2dj[Telecom]
[Place]0..1---*[ContactThing]

[AgentsRelation|info JSONb|isValid()]*--->1[RuleType]
[Agent]1----*[AgentsRelation]
[Agent]1----*[AgentsRelation]

[AgentsRelation|ruletype_accepts()]0..1---of1ov *[ContactPoint]

[Agent]^---isa1dj[Person]
[Agent]^---isa1dj[Organization]
[Agent]^---isa1dj[Group]
[Agent]^---isa1dj[Robot]

[EnumItem|*id;namespace text;label text;val int;def_url text|isUnique(namespace-val);isUnique(namespace-label)]
[EnumItem]^---isa[RuleType]
```

## Inferences

* Judisdic