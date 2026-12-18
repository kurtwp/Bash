# Bash Scripts

Small shell scripts I use day to day, mostly for digging through VoIP packet captures (`.pcap` files). They're short, so they're a good place to start if you're new to scripting in a home lab.

## What's here

| Script | What it does |
|---|---|
| `searchDID.sh` | Asks for a phone number, then searches every `.pcap` file in the folder for SIP messages that mention it. Results go to `outPutFile.txt`. |
| `AudioCodessessionID.sh` | Asks for an AudioCodes session ID and pulls the matching SIP traffic out of your `.pcap` files into one new capture file. |
| `reName.sh` | Adds a `.pcap` extension to capture files whose names start with `EGT-`. |

## Before you start

- These run on Linux or macOS (or Windows with WSL).
- The two search scripts need **tshark**, the command-line version of Wireshark. On Ubuntu or Debian: `sudo apt install tshark`.

## How to run one

1. Copy the script into the folder that holds your `.pcap` files.
2. Make it runnable: `chmod +x searchDID.sh`
3. Run it: `./searchDID.sh`
4. Type the phone number when it asks.

Read a script before you run it. Some file names and paths are set near the top and may need changing for your setup.
