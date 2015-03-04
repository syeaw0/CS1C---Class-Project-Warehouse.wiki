>**ITEM**

	/************
	 * Mutators *
	 ************/
	+SetItemName(string) : void
	void SetItemPrice(float thePrice);
	void SetItemQuantity(int theQuantity);
	void SetPurchaseID(int theBuyerID);
	void SetDatePurchased(int day, int month, int year);
	void SetNextItem(Item *itemHead);

	/*************
	 * Accessors *
	 *************/
	string GetName() const;
	float GetPrice() const;
	int GetQuantity() const;
	int GetBuyerID() const;
	Date GetDatePurchased() const;
	Item *GetNextItem() const;