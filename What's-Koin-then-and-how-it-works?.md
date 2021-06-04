<p align="center">
  <img src="https://github.com/devrath/didactic-di-koin/blob/main/assets/koindi.png">
</p>

* Koin is a service locator rather than a dependency injection. 
* Koin utilizes the power of kotlin. By Kotlin's delegation system for providing the dependencies.
* In dagger the dagger generates the code for dependencies.
* In Koin we use a method called inject() then later which uses Koilin's lazy delegation. 
* Kotlin's lazy delegation allows you to instantiate a property when it's first used, so if you declare a variable, and use lazy delegation to initialize it, and never use the variable, at runtime, the variable will never be initialized.
* So, what happens with Koin's inject() delegation, is that the class asks for the dependency when it needs at the runtime and then, in turn, Koin searches if you mentioned how to create that dependency in a Koin module, provides the dependency if you did, or throws a RuntimeException if you didn't (there's a solution for that though).

