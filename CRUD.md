you can use static method in protocol by CRUD,also `FFDBManager` or SQL class,but you should `FFDBManager` or SQL class handle exceptions.

```
class Person: FFObject {

    var primaryID: Int64?
    var name : String?
    var birthday : Date?
    
    required init() { }
    static func memoryPropertys() -> [String]? { 
        return nil 
    }
    
    static func customColumnsType() -> [String : String]? { 
        return nil 
    }
    
    static func customColumns() -> [String : String]? { 
        return nil 
        }
}
```


## Insert
1. static method
```
    Person.insert(["name","birthday"], values: ["1",Date()])
```
2. instance method
```
    let person7 = Person()
    person7.name = "7"
    person7.insert()
```
## Delete

## Update

## Select