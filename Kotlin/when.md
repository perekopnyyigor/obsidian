---
sr-due: 2026-12-27
sr-interval: 10
sr-ease: 270
---
### пример

```kotlin
val a = 20;
    when(a){
        10 -> println("a = 10")
    	20 -> println("a = 20")   
    }
```
### С использованием else
```kotlin
val a = 30
    
	when(a){
    10 -> println("a = 10")
    20 -> println("a = 20")
    else -> println("неопределенное значение")
```
### Проверить диапазон

```kotlin
val a:Int = 15;
    when(a){
        in 0..10 -> println("a в диапазоне от 0 до 9")
        in 10..19 -> println("a в диапазоне от 10 до 19")
        in 20..29 -> println("a в диапазоне от 20 до 29")
    }
```
#review