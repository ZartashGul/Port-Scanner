# Port Scanner

A simple multi-threaded Python port scanner that supports TCP and UDP scanning.

## Features

- Scans TCP ports using `socket.connect_ex()`
- Attempts UDP scans using datagrams
- Uses one thread per port
- Accepts a target hostname or IP address and a port range from the command line

## Requirements

- Python 3
- A system with network access and permission to scan the target

No third-party packages are required.

## Usage

From the repository directory, run:

```bash
python port-scanner.py
```

Enter the requested values when prompted:

```text
Enter target IP or hostname: localhost
Enter port range (e.g. , 20 -100): 20-100
Enter protocol (tcp/udp): tcp
```

## Example

```text
Enter target IP or hostname:127.0.0.1
Enter port range (e.g. , 20 -100): 20-25
Enter protocol (tcp/udp): tcp
[TCP] Port22 is OPEN
Scan completed.
```

## UDP Limitations

UDP port scanning is not as definitive as TCP scanning. An open UDP port is not required to send a response, and closed ports may also be handled by a firewall without returning an ICMP response. Results may therefore indicate that a port is open or filtered rather than confirming it with certainty.

The UDP implementation also depends on the host operating system and network configuration.

## Responsible Use

Use this tool only on systems you own or have explicit permission to test. Network scanning may be prohibited or restricted by organizational policies, service providers, or law.

## Contributing

Contributions are welcome. Common ways to help include:

- Improving input validation and error handling
- Fixing UDP response handling
- Limiting or managing the number of concurrent threads
- Adding command-line arguments
- Adding tests and usage examples
- Improving documentation

To contribute:

1. Fork the repository.
2. Create a focused branch for your change.
3. Make and test the change locally.
4. Open a pull request describing the motivation and test method.

## License

No license is currently included in this repository. Ask the repository owner before using or redistributing the code.
