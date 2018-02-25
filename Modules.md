Modules "building blocks" that integrate with Disgo are called services that implement the interface IService located in the [disgo_commons](https://github.com/dispatchlabs/disgo_commons) repo. 

# IService interface
~~~go
// IService
type IService interface {
    Name() string
    IsRunning() bool
    Go(waitGroup *sync.WaitGroup)
}
~~~

- Name() returns the name of the service
- IsRunning() returns if the service is still running
- Go(waitGroup *sync.WaitGroup) is the main entry point of the service


# Sample Implementation:
The following is a shell implementation of the [DAPoS service](https://github.com/dispatchlabs/dapos):

~~~go
package core

import (
	"sync"
	log "github.com/sirupsen/logrus"
)

// DAPoSService
type DAPoSService struct {
	running bool
}

// NewDAPoSService
func NewDAPoSService() *DAPoSService {
	return &DAPoSService{
		running: false,
	}
}

// Init
func (daposService *DAPoSService) Init() {
	log.WithFields(log.Fields{
		"method": "DAPoSService.Init",
	}).Info("init...")
}

// Name
func (daposService *DAPoSService) Name() string {
	return "DAPoSService"
}

// IsRunning
func (daposService *DAPoSService) IsRunning() bool {
	return daposService.running
}

// Go
func (daposService *DAPoSService) Go(waitGroup *sync.WaitGroup) {
	daposService.running = true
}


~~~