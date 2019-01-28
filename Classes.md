![Диаграмма](https://github.com/AlbertoWhite/GuarantSystem/blob/develop/blockchain/Diagram.png)

contract item {
- S[]
- M[]
- SC[]
- () createCS 
- () createS
- () createM
- () constructor(listOfM[])
}


Guarantee
{
	- id
	-срок
	-info
	-serialNumber
	-created
	-производитель
	-activationDate
	-владелец
	-history[Action]
	-status: enum (norm, брак, returned, снят с гарантии)
	() setOwner(newOwner) {}
	() pushToHistory(Action) {}
	() activate ()
	() constructor (срок гарантии, info, manufacturer)
	() setSeller(sellerId)
	() read () -> JSON
	() возвратХороший - обнуляется владелец
	() возвратПоБраку  - ставит статус=брак
}


Customer {
- id
}

Seller {
 	- id
}

Manufacturer {
- id
- () createGuarantee
}

ServiceCenter {
- id
- listOfM[M]
- addM(manufacturer)
}

Типы действий
- сдача в сервис
- забрал из сервиса
- действие сервиса
	