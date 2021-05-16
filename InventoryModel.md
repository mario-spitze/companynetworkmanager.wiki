The inventory should manage two scopes.
1. Management of equipment to be used on a singe workplace or by a customer. You can see with hardware is used by a customer and the history.
2. Management of the stock in the IT department. You can see where the equipment was bought, manage feedback and  how many there is.

HardwareType
> are category's like in a shop. For example Keyboard, Notebooks, Display, ....

Article
> are explicit Models of Hardware with some property's.

Equipment
> are single instances of a model. Every equipment instance can be a touchable thing, identified by a SN and/or a inventory number.

To have a better performance and not the maximum possible amount of data, some equipment's not have a singe line per peace in the database. The article will have a flag to manage the possible logical path.

Customer
> can be a internal or external user with will get a peace of Hardware.

Workplace
> will be a place at a specific location where equipment is placed.