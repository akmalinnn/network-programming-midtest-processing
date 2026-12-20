# Network Programming: HTTP Server Processing Comparison

> **Project created:** 2024-05-28 (original repository creation date)

This project is a small network-programming experiment comparing Python HTTP servers implemented with **process-based** and **thread-based** request handling, with both plain HTTP and HTTPS variants.

## Purpose

The goal is to make the concurrency model observable. The same broad server task is implemented with different execution strategies, then exercised by load generators so throughput, latency, concurrency behavior, and failure modes can be compared.

## Implementations

| File | Concurrency model | Transport |
|---|---|---|
| `server_process_http.py` | process-based | HTTP |
| `server_process_http_secure.py` | process-based | HTTPS |
| `server_thread_http.py` | thread-based | HTTP |
| `server_thread_http_secure.py` | thread-based | HTTPS |

## Experiment flow

```text
Choose server implementation
  -> start HTTP or HTTPS listener
  -> generate concurrent requests with ApacheBench or Siege
  -> server accepts connections
  -> process/thread handles request
  -> response returns to client
  -> record throughput, latency, errors, and connection behavior
  -> compare results under the same workload
```

## What to compare

For a fair experiment, keep the following constant:

- request URL and response body
- request count
- concurrency level
- machine and network conditions
- Python version
- TLS certificate configuration for secure tests

Useful observations include requests per second, average response time, percentile latency, failed requests, and CPU/memory behavior.

## Requirements

- Python 3
- ApacheBench (`ab`) for request benchmarking
- Siege for repeated/concurrent workload generation
- OpenSSL or development certificates for HTTPS experiments

Install the benchmark tools on Debian/Ubuntu:

```bash
sudo apt-get update
sudo apt-get install apache2-utils siege
```

## Running the experiment

Start one server in a terminal. Use the command expected by that script, then benchmark it from another terminal.

ApacheBench:

```bash
ab -n 1000 -c 10 https://127.0.0.1:8443/
```

For a self-signed certificate, disable certificate verification only in a controlled local experiment according to the tool’s supported options.

Siege:

```bash
siege -c 10 -r 100 --no-check-certificate https://127.0.0.1:8443/
```

For plain HTTP, replace the URL with the HTTP listener address and port.

## Interpreting results

Process and thread servers may behave differently as concurrency increases. Do not claim one model is universally faster from a single run: repeat each case, record the environment, discard warm-up anomalies, and report the workload and measurements alongside the conclusion.

A useful result table is:

| Implementation | Transport | Requests | Concurrency | Requests/sec | Avg latency | Failed |
|---|---|---:|---:|---:|---:|---:|
| process | HTTP |  |  |  |  |  |
| process | HTTPS |  |  |  |  |  |
| thread | HTTP |  |  |  |  |  |
| thread | HTTPS |  |  |  |  |  |

## Security notes

HTTPS in this project is for transport experimentation. Use trusted certificates, modern TLS settings, and proper hostname verification in real deployments. Never use `--no-check-certificate` outside a controlled local test.

## Limitations

This is an educational benchmark, not a production server or a complete performance study. Results are sensitive to hardware, operating system scheduling, TLS overhead, request workload, and network conditions.

## Reference

The original exercise references the Progjar material:

https://github.com/rm77/progjar/tree/master/progjar5
