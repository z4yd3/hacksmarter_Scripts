# Hack Smarter Scripts

Scripts I wrote while working through [Hack Smarter](https://hacksmarter.org) labs. This repo collects my tooling and tracks what I’m learning in offensive security.

## Repository structure

Organized per machine/lab, matching the Hack Smarter boxes I worked through.

```
.
├── aftermath/
│   └── aftermath.py   # Brute-forces the web login
├── <next-machine>/
│   └── <script>.py
└── README.md
```

## Machines

### Aftermath

| Script | Language | What it does |
|--------|----------|---------------|
| `aftermath.py` | Python | Brute-forces the machine's web login |

## Getting started

```bash
git clone https://github.com/z4yd3/hacksmarter_Scripts.git
cd hacksmarter_Scripts
```

Requirements:

- Linux (such as Kali)
- Bash
- Python 3

Run a script:

```bash
python3 aftermath/aftermath.py
```

## Disclaimer

These scripts are for education and authorized testing only. Use them only on lab machines or systems you have explicit written permission to test. You are responsible for how you use them.

This is a personal project and is not officially affiliated with Hack Smarter.
