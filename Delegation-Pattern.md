## Hello WackyCodes!

Official Documentation [here](https://play.kotlinlang.org/byExample/07_Delegation/01_delegationPattern)

## Delegation Pattern
Check below code on kotlin Playground [here](https://pl.kotl.in/HjUP9JQ6y)

```
/**
 * Sample Code By WackyCodes!
 */

interface Base {
    fun print(){
        println("Hello World!")
    }
}

// implement Base interface by BaseImpl
class BaseImpl(val x: Int) : Base {
    override fun print() { println(x) }
}

// implement Base interface by BaseImpl
class BaseImpl2(val x: Int) : Base {
//     We are going to skip overridding the print() function,
//     Since we create it's body in the interface
//     
//     override fun print() { println(x) }
}

// implement Base interface By Derived && 
// It's take Base interface as an arg in the constructor
class Derived(b: Base) : Base by b // Delegation

class DerivedNew(val s:String, x:Int ) : Base by BaseImpl(x) // Delegation

fun main() {
    val b = BaseImpl2(110)
    val c = BaseImpl( 19 )
    Derived(b).print()
    val d = Derived( c )
    d.print()
    
    // Creating New 
    val dNew = DerivedNew( "WackyCodes!", 2 )
    dNew.print()
    println( dNew.s )
    
}
```
Check below Diagram to understand above code!

![Delegation Pattern](https://lh3.googleusercontent.com/pw/AM-JKLXQ9QujjgxQ9ZBFCcN8ildBFs1URyo8h6BHWSDFt18GPjSPrDbMIto5Z5707WiQA7JT6K_bVbuXLqyXv0fh3GaK3zWte-fPd-Uc8LGHHrWY5w-C8wSGMyDl_cU-swbsXMv_g-4FMz2vJNuAzouHiqgj=w499-h629-no)

* The diagram is designed by [https://app.diagrams.net/](https://app.diagrams.net/)
