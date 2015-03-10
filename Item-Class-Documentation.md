>**ITEM**

```
	-itemName : string
	-itemPrice : float
	-itemQuantity : int
	-buyerID : int
	-purchaseDate : Date
	-nextItem :Item
	----------
	+SetItemName(newName : string)
	+SetItemPrice(thePrice : float);
	+SetItemQuantity(theQuantity : int);
	+SetPurchaseID(theBuyerID : int);
	+SetDatePurchased(day : int, month : int, year : int);
	+SetNextItem(itemHead : Item);
	+GetName() : string
	+GetPrice() : float
	+GetQuantity() : int
	+GetBuyerID() : int
	+GetDatePurchased()  : Date
	+GetNextItem() : Item

```