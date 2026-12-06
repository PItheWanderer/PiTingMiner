# PiTingMiner: Daler (DLR) GPU miner for AMD

A fast GPU miner for **Daler (DLR)**, the coin of the **Ting** blockchain, on **AMD Radeon** graphics cards, for
**Windows** and **Linux (Ubuntu)**.

> **PiTingMiner works only with the Crypto Connection pool** (`crypto-connection.net`, ports 4073 and 4074). It does
> not work with other pools, nor for solo mining.

- AMD RDNA1, RDNA2, RDNA3, RDNA3.5 and RDNA4 GPUs (RX 5000, 6000, 7000 and 9000 series, Ryzen APUs)
- A ready start script: put your Ting account in it and double-click
- Every share is verified on the CPU before it is sent
- Live table with the hashrate now, its average and the 8-hour average, shares, difficulty and the network hashrate
- Starts mining in a few seconds (a self-test of about one second on every GPU)
- Developer fee: 1 %

## Performance

| GPU | Hashrate |
|---|---|
| AMD Radeon RX 9070 XT (stock power limit, −50 mV) | **≈ 9.9 GH/s** |

Only the RX 9070 XT has been measured so far. Other cards should scale roughly with their number of compute units and
their clock.

## Pool: Crypto Connection only

| Address | For |
|---|---|
| `crypto-connection.net:4073` | GPUs (variable difficulty): the default |
| `crypto-connection.net:4074` | farms (higher start difficulty) |

