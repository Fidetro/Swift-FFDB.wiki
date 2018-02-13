SwiftFFDB implementation of model binding based on the Codable protocol of Swift 4

create Person table model would you look like this:
```
struct Person:FFObject {

    var primaryID: Int64?
    var name : String?
    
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