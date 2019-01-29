![Diagram](https://github.com/AlbertoWhite/GuarantSystem/blob/develop/blockchain/Diagram.png)

Data types:
- address - address in the blockchain
- address (private) - address that is not accessible via API
- string - text data
- uint - unsigned integer (positive integers)
- uint (time) - number of seconds from 01.01.1970 (standard way of keeping track of the time)

```
contract Item {
- id              (address)      - address of the contract
- ownerID         (address)      - private address of the owner of the item
- serial          (string)       - serial number of the item
- info            (string)       - information about the item (model, characteristics, etc.)
- manufacturerID  (address)      - address of the manufacturer's contract
- vendorID        (address)      - address of the vendor's contract
- created         (uint (time))  - time of creation of the item
- warrantyPeriod  (uint (time))  - warranty duration
- warrantyTerms   (string)       - terms (conditions) of the warranty for the item
- activated       (uint (time))  - time of activation of the warranty
- status          (Status)       - status of the item
- history         ([Action])     - history of the item

- constructor (string serial, string info, uint warrantyPeriod, string warrantyTerms)
  - Constructor of the contract
  - Accepts serial number (string), information about the item (string), warranty period (uint (time)), warranty terms (string)
  - Sets the address of the sender of the transaction as manufacturerID upon creation

- newOwner - принимает адрес (owner - address) - присваивает адрес полю OwnerID    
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
- pendingServiceCenters  ([address])          - service centers that request partnership
- pendingItems           ([address])          - items that are not yet sold

1. constructor - принимает имя пр-ля(nameArg - string), физ-кий адрес(physicalAddressArg - string memory), регистрационный номер(registrationNumberArg - string)  и заполняет соответствующие поля;

2. function createItem - принимает серийный номер(serialArg - string memory), информацию о товаре(infoArg-string memory), гарантийный период(warrantyPeriodArg - uint), условия гарантии(warrantyTermsArg - string memory). Создает версию контракта Item и добавляет его адрес в массив pendingItems;

3. function addVendor - принимает адрес магазина (V - address) - добавляет его в массив vendors, если находит адрес в массиве pendingVendors. Создает версию контракта Vendor и вызывает функцию receiveManufacturer;

4. function receiveVendor - принимает адрес магазина (V - address) - добавляет его в массив pendingVendors, если его там нет;

5. function removeVendor - принимает адрес магазина (V - address) - пробегает массив vendors, если находит магазин с адресом v удаляет из списка и вызывает функцию removeManifacture в контракте по этому же адресу;

6. function addServiceCenter - принимает адрес сц (sc - address) - если находит адрес в массиве pendingServiceCenters, удаляет его и добавляет в массив serviceCenters. Создает версию контракта serviceCenter и вызывает его функцию -receiveManufacturer;

7. function recieveServiceCenter - принимает адрес (sc - address) - если не находит адрес в массиве pendingServiceCenters, добавляет его;

8. function removeServiceCenter - принимает адрес (sc - address) - если находит адрес в массиве serviceCenters, удаляет его, вызывает версию контракта ServiceCenter и обращается removeManufacturer.
}
```

```
contract Vendor {
 - address of contract (id)
 - address of owner (ownerID)
 - name (name)
 - physicalAddress (physicalAddress)
 - registration number (registrationNumber)
 - array of manufacturers
 - array of pendingManufacturers
 
1. constructor - принимает имя магазина(nameArg - string memory), физический адрес (physicalAddressArg - string memory), регистрационный номер(registrationNumberArg - string memory) и заполняет соответствующие поля.

2. function addManufacturer - принимает адрес пр-ля (m - address) - если находит адрес в массиве pendingManufacturers, удаляет его, вызывает версию контракта Manufacturer и обращается к функции receiveVendor;

3. function receiveManufacturer - принимает адрес пр-ля (m - address) - если не находит адрес в массиве pendingManufacturers, добавляет его туда;

4. function removeManufacturer - принимает адрес пр-ля (m - address) - если находит адрес в массиве  manufacturers, удаляет его оттуда, вызывает контракт Manufacturer и обращается к функции removeVendor(id);
}
```

```     
contract ServiceCenter {
- address of contract (id)
- address of owner (ownerID)
- name (name)
- physical address (physicalAddress)
- registration number (registrationNumber)
- array of manufacturers
- array of pendingManufacturers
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
-  address of contract (id)
-  address of owner (owner)
-  array of offers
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