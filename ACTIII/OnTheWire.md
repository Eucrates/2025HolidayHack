<img src="../images/OnTheWireBanner.png"
	alt="On the Wire Banner"
	style="display: block; margin: 0 auto"/>
	
<img src="../images/OnTheWire.png"
	alt="On the Wire"
	style="display: block; margin: 0 auto"/>
	

In this challnege, we need to find a way to obtain the wire data being sent and decode it.  The data is being sent via websockets. 

<img src="../images/OnTheWire1Wire.png"
	alt="1-Wire"
	style="display: block; margin: 0 auto;
	width: 75%; height: auto"/>

We can retrieve these messages with a python client.

```
import asyncio
import json
import websockets

async def receive_messages(endpoint):
    messages = []
    uri = f"wss://signals.holidayhackchallenge.com/wire/{endpoint}"
    async with websockets.connect(uri) as websocket:	# open websocket
        while True:
            message = await websocket.recv()			# receive until stop marker
            message = json.loads(message)
            messages.append(message)
            if 'marker' in message.keys() and message['marker'] == 'stop':
                return messages

if __name__ == "__main__":
    try:
        dq_messages = asyncio.run(receive_messages('dq'))
        for message in dq_messages:
            print(message)
    except KeyboardInterrupt:
        print("Listener stopped.")
    except Exception as e:
        print(f"Listener error: {e}")                                        
```
[MarkosYonamine963](https://gist.github.com/MarcosYonamine963/cc4d9b7d80dc94b34ad8e0d4abeb64e3) provides a detailed description of the 1-Wire protocol.  The DQ data consists of a timing value (t) and voltage (v) which is either a 0 or a 1. It does not use a clock signal, so the bit value is set by how long it is in a given state.  If the duration is 60us, append a 0.  If it's less than 15us, append a 1.  We then transform the bits into bytes and translate them to ASCII. 

Our 1-wire decoder looks like this:

```
import asyncio
import json
import websockets

async def receive_messages(endpoint):
    messages = []
    uri = f"wss://signals.holidayhackchallenge.com/wire/{endpoint}"
    async with websockets.connect(uri) as websocket:
        while True:
            message = await websocket.recv()
            message = json.loads(message)
            messages.append(message)
            if 'marker' in message.keys() and message['marker'] == 'stop':
                return messages

def bits_to_bytes(bits):
    byte_list= []
    for i in range(0,len(bits),8):
        byte_bits = bits[i:i+8]
        if (len(byte_bits)) == 8:
            byte = 0
            for j, bit in enumerate(byte_bits):
                if bit == 1:            # if the bit is one, shift 1 left by the index of the bit in the list and or it with the 
                    byte |= (1 << j)    # byte.  This essentially sets the jth bit of the byte to 1
            byte_list.append(byte)
    return byte_list

def decode_1_wire(messages):
    bits = []
    # get all timing messages
    timings = [message for message in messages if 't' in message.keys()]

    for i,timing in enumerate(timings):
        if timing.get('marker') == 'presence':
            start_index = i
            break
    transitions = timings[i:]
    for i in range(len(transitions)):
        if transitions[i].get('marker') == 'stop':
            return bits_to_bytes(bits)
        current_time = transitions[i]["t"]
        current_volt = transitions[i]["v"]
        next_time = transitions[i+1]["t"]
        next_volt = transitions[i+1]["v"]
        if current_volt == 0 and next_volt == 1:  # if there is a change in voltage
            duration = next_time - current_time   # calculate the duration
                                                  # based on MarcosYonamine963's gist
                                                  # https://gist.github.com/MarcosYonamine963/cc4d9b7d80dc94b34ad8e0d4abeb64e3
            if duration == 60:                    
                bits.append(0)
            elif duration < 15:
                bits.append(1)

if __name__ == "__main__":
    dq_messages = asyncio.run(receive_messages('dq'))
    decoded_1_wire = decode_1_wire(dq_messages)
    print(''.join([chr(b) for b in decoded_1_wire[1:]))  # not sure what the extra byte at the begining is

```
And we get the message

```
read and decrypt the SPI bus data using the XOR key: icy
```

Next, we look at the Serial Peripheral Interface (SPI) data.  There is a clock line, but the MOSI data is well organized so we don't need it.  We can see that SPI data sends data over the MOSI line with the most significant bit first [here](https://www.circuitbasics.com/basics-of-the-spi-communication-protocol/).  After the message is received, it's XOR'd with the key icy to get our message.

The following script will decode our SPI data

```
async def receive_messages(endpoint):
    messages = []
    uri = f"wss://signals.holidayhackchallenge.com/wire/{endpoint}"
    async with websockets.connect(uri) as websocket:
        idle = 0
        while True:
            message = await websocket.recv()
            message = json.loads(message)
            messages.append(message)
            match endpoint:
                case 'mosi':
                    if message.get('marker') == 'idle-low':
                        idle += 1		# idle-low begins and ends the transmission
                        if idle == 2:   # stop collecting on the second idle-low  
                            return messages

def decode_mosi(messages):
    
    current_byte = 0
    bits_count = 0
    decoded_bytes = []
    
    # get a list of messages with just the data-bit marker
    data = [message for message in messages if message.get('marker') == 'data-bit']
    
    # assumes MSB is sent first
    for bit in data:
        current_byte <<= 1          # shift data left
        current_byte |= bit['v']    # place current bit in right-most spot
        bits_count += 1

        if bits_count % 8 == 0:     # every eighth bit, append byte to list
            decoded_bytes.append(current_byte)
            current_byte = 0

    return decoded_bytes

def XOR(data,key):
    plaintext = []
    for i in range(len(data)):
        plaintext.append(data[i]^key[i%len(key)])

    return plaintext
   
if __name__ == "__main__":

    # sometimes decoded mosi data is garbled; probably needs clock data, but this works (ineffiently) by repeating the capture until
    # output is human readable
    while True:
        printable = True
        mosi_messages = asyncio.run(receive_messages('mosi'))
        decoded_mosi = decode_mosi(mosi_messages)
        message = ''.join(chr(X) for X in XOR(decoded_mosi,b'icy'))
        for c in message:
            if c not in string.printable:
                printable = False
                break
        if printable:
            break
    print(message)
    
read and decrypt the I2C bus data using the XOR key: bananza. the temperature sensor address is 0x3C
```

Finally, we look at the [I2C](https://www.circuitbasics.com/basics-of-the-i2c-communication-protocol/) data.  After the start condition, the I2C master addresses a specific slave device and reads or writes data to it in 8-bit chunks until a stop condition is sent.

<img src=../images/OnTheWireI2C.png
	alt="I2C Protocol"
	style="display: block; margin: 0 auto;
	width: 75%; height: auto"/>  


We collect the data in the same way we did for the other two protocols.  We're not sure how many slaves are addressed in this communication, so I collected data until I had 10 stop conditions.

```
case 'sda':
    if message.get('marker' == 'stop'):
        stop += 1
        if stop == 10:            # not sure how many devices are addressed in this transmission, collect ten
            return messages
```

To process the SDA data, we look for the start marker and go to the next message.  This should start the address byte of the slave being addressed.  We collect the address bits, transform them into a byte, then shift the value one to the right in order to get the 7-bit address.  If the address matches our temperature device (0x3c) then we process the data bits until we hit a stop marker.

```
def decode_i2c_data(sda_messages):

    decoded_bytes = []
    i = 0
    while i < len(sda_messages):
        item = sda_messages[i]
        if item.get('marker') == 'start':
            i += 1
            item = sda_messages[i]

            byte_value = 0
            current_byte_bits = []
            if item.get('marker') == 'address-bit':
                while len(current_byte_bits) != 8:        # there are 8 bits in the data address, starting at 0
                    current_byte_bits.append(item['v'])
                    i += 1
                    item = sda_messages[i]
            for bit in current_byte_bits:
                byte_value <<= 1
                byte_value |= bit
            byte_value >>= 1                              # shift byte value right 1 for 7-bit address
            if byte_value == 0x3c:                        # this is the address of the temperature sensor
                while True:                               
                    while item['marker'] != 'data-bit':   # collect only data bits
                        i += 1
                        item = sda_messages[i]
                        if item['marker'] == 'stop':      # return data when marker == stop
                            return decoded_bytes
                    current_byte_bits = []
                    while len(current_byte_bits) != 8:    # collect data frame bits and transform them into a byte
                        current_byte_bits.append(item['v'])
                        i += 1
                        item = sda_messages[i]
                    byte_value = 0
                    for bit in current_byte_bits:
                        byte_value <<= 1
                        byte_value |= bit
                    decoded_bytes.append(byte_value)
        i += 1
```

The full script and output: 

```
import asyncio
import json
import websockets
import string

async def receive_messages(endpoint):
    messages = []
    uri = f"wss://signals.holidayhackchallenge.com/wire/{endpoint}"
    async with websockets.connect(uri) as websocket:
        idle = 0
        stop = 0
        while True:
            message = await websocket.recv()
            message = json.loads(message)
            messages.append(message)
            match endpoint:
                case 'dq':
                    if message.get('marker') == 'stop':
                        return messages
                case 'mosi':
                    if message.get('marker') == 'idle-low':
                        idle += 1       # idle-low serves as a marker to starts and end transmission
                        if idle == 2:   # return messages at second idle-low arker
                            return messages
                case 'sda':
                    if message.get('marker') == 'stop':
                        stop += 1
                        if stop == 10:            # not sure how many devices are addressed in this transmission, collect ten
                            return messages

def bits_to_bytes(bits):
    byte_list= []
    for i in range(0,len(bits),8):
        byte_bits = bits[i:i+8]
        if (len(byte_bits)) == 8:
            byte = 0
            for j, bit in enumerate(byte_bits):
                if bit == 1:            # if the bit is one, shift 1 left by the index of the bit in the list and or it with the 
                    byte |= (1 << j)    # byte.  This essentially sets the jth bit of the byte to 1
            byte_list.append(byte)
    return byte_list

def decode_1_wire(messages):
    bits = []
    # get all timing messages
    timings = [message for message in messages if 't' in message.keys()]

    for i,timing in enumerate(timings):
        if timing.get('marker') == 'presence':
            start_index = i
            break
    transitions = timings[i:]
    for i in range(len(transitions)):
        if transitions[i].get('marker') == 'stop':
            return bits_to_bytes(bits)
        current_time = transitions[i]["t"]
        current_volt = transitions[i]["v"]
        next_time = transitions[i+1]["t"]
        next_volt = transitions[i+1]["v"]
        if current_volt == 0 and next_volt == 1:  # if there is a change in voltage
            duration = next_time - current_time   # calculate the duration
                                                  # based on MarcosYonamine963's gist
                                                  # https://gist.github.com/MarcosYonamine963/cc4d9b7d80dc94b34ad8e0d4abeb64e3
            if duration == 60:                    
                bits.append(0)
            elif duration < 15:
                bits.append(1)

def decode_mosi(messages):

    current_byte = 0
    bits_count = 0
    decoded_bytes = []
    
    # get a list of messages with just the data-bit marker
    data = [message for message in messages if message.get('marker') == 'data-bit']
    
    # assumes MSB is sent first
    for bit in data:
        current_byte <<= 1          # shift data left
        current_byte |= bit['v']    # place current bit in right-most spot
        bits_count += 1

        if bits_count % 8 == 0:     # every eighth bit, append byte to list
            decoded_bytes.append(current_byte)
            current_byte = 0

    return decoded_bytes

def decode_i2c_data(sda_messages):

    decoded_bytes = []
    i = 0
    while i < len(sda_messages):
        item = sda_messages[i]
        if item.get('marker') == 'start':
            i += 1
            item = sda_messages[i]

            byte_value = 0
            current_byte_bits = []
            if item.get('marker') == 'address-bit':
                while len(current_byte_bits) != 8:        # there are 8 bits in the data address, starting at 0
                    current_byte_bits.append(item['v'])
                    i += 1
                    item = sda_messages[i]
            for bit in current_byte_bits:
                byte_value <<= 1
                byte_value |= bit
            byte_value >>= 1                              # shift byte value right 1 for 7-bit address
            if byte_value == 0x3c:                        # this is the address of the temperature sensor
                while True:                               
                    while item['marker'] != 'data-bit':   # collect only data bits
                        i += 1
                        item = sda_messages[i]
                        if item['marker'] == 'stop':      # return data when marker == stop
                            return decoded_bytes
                    current_byte_bits = []
                    while len(current_byte_bits) != 8:    # collect data frame bits and transform them into a byte
                        current_byte_bits.append(item['v'])
                        i += 1
                        item = sda_messages[i]
                    byte_value = 0
                    for bit in current_byte_bits:
                        byte_value <<= 1
                        byte_value |= bit
                    decoded_bytes.append(byte_value)
        i += 1
                    

def XOR(data,key):
    plaintext = []
    for i in range(len(data)):
        plaintext.append(data[i]^key[i%len(key)])

    return plaintext

if __name__ == "__main__":
    dq_messages = asyncio.run(receive_messages('dq'))
    decoded_1_wire = decode_1_wire(dq_messages)
    print(''.join([chr(b) for b in decoded_1_wire[1:]]))  # not sure what the extra byte at the begining is

    # sometimes decoded mosi data is garbled; probably needs clock data, but this works (ineffiently) by repeating the capture until
    # output is human readable
    while True:
        printable = True
        mosi_messages = asyncio.run(receive_messages('mosi'))
        decoded_mosi = decode_mosi(mosi_messages)
        message = ''.join(chr(x) for x in XOR(decoded_mosi,b'icy'))
        for c in message:
            if c not in string.printable:
                printable = False
                break
        if printable:
            break
    print(message)
    
    sda_messages = asyncio.run(receive_messages('sda'))
    message = decode_i2c_data(sda_messages)
    message = ''.join(chr(x) for x in XOR(message,b'bananza'))
    print(message)


read and decrypt the SPI bus data using the XOR key: icy
read and decrypt the I2C bus data using the XOR key: bananza. the temperature sensor address is 0x3C
32.84
```
    
<h4 style="text-align: left;"><a href="FindAndShutdownFrostysSnowglobeMachine.md" style="text-decoration: none; color: red"</a><< Find and Shut Down Frosty's Snowglobe Machine</h4><h4 style="text-align: right;"><a href="FreeSki.md" style="text-decoration: none; color: green"</a>Free Ski >></h4>