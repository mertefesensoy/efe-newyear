# efe-newyear

![A recording of newyear.efe. First the program, then a countdown from 10 in big blue digits, with the model's guess under it going from 2026 to 2027. At the end, fireworks over a big 2027.](newyear.gif)

A tiny model learns what comes after 2026 while your terminal counts down, and then there are fireworks. It's written in
[Efe](https://github.com/mertefesensoy/efe), a programming language for building AI models.

The countdown has no sound.

## Run it

Your terminal needs at least 48 columns and 28 rows.

The countdown and fireworks take about 15 to 25 seconds, depending on your computer. If you stop it early with Ctrl+C, the
cursor can stay hidden. Opening a new terminal brings it back.

These commands get this repo and [Efe 0.1.0](https://github.com/mertefesensoy/efe/releases/tag/v0.1.0), and start the
countdown. Nothing has to be installed except Git. Without Git, choose **Code** and then **Download ZIP** on this page,
unpack it, open a terminal in the folder with `newyear.efe`, and leave out the first two lines.

**Windows**, in PowerShell:

```powershell
git clone https://github.com/mertefesensoy/efe-newyear
cd efe-newyear
curl.exe -LO https://github.com/mertefesensoy/efe/releases/download/v0.1.0/efe-0.1.0-windows-x86_64.zip
Expand-Archive efe-0.1.0-windows-x86_64.zip .
.\efe-0.1.0\efe.exe run newyear.efe
```

**macOS** with an Apple chip:

```sh
git clone https://github.com/mertefesensoy/efe-newyear
cd efe-newyear
curl -LO https://github.com/mertefesensoy/efe/releases/download/v0.1.0/efe-0.1.0-macos-apple.zip
unzip efe-0.1.0-macos-apple.zip
./efe-0.1.0/efe run newyear.efe
```

**macOS** with an Intel chip:

```sh
git clone https://github.com/mertefesensoy/efe-newyear
cd efe-newyear
curl -LO https://github.com/mertefesensoy/efe/releases/download/v0.1.0/efe-0.1.0-macos-intel.zip
unzip efe-0.1.0-macos-intel.zip
./efe-0.1.0/efe run newyear.efe
```

**Linux** on x86-64:

```sh
git clone https://github.com/mertefesensoy/efe-newyear
cd efe-newyear
curl -LO https://github.com/mertefesensoy/efe/releases/download/v0.1.0/efe-0.1.0-linux-x86_64.zip
unzip efe-0.1.0-linux-x86_64.zip
./efe-0.1.0/efe run newyear.efe
```

Efe isn't signed, so Windows or macOS can warn you or block it. `efe-0.1.0/START.txt` says what to do then.

## The tune

`jingle.efe` makes the tune separately. It writes Jingle Bells to `jingle.wav`, which any music player can play.

On Windows:

```powershell
.\efe-0.1.0\efe.exe run jingle.efe
```

On macOS and Linux:

```sh
./efe-0.1.0/efe run jingle.efe
```

## The files

- `newyear.efe` trains the model, which is only two numbers, and counts down to 2027.
- `show.efe` draws the countdown and the fireworks. `PAUSE` near the top sets the speed of the fireworks: a bigger number
  makes them slower.
- `jingle.efe` writes the tune to `jingle.wav`.

## What was tested

Efe 0.1.0 on Linux, and on one computer with Windows 11. The commands for macOS haven't been tried.

## Licence

[Apache License 2.0](LICENSE), the same as Efe.