Pool page: [crypto-connection.net/coin/daler](https://crypto-connection.net/coin/daler). Look up your Ting account
there to see your hashrate, your shares and your balance; payouts follow the pool's own rules (see its website). No
registration: the pool only needs your Ting account.

> **Important:** the start script comes with the **developer's account** already filled in, so that it works as an
> example. Put **your own Ting account** in it, or you will be mining for the developer instead of for yourself.

## Requirements

**Windows 10 or 11 (64-bit)**

- A recent AMD Adrenalin driver. The miner uses the HIP runtime that the driver installs (`amdhip64_7.dll`); if Windows
  says this file is missing, update the driver.

**Linux: Ubuntu 22.04 or 24.04 (64-bit)**

- The AMD GPU driver with ROCm 7.2, installed with AMD's `amdgpu-install`:

  ```bash
  sudo amdgpu-install --usecase=rocm
  sudo usermod -aG render,video $USER   # then log out and in again
  ```

  Check with `rocminfo` that your GPU is listed.

**Both**

- An internet connection that reaches `crypto-connection.net` (ports 4073 and 4074).

## Get a Ting account

Daler is paid to a **Ting account**: 64 hex characters (digits and the letters a to f). If you have none yet, create
one with:

- the **Ting ID** wallet app, for phones and the desktop
  ([github.com/ting-organization/ting-id](https://github.com/ting-organization/ting-id)), or
- `ting wallet create` of the official [ting-miner](https://github.com/ting-organization/ting-miner).

Copy the account somewhere, and **back up the wallet** (its secret key or recovery words) in a safe place: whoever has
it owns your coins, and if you lose it the coins are gone.

## How to start mining (step by step)

New to mining? Follow these steps; it takes about ten minutes.

### Windows

1. **Update your AMD driver.** Download the latest Adrenalin driver from
   [amd.com/support](https://www.amd.com/en/support) and install it.
2. **Download the miner.** On this page, open **Releases** (on the right) and download `PiTingMiner-windows.zip`.
3. **Extract it.** Right-click the zip, choose **Extract All...**, and pick a folder, for example `C:\PiTingMiner`.
   Windows Defender and other antivirus programs often flag crypto miners as "potentially unwanted"; if the miner
   disappears or is blocked, add an exclusion for its folder.
4. **Get a Ting account** (see above) if you have none.
5. **Put your account in the start script.** Right-click `start-daler.bat`, choose **Edit** (or open it with
   Notepad), and replace the account after `set ACCOUNT=` with **your** account. You can also change `rig1` to any name
   for this computer. Save and close.
6. **Start mining.** Double-click `start-daler.bat`. If Windows shows "Windows protected your PC", click
   **More info** and then **Run anyway**. The miner tests itself on your GPU for about a second, connects to the pool
   and shows the live table. The numbers to watch are the hashrate (GH/s) and the accepted shares: if `ACCEPTED` keeps
   going up, you are mining.
7. **Check your earnings** on the [pool's page](https://crypto-connection.net/coin/daler): look up your account.
8. **Stop mining** with `q`, or by closing the window.

### Linux (Ubuntu)

1. Install the AMD driver with ROCm 7.2 (see Requirements above) and check that `rocminfo` lists your GPU.
2. Get a Ting account if you have none (see above). Download `PiTingMiner-linux.zip` from **Releases**, then:

   ```bash
   unzip PiTingMiner-linux.zip
   cd PiTingMiner
   nano start-daler.sh   # put YOUR Ting account in ACCOUNT, save with Ctrl+O, quit with Ctrl+X
   ./start-daler.sh
   ```

3. Check your earnings on the pool's page. Stop the miner with `q` or Ctrl+C.

## Command line

```
PiTingMiner --user TING_ACCOUNT --worker NAME
```

| Option | What it does |
|---|---|
| `--user ACCOUNT` (`-u`) | your Ting account (64 hex characters), which the pool pays; `ACCOUNT.WORKER` also works |
| `--worker NAME` (`-w`) | the name of this rig at the pool (default `rig1`; letters, digits, `-` and `_`) |
| `--pool HOST:PORT` (`-o`) | `crypto-connection.net:4073` (the default, for GPUs) or `crypto-connection.net:4074` (farms) |
| `--devices 0,1` (`-d`) | the GPUs to use (default: every AMD graphics card; the integrated graphics of the CPU is left out when there is a graphics card) |
| `--fee-first` | mine the developer fee block first (see below) |
| `--plain` | log lines and a status line every 10 seconds instead of the live table (for logs and remote shells) |
| `--selftest` | test the miner on your GPUs and exit |
| `--bench [SECONDS]` | measure the hashrate of your GPUs (default 20 seconds) and exit |

In the live table, **NOW** is the hashrate of the last 10 seconds, **AVG** the average since the start and **8H** the
average of the last 8 hours. **POOL** is the hashrate that the pool credits you, from your accepted shares (10 minutes
and 8 hours: with few shares it is a rough figure). **NETWORK** is the hashrate of the whole Ting network. The table
needs a window at least 81 characters wide; with `--plain`, or when the output goes to a file, the miner prints log
lines instead.

## Developer fee

The miner gives **1 %** of its time to the developer: in every 100 blocks of the chain, one block, at a random
position, is mined for the developer's account on Crypto Connection, through a second connection to the pool that is
open only during that block (and for a check of about a second when the miner starts). During that block the table
shows `DEV FEE`; the rest of the time every share is yours. With `--fee-first` the miner mines the fee block right
after it starts, and then the next 99 blocks for you.

**If that second connection fails twice in a row while your own connection works, the miner stops** with a message:
check that nothing blocks it (firewall, antivirus, network filter), then start the miner again.

## Troubleshooting

- **"amdhip64_7.dll was not found" (Windows).** Update the AMD driver.
- **"No AMD GPU found".** Windows: update the Adrenalin driver. Linux: check `rocminfo`, and that your user is in the
  `render` and `video` groups (log out and in again after adding it).
- **A GPU is "left out" because its self-test failed.** That GPU is not supported (or its driver is too old): update
  the driver. The other GPUs keep mining.
- **"The account must be a Ting account".** The account is 64 hex characters; copy it again from your wallet.
- **"authorization REFUSED" or no connection.** Check that the pool is `crypto-connection.net:4073` (or `:4074`) and
  that your internet connection works. Other pools are not supported.
- **"The developer fee connection ... failed twice in a row".** See Developer fee.
- **The table looks broken.** Enlarge the window to at least 81 characters, or use `--plain`.
- **The hashrate is lower than expected.** Close other programs that use the GPU, and check the power limit and the
  temperature of the card.

## Disclaimer

PiTingMiner is provided as is, without warranty of any kind. Mining uses a lot of power and heats the GPU: keep an eye
on temperatures, and use it at your own risk.
