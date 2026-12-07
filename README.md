# SSH Authentication Testing Tool

A multi-threaded tool that tests SSH authentication against lab servers and writes structured, timestamped logs. Written as coursework at SAIT.

**The output is the point.** A run produces a controlled stream of authentication events — each one timestamped and tagged with a severity level — which gives you real material to practise log analysis and detection work against, instead of a synthetic dataset.

Demo: https://youtu.be/nU4dzqGalFQ

## What it does

- Opens SSH connections concurrently through a `ThreadPoolExecutor` (10 workers), so a run across a credential list finishes in reasonable time.
- Handles failed authentication, timeouts and refused connections without stopping the run.
- Logs every attempt through Python's `logging` module in `timestamp - level - message` format.
- Writes to its own timestamped file, `ssh_brute_force_<YYYYmmdd-HHMMSS>.log`, so runs don't overwrite each other.
- Stops submitting new attempts as soon as a valid credential pair is found.

## Running it

Requires Python 3 and Paramiko.

```bash
pip install paramiko
python brute.py <target_ip> <port> <username_file> <password_file>
```

The username and password files are plain text, one entry per line.

```bash
python brute.py 192.168.56.101 22 users.txt passwords.txt
```

A sample output file from a lab run is included: `ssh_brute_force_20241216-012123.log`.

## Scope and intent

Built for an isolated lab environment as part of a security course. Run it only against systems you own or have written permission to test.

## Built with

Python · Paramiko · ThreadPoolExecutor · Kali Linux
