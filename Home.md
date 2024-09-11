## Welcome to the CPPToolkit wiki!

Here, you will find all the deepest secrets of the library.

## Synchronous IO

The methods for synchronous IO management rely on the `handle` class.

### Handle

The `handle` class is where all IO starts.

**`handle(handleType ht=HT_SERIAL)`**

Sets the internal properties to zero except the `type` property which is set to `ht`. The default value is `HT_SERIAL` but is subject to change.

**`~handle()`**

Frees any associated memory and closes the file descriptor

**`virtual inline int setBlocking(bool block)`**

Determines whether the descriptor is in blocking (true) or non-blocking (false) mode. All descriptors are blocking by default
and so the `block` parameter has not default.

**`virtual inline int address(u8 addr)`**

This function uses `ioctl` to set the address of a slave on an I2C/TwoWire bus. Addresses can be manually set using the first byte of a `read`/`write` call but this function allows cleaner user-level code.

**`virtual inline int open(const char *px,u32 flags=0)`**

This function opens a file descriptor. The method used to `open` the descriptor depends on the `type` parameter provided at construction. It may be using:

- `open`
- `epoll_create`
- `inotify_init`
- `socket`

After checking for errors, it will change settings on the descriptor according to the flags.

**`virtual inline void close()`**

Closes the descriptor

**`virtual inline int read(void *buf,int len)`**

Reads `len` bytes from the descriptor and places it into the buffer pointed to by `buf`

**`virtual inline int write(const void *buf,int len)`**

Writes `len` bytes to the descriptor.

**`virtual inline int transfer(void *in,const void *out,int len)`**

This function is only used for SPI (Serial Peripheral Interface) communication. SPI is bi-directional with a single clock so bytes are read and written at the same time.

**`virtual inline int listen(int port)`**

This function is only used for Socket (Network IO) communication and directly calls the BSD `listen` function.

**`virtual inline handle accept(struct sockaddr* addr,int *size)`**

This function is only used for Socket (Network IO) communication and directly calls the BSD `accept` function. It returns an initialized `handle` with the type `HT_SOCKET`.

**`virtual inline int bind(const char localAddress="127.0.0.1")`**

This function is only used for Socket (Network IO) communication and directly calls the BSD `bind` function.

**`virtual inline int connect(const char *remoteAddress,int port)`**

This function is only used for Socket (Network IO) communication and uses the `connect` function.

**`virtual inline buffer<u8>* readin()`**

Read in all available data on the descriptor and place it into a buffer object which will be returned.

**`virtual inline int available()`**

Determine the amount of bytes available to be read on the descriptor. This uses an `ioctl`.

**`virtual inline s64 size()`**

Determine the amount of bytes available to be read on the descriptor. This uses `fstat`

**`virtual inline s64 preallocate(s64 s)`**

Uses `fallocate64` to preallocate a number of bytes on the specific descriptor. 

**`virtual handle add_watch(u32 flags=(IN_CREATE,IN_DELETE,IN_MODIFY ))`**

Creates a file system watcher using inotify subsystem

**`virtual inline int rem_watch(const handle& h)`**

Destroys a file system watcher using inotify subsystem

## Asynchronous IO