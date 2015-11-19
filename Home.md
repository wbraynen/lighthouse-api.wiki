Welcome to the lighthouse-api wiki!

This entry though has nothing to do with lighthouse-api.  It's just my recent notes on Swift vs. Objective C.  Interesting example Nick G. shared with me today of something that's possible in Swift but not in obj-c:

With class functions:
```
class SwiftClass {
    class func fooVoidVoidFunction() {
        print("Hello, World")
    }

    class func someFuncTakingClosure(closure: ()->Void) {
        closure()
    }
}

SwiftClass.someFuncTakingClosure(SwiftClass.fooVoidVoidFunction)
```

Same thing with methods:
```
class SwiftClass {
    func fooVoidVoidFunction() {
        print("Hello, World")
    }

    func someFuncTakingClosure(closure: ()->Void) {
        closure()
    }
}

let x = SwiftClass()

x.someFuncTakingClosure(x.fooVoidVoidFunction)
```