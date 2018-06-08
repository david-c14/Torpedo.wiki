# TEXT protocol

The TEXT protocol has a payload which is simply a UTF-8 character string.

### Sending

You can send TEXT protocol messages using a RawOutputPort or a TextOutputPort
```
    Torpedo::RawOutputPort outPort = Torpedo::RawOutputPort(module, OUTPUT_TOR);
    std::string app = std::string("TEXT");
    std::string message = std::string("This is the payload");

    // use either of these send methods
    outPort.send(app, message);
    // or
    outPort.appId(app);
    outPort.send(message);
```
or
```
    Torpedo::TextOutputPort outPort = Torpedo::TextOutputPort(module, OUTPUT_TOR);
    std::string message = std::string("This is the payload");

    outPort.send(message);
```

### Receiving

You can receive TEXT protocol messages using either a RawInputPort or a TextInputPort
```
    void RawInputPort::received(std::string appId, std::string message);
    void TextInputPort::received(std::string message);
```