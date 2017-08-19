# Transaction

_Transaction_ is an abstract class extended by all classes used to receive, send, refund and review transaction. It's extends the _Api_ class and holds the properties required by all types of transaction.

The following classes extends and use the _Transaction_ class extensively.
- [Pay][]
- [ReceiveMoney][]
- [SendMoney][]
- [Refund][]

[Config]: wiki/Config
[Pay]: wiki/Pay
[ReceiveMoney]: wiki/ReceiveMoney
[SendMoney]: wiki/SendMoney
[Refund]: wiki/Refund