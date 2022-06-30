Default URL `http://localhost:8080`. You can change the default port by setting the environment variable `PORT`

Most endpoints represent data from `systeminformation`. More information is available on <https://systeminformation.io>

## `/cpu/temp`

CPU temperature in Celsius

### Example

```
$ curl http://localhost:8080/cpu/temp
47.9
```

## `/cpu/load`

JSON with CPU load from the last second and average CPU load from the start of the program

### Example

```
$ curl http://localhost:8080/cpu/load
{"currentLoad": 2.188782489740082, "avgLoad": 0.09}
```

## `/cpu/currentload`

CPU load from the last second

### Example

```
$ curl http://localhost:8080/cpu/currentload
4.537953795379538
```

## `/cpu/avgload`

Average CPU load from the start of the program

### Example

```
$ curl http://localhost:8080/cpu/avgload
0.11
```

## `/cpu/info`

Detailed info about the CPU

### Limited example

```
$ curl http://localhost:8080/cpu/info
{
    "manufacturer":"AMD",
    "brand":"Ryzen 5 3600 6-Core Processor",
    "vendor":"AMD",
    .......
```

## `/os`

Detailed info about the operating system

### Limited example

```
$ curl http://localhost:8080/cpu/info
{
    "platform":"linux",
    "distro":"Arch",
    "release":"rolling",
    .......
```

## `/service/:name`

Information about a system service provided (place name of the service of your choosing in :name)

### Example

```
$ curl http://localhost:8080/service/systemd
[{
    "name":"systemd",
    "running":true,
    "startmode":"",
    "pids":[326,338,455,579,178375],
    "cpu":0.001761120273765003,
    "mem":0.1
}]
```

## `/storage`

Information about mounted partitions

### Example

```
$ curl http://localhost:8080/storage
[{
    {"fs":"/dev/nvme0n1p5",
    "type":"ext4",
    "size":210241560576,
    "used":15426859008,
    "available":184060506112,
    "use":7.73,
    "mount":"/"}
}]
```

## `/versions`

Version numbers of popular services installed on the system

### Limited example

```
$ curl http://localhost:8080/versions
{
    "kernel":"5.18.7-arch1-1",
    "openssl":"1.1.1p",
    "systemOpenssl":"1.1.1p",
    "systemOpensslLib":"OpenSSL",
    "node":"18.4.0"
    .......
```

## `/memory/used`

Percentage of physical memory used

### Example

```
$ curl http://localhost:8080/memory/used
60.712555840568946
```

## `/memory/free`

Percentage of free physical memory

### Example

```
$ curl http://localhost:8080/memory/free
39.34199039024479
```

## `/info`

Version and copyright info about the server

### Example

```
$ curl http://localhost:8080/info
This service uses MonitorPoint 1.0.0 (available at https://github.com/jakubiakdev/monitorpoint#readme). MonitorPoint is licensed under AGPL 3.0 or later. © Jakubiakdev and contributors 2022.
```
