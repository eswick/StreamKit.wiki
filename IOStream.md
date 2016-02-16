# IOStream

IOStream is a general-use class that allows you to interface with Unix file descriptors.

## Example:
```swift
var stdin = IOStream(fileDescriptor: STDIN_FILENO, canWrite: false)
```

IOStream.swift offers 3 default preconfigured IOStreams: `stdin`, `stdout`, and `stderr`. 