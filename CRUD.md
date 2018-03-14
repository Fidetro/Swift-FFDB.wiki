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
3. FFDBManager
```
        do{
            let person = Person()
            person7.name = "1"
            try FFDBManager.insert(person)            
            try FFDBManager.insert(Person.self, ["name"], values: ["2"])
        }catch{
            print(error)            
        }
```
## Delete
1. static method
```
    Person.delete(where: "name = ?", values: ["1"])
```
2. instance method
```
     guard let modelList = Person.select() as? [Person]  else {
            XCTFail()
            return
        }
        for model in modelList {
            if model == "1" {
                model.delete()
            }            
        }
```
3. FFDBManager
```
        do{
            try FFDBManager.delete(Person.self, where: "name = ?", values: ["1"])
        }catch{
            print(error)
            XCTFail()
        }
```
## Update
1. static method
```
    Person.update(set: "name = ?", where: "name = ?", values: ["4","2"])
```
2. instance method
```
     guard let modelList = Person.select() as? [Person]  else {
            XCTFail()
            return
        }
        for model in modelList {
            if model == "2" {
                model.name = "4"
                model.update()
            }            
        }
```
3. FFDBManager
```
    do{
        try FFDBManager.update(Person.self, set: "name = ?", where: "name == ?",values:["4","2"])
    }catch{
        print(error)
        XCTFail()
    }
```
## Select  
1. static method
```
    Person.select(where: "name = ?", values: "2")
```
2. FFDBManager
```
    do{
        try FFDBManager.select(Person.self, nil, where: "name = ?", values: ["2"])
    }catch{
        print(error)
        XCTFail()
    }
```