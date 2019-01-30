```
Data types:
- address - address in blockchain
- address (private) - address that is not accessible via API
- string - text data
- uint - unsigned integer (positive integers)
- uint (time) - number of seconds from 01.01.1970 (standard way of keeping track of time)
- enum ContractType
  - NON_AUTHORIZED
  - ITEM
  - USER
  - MANUFACTURER
  - VENDOR
  - SERVICE_CENTER
- enum Status
  - Normal
  - On Service
  - Defected
  - Returned
- enum Action
  - Creation
  - Transfer
  - Changed Owner
  - Service
  - Return
```

```
contract Main {
- registerUser (address owner) -> address user
  - Creates User contract, sets it's ownerID
  - Returns contract's address

- registerManufacturer (address ownerID, string name, string physicalAddress, string registrationNumber) -> address manufacturer
  - Creates Manufacturer contract, sets it's ownerID
  - Fills name, physicalAddress and registrationNumber of the contract
  - Returns contract's address

- registerVendor (address ownerID, string name, string physicalAddress, string registrationNumber) -> address vendor
  - Creates Vendor contract, sets it's ownerID
  - Fills name, physicalAddress and registrationNumber of the contract
  - Returns contract's address

- registerServiceCenter (address ownerID, string name, string physicalAddress, string registrationNumber) -> address serviceCenter
  - Creates ServiceCenter contract, sets it's ownerID
  - Fills name, physicalAddress and registrationNumber of the contract
  - Returns contract's address
}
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
  - Requests change of the owner of the item

- log (Action)
  - logs action in the history
  - changes status of the item based on the last action
}
```

```
contract Manufacturer {
- id                      (address)             - address of the contract
- ownerID                 (address (private))   - private address of the manufacturer
- name                    (string)              - Name of the manufacturer
- physicalAddress         (string)              - Physical address of the manufacturer
- registrationNumber      (string)              - Registration number of the manufacturer
- vendors                 ([address])           - vendors that are in partnership
- serviceCenters          ([address])           - service centers that are in partnership
- receivedPatnerships     ([address])           - vendors and service centers that requested partnership
- requestedPatnerships    ([address])           - vendors and service centers that were requested partnership
- pendingItems            ([address])           - items that are not yet sold

- constructor (address owner, string name, string physicalAddress, string registrationNumber)
  - Constructs the contract with given owner, name, physical address and registration number of the manufacturer
  - Sets the address of the creator as ownerID upon creation

- createItem (string serial, string info, uint warrantyPeriod, string warrantyTerms) -> address item
  - Can be applied only by the owner
  - Creates item contract with given serial, info, warranty period and warranty terms
  - Appends address of the created item to pendingItems[]
  - Returns item's address

- requestPartnership (address partner)

- acceptPartnership (address partner)

- declinePartnership (address partner)

- revertPartnership (address partner)

- cancelPartnership (address partner)

- toVendor (address vendor, address item)
  - Can only be applied by the manufacturer
  - Requests a transfer of given item to given vendor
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
- receivedPatnerships     ([address])           - manufacturers that requested partnership
- requestedPatnerships    ([address])           - manufacterers that were requested partnership
- pendingItems            ([address])           - items that are not yet sold

- constructor (address owner, string name, string physicalAddress, string registrationNumber)
  - Constructs the contract with given owner, name, physical address and registration number of the vendor
  - Sets the address of the creator as ownerID upon creation

- requestPartnership (address partner)

- acceptPartnership (address partner)

- declinePartnership (address partner)

- revertPartnership (address partner)

- cancelPartnership (address partner)

- fromManufacturer (address manufacturer, address item)
  - Can only be applied by the vendor
  - Requests a recieval of given item by the given manufacturer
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
- receivedPatnerships     ([address])           - manufacturers that requested partnership
- requestedPatnerships    ([address])           - manufacterers that were requested partnership
- pendingItems            ([address])           - items that are not yet processed

- constructor (address owner, string name, string physicalAddress, string registrationNumber)
  - Constructs the contract with given owner, name, physical address and registration number of the service center
  - Sets the address of the creator as ownerID upon creation

- requestPartnership (address partner)

- acceptPartnership (address partner)

- declinePartnership (address partner)

- revertPartnership (address partner)

- cancelPartnership (address partner)
}
```
