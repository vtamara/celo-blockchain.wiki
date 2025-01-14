Running

```
% gmake
....
env GO111MODULE=on go run build/ci.go install ./cmd/geth                                                                                                        
>>> /usr/local/go/bin/go build -ldflags -X main.gitCommit=72f15f4a7093786a92c65da2abac7085c8091438 -X main.gitDate=20241206 -extldflags -pthread -trimpath -v -o /home/vtamara/comp/go/celo-blockchain/build/bin/geth ./cmd/geth                                                                                                
github.com/celo-org/celo-bls-go/bls                                                                                                                             github.com/celo-org/celo-bls-go/bls: build constraints exclude all Go files in /home/vtamara/go/pkg/mod/github.com/celo-org/celo-bls-go@v0.3.4/bls
# github.com/karalabe/usb               
In file included from ../../../go/pkg/mod/github.com/karalabe/usb@v0.0.0-20190919080040-51dc0efba356/raw_errors.go:22:
../../../go/pkg/mod/github.com/karalabe/usb@v0.0.0-20190919080040-51dc0efba356/./libusb/libusb/libusb.h:1807:67: warning: declaration of 'struct timeval' will n
ot be visible outside of this function [-Wvisibility]
In file included from ../../../go/pkg/mod/github.com/karalabe/usb@v0.0.0-20190919080040-51dc0efba356/raw_errors.go:22:                                   [0/441]../../../go/pkg/mod/github.com/karalabe/usb@v0.0.0-20190919080040-51dc0efba356/./libusb/libusb/libusb.h:1807:67: warning: declaration of 'struct timeval' will n
ot be visible outside of this function [-Wvisibility]                                                                                                           ../../../go/pkg/mod/github.com/karalabe/usb@v0.0.0-20190919080040-51dc0efba356/./libusb/libusb/libusb.h:1810:9: warning: declaration of 'struct timeval' will no
t be visible outside of this function [-Wvisibility]                                                                                                            ../../../go/pkg/mod/github.com/karalabe/usb@v0.0.0-20190919080040-51dc0efba356/./libusb/libusb/libusb.h:1812:9: warning: declaration of 'struct timeval' will no
t be visible outside of this function [-Wvisibility]                                                                                                            ../../../go/pkg/mod/github.com/karalabe/usb@v0.0.0-20190919080040-51dc0efba356/./libusb/libusb/libusb.h:1816:9: warning: declaration of 'struct timeval' will no
t be visible outside of this function [-Wvisibility]                                                                                                            ../../../go/pkg/mod/github.com/karalabe/usb@v0.0.0-20190919080040-51dc0efba356/./libusb/libusb/libusb.h:1819:9: warning: declaration of 'struct timeval' will no
t be visible outside of this function [-Wvisibility]                                                                                                            
# gopkg.in/olebedev/go-duktape.v3       
In file included from _cgo_export.c:4:                                                                                                                          
debugger.go:23:13: warning: unused function '_duk_debugger_attach' [-Wunused-function]
# gopkg.in/olebedev/go-duktape.v3                                                                                                                               
duk_js_compiler.c:5570:13: warning: variable 'num_stmts' set but not used [-Wunused-but-set-variable]                                                           util.go:46: Command failed "/usr/local/go/bin/go build -ldflags -X main.gitCommit=72f15f4a7093786a92c65da2abac7085c8091438 -X main.gitDate=20241206 -extldflags 
-pthread -trimpath -v -o /home/vtamara/comp/go/celo-blockchain/build/bin/geth ./cmd/geth", err: "exit status 1"                                                 util.go:47: Command failed "/usr/local/go/bin/go build -ldflags -X main.gitCommit=72f15f4a7093786a92c65da2abac7085c8091438 -X main.gitDate=20241206 -extldflags 
-pthread -trimpath -v -o /home/vtamara/comp/go/celo-blockchain/build/bin/geth ./cmd/geth", err: "exit status 1"
exit status 1                                                                                                                                                   
gmake: *** [Makefile:44: geth] Error 1
```
