# Development Background

Umpire has gone through a lot of iterations, and currently exists somewhere between a beta release and v1. While it's not perfect by any means, it does do its job admirably well. It prominently uses the multiprocessing library to create asynchronous tasks, and is able to 

# Base Classes

At the core of Umpire is a concept of a "Module". The Module classes themselves exist in the [MaestroOps repository](https://github.com/Signiant/MaestroOps), though they are currently only used in the Umpire project. Aside from the repository having a terrible name, Modules were incredibly useful in making this project. Modules were created to have a single interface for both synchronous (Module) and asynchronous (AsyncModule) jobs. 

## Module

Here is the current definition of the base class, Module.

```
class Module(object)
    def __init__(ioc=None)
    def getObject(name)
    def getObjectInstance(name)
    def run(kwargs={})
    def start(kwargs={})
    def help()
```

Where the methods provide the following functionality:

| Method | Description |
| --- | --- |
| \_\_init\_\_ | Takes an ObjectContainer (defined in MaestroOps) as a parameter, which is an semi-IoC container type instance and should contain all the Module types used within the application. |
| getObject | Takes a Module's id, and will return the instance of that object. Useful for singletons. (Not implemented) |
| getObjectInstance | Takes a Module's id, and will return a *new* instance of that object. |
| run | Takes a set of kwargs as parameters, and runs the task. This is the main method of a Module. Do not call this method directly, call start(). |
| start | Calls run(). |

## AsyncModule

The AsyncModule class has an interface very similar to Module, with a few key differences: 

| Method | Description |
| --- | --- |
| finish | The callback method of start(). Extracts the result from the "run" method, and will set the "result" member. If "run" produced an exception, it will set "result" to None and "exception" to the instance of the exception. This method can be overridden to add or change functionality. |
| log | Takes a string, and by default logs to stderr. It uses a thread-safe logger. |
| start | Takes a set of kwargs, like it's superclass method. Creates a non-daemonized task, and begins the "run" method. It also sets the AsyncModule's state to RUNNING. | 

It also features a few internal methods that set the state and format the exceptions to allow them to be returned to the calling process. These methods are lightweight and documented within the source code.

# Cache

## Layout

## Lockfiles (.umplock)

## Info files (.umpinfo)

# The Future

# Design Problems 

## Inter-dependencies
It has quite a few interdependencies, and a switch to using dependency injection is planned, and is evident in some parts of the code, though far from complete.

In addition to the dependency relationship problem, there's also a problem 