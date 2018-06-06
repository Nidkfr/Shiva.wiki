# Service Container:

Shiva implement a IOC generic. We may create a custom version for IOC of market like _simpleinjector_, _ninject_,ect...

* functionnality:
   * Register Type
   * Register Type Initializer 
   * Register Factory
   * Register scope : Transient , singleton

we are made simple injector implementation.

Exemple:


```cs

using SimpleInjector;
using Shiva.Core.Ioc;

var instance = new SimpleInjectorServiceContainer(new Container());
instance.Register<ILogManager, Log4NetLogManager>();

```

___[go to home...](https://github.com/Nidkfr/Shiva/wiki)___