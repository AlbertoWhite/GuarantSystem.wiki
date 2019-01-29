
![Diagram](https://github.com/AlbertoWhite/GuarantSystem/blob/develop/blockchain/Diagram.png)

```
Data types:
- address - address in blockchain
- address (private) - address that is not accessible via API
- string - text data
- uint - unsigned integer (positive integers)
- uint (time) - number of seconds from 01.01.1970 (standard way of keeping track of time)
- Status
  - Normal
  - On Service
  - Defected
  - Returned
- Action
  - Creation
  - Transfer
  - Changed Owner
  - Service
  - Return
```

```
contract Item {
- id              (address)       - address of this contract
- ownerID         (address)       - private address of the owner of the item
- serial          (string)        - serial number of the item
- info            (string)        - information about the item (model, characteristics, etc.)
- manufacturerID  (address)       - address of the manufacturer's contract
- vendorID        (address)       - address of the vendor's contract
- created         (uint (time))   - time of creation of the item
- warrantyPeriod  (uint (time))   - warranty duration
- warrantyTerms   (string)        - terms (conditions) of the warranty for the item
- activated       (uint (time))   - time of activation of the warranty
- status          (Status)        - status of the item
- history         ([Action])      - history of the item

- constructor (string serial, string info, uint warrantyPeriod, string warrantyTerms)
  - Constructs the contract with given serial number, information about the item, warranty period and warranty terms of the item
  - Sets the address of the creator as manufacturerID upon creation

- changeOwner (address)
  - Can only be completed with both sides consent
  - Tries to change owner of the item

- log (Action)
  - logs action in the history
  - changes status of the item based on the last action
}
```

```
contract Manufacturer {
- id                     (address)            - address of the contract
- ownerID                (address (private))  - private address of the manufacturer
- name                   (string)             - Name of the manufacturer
- physicalAddress        (string)             - Physical address of the manufacturer
- registrationNumber     (string)             - Registration number of the manufacturer
- vendors                ([address])          - vendors that are in partnership
- serviceCenters         ([address])          - service centers that are in partnership
- pendingVendors         ([address])          - vendors that request partnership
- serviceCentersVendors  ([address])          - service centers that request partnership
- pendingItems           ([address])          - items that are not yet sold

- constructor (string name, string physicalAddress, string registrationNumber)
  - Constructs the contract with given name, physical address and registration number of the manufacturer
  - Sets the address of the creator as ownerID upon creation

- createItem (string serial, string info, uint warrantyPeriod, string warrantyTerms)
  - Can be applied only by the manufacturer
  - Creates item contract with given serial, info, warranty period and warranty terms
  - Appends address of the created item to pendingItems[]

- addVendor (address vendor)
  - Can be applied only by the manufacturer
  - Tries to make a partnership with given vendor

- removeVendor (address vendor)
  - Can be applied only by the manufacturer or partnered vendor
  - Removes given vendor from this contract's vendors[]
  - Removes this contract's id from vendor's manufacturers[]

- addServiceCenter (address serviceCenter)
  - Can be applied only by the manufacturer
  - Tries to make a partnership with given service center

- removeServiceCenter (address serviceCenter)
  - Can be applied only by the manufacturer or partnered service center
  - Removes given service center from this contract's serviceCenters[]
  - Removes this contract's id from service center's manufacturers[]

- toVendor (address vendor, address item)
  - Can only be applied by the manufacturer
  - Tries to transfer given item to given vendor
  - Sets sellerID of the item to the address of the vendor
}
```

```
contract Vendor {
- id                      (address)             - address of the contract
- ownerID                 (address (private))   - private address of the vendor
- name                    (string)              - Name of the vendor
- physicalAddress         (string)              - Physical address of the vendor
- registrationNumber      (string)              - Registration number of the vendor
- manufacturers           ([address])           - manufacturers that are in partnership
- pendingManufacturers    ([address])           - manufacturers that request partnership
- pendingItems            ([address])           - items that are not yet sold

- constructor (string name, string physicalAddress, string registrationNumber)
  - Constructs the contract with given name, physical address and registration number of the vendor
  - Sets the address of the creator as ownerID upon creation

- addManufacturer (address manufacturer)
  - Can be applied only by the vendor
  - Tries to make a partnership with given manufacturer

- removeManufacturer (address manufacturer)
  - Can be applied only by the vendor or partnered manufacturer
  - Removes given manufacturer from this contract's manufacturers[]
  - Removes this contract's id from manufacturer's vendors[]

- fromManufacturer (address manufacturer, address item)
  - Can only be applied by the vendor
  - Tries to recieve given item by the given manufacturer
}
```

```
contract ServiceCenter {
- id                      (address)             - address of the contract
- ownerID                 (address (private))   - private address of the service center
- name                    (string)              - Name of the service center
- physicalAddress         (string)              - Physical address of the service center
- registrationNumber      (string)              - Registration number of the service center
- manufacturers           ([address])           - manufacturers that are in partnership
- pendingManufacturers    ([address])           - manufacturers that request partnership
- pendingItems            ([address])           - items that are not yet processed

- constructor (string name, string physicalAddress, string registrationNumber)
  - Constructs the contract with given name, physical address and registration number of the service center
  - Sets the address of the creator as ownerID upon creation

- addManufacturer (address manufacturer)
  - Can only be applied by the service center
  - Tries to make a partnership with given manufacturer

- removeManufacturer (address manufacturer)
  -
  - Removes given manufacturer from this contract's manufacturers[]
  - Removes this contract's id from manufacturer's serviceCenters[]

- array of requests
 mapping(address => address) product - сопоставление адресу владельца его продукта

1. constructor - принимает имя сц (nameArg - memory string), физическое имя (physicalAddressArg - string memory), регистрационный номер (registrationNumberArg - string memory ) и заполняет соответствующие поля;

2. function addManufacturer - принимает адрес пр-ля (m - address) - если находит его в массиве pendingManufacturersБ то удаляет его оттуда и добавляет в массив  manufacturers. Обращается к версии контракта Manufacturer и вызывает функцию receiveServiceCenter;

3. function receiveManufacturer - принимает адрес (m - address) - если не находит адрес в массиве pendingManufacturers добавляет его туда;

4. function removeManufacturer - принимает адрес пр-ля (m - address) - если находит его в массиве manufacturers, то удаляет оттуда, обращается в контракту Manufacturer и вызывает функцию removeServiceCenter;

5. function putRequest - принимает адрес владельца(_owner - address), адрес техники ( _item - address) - если не находит адрес владельца в списке, заносит его туда и присваивает данному владельцу адрес техники.
}
```

```
contract User {
- id                      (address)             - address of the contract
- ownerID                 (address (private))   - private address of the user
- array of offers
mapping (address => address) offerToOwner - сопоставление адресу владельца его продукта

1. constructor - ничего не принимает, заполняет поле owner;

2. function buy - принимает адрес товара(_item - address), адрес владельца(owner-address) - вызывает контракт Item и обращается к функции newOwner;

3. function present - принимает адрес товара(_item - address), адрес будущего владельца (_newOwner - address), проверят, что обращающийся к функции - владелец контракта, вызывает контракт Item и обращается к функции newOwner;

4. function sell - принимает адрес товара (_item - address), принимает адрес нового владельца (_newOwner - address )-проверят, что обращающийся к функции - владелец контракта, если_newOwner находится в массиве offers и нужный товар ему сопоставлен, то удаляет сопоставление и элемент массива, обращается к контракту Item и вызывает newOwner;

5. function Offer - принимает адрес нового владельца (_newOwner - address), принимает адрес товара (_item - address) - обращается к контракту User и вызывает функцию addOffer;

6. function addOffer - принимает адрес товара (_item - address ) - добавляет в массив offers  и присваивает ему адрес товара

7. function addRequest - принимает адрес сц (_SC - address), адрес товара (_item - address ) - обращается к контракту ServiceCenter и вызывает функцию putRequest;
}
```
