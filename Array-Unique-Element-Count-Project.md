```swift 
import UIKit

extension Array where Element: Comparable {
    
    func countUniqueElements() -> Int {
        let sorted = self.sorted(by: <)
        
        // tuple:
        // first item is the element most recently inspected (Element? type so .none can be specified)
        // second item is current count of unique elements
        let start: (Element?, Int) = (.none, 0)
        // Note: option-click on .none above in Xcode to see how it is defined
        
        let result = sorted.reduce(start) {
            (previousResult, currentElement) in
            var uniqueCount = previousResult.1
            if (previousResult.0 != currentElement) {
                uniqueCount += 1
            }
            return((currentElement, uniqueCount))
        }
        return result.1
    }
}

let values = [-1, -4, 0, 4, 34, 5, 0, -1, -1, -4, 0, 5]
let uniqueValuesCount = values.countUniqueElements()
print(uniqueValuesCount)

let strings = ["hi", "hello", "hey", "hello", "hi", "hey", "hi", "hello"]
let uniqueStringsCount = strings.countUniqueElements()
print(uniqueStringsCount)

let doubleValues = [2.5, 3.2, 1.5, 2.75, 1.5, 3.2, 4.6]
let uniqueDoublesCount = doubleValues.countUniqueElements()
print(uniqueDoublesCount)

