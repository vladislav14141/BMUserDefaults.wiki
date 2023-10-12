BMUserDefaults is userDefaults wrapper. Allow to store, retrieve and observing values in userDefaults. 

## Save objects using variable: 
`BMDefaults(.key) private var myValue: Bool?`
`myValue = true`
`print(myValue)`

## Save objects without variable:
`BMDefaults(.key).setValue(true)`
`let value = BMDefaults(.key).getValue()`

## Observing objects variable using Combine:
`BMDefaults(.key) private var myValue: Bool?`
`$myValue.sink {`
    `print($0)`
`}`

## Remove all stored values:
`BMDefaults.removeAll()`

## Save codable models:
`BMDefaultsCodable(.key) private var myValue: User?`
`myValue = User(name: "Anton")`
`print(myValue)`
`$myValue.sink {`
    `print($0)`
`}`