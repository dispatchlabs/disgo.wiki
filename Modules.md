Modules "building blocks" that integrate with Disgo implement the interface IService located in the [disgo_commons](https://github.com/dispatchlabs/disgo_commons repository. 

- IService
~~~
type IService interface {
    Name() string
    IsRunning() bool
    Register(listener *net.Listener)
    Go(waitGroup *sync.WaitGroup)
}