Attributes
---------------------------------------
- name:       string
- id:         int
- expiration: Date
- totalSpent: float
- type:       MemberType
- next:       Basic*

Methods
----------------------------------------
+ SetName(aName: string)
+ SetId(anId: int)
+ SetExpiration(aDate: Date)
+ SetTotalSpent(anAmount: float)
+ SetMemberType(aType: MemberType)
+ SetNext(ptr: Basic*)
+ GetName():       string
+ GetId():         int
+ GetExpiration(): Date
+ GetTotalSpent(): float
+ GetMemberType(): MemberType
+ GetNext():       Basic*