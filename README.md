# xiaomi

An old Xiaomi phone running Docker, doing real work on my tailnet.

I had the phone sitting in a drawer. It has a battery, which means it rides out power cuts without
a UPS, it idles at a couple of watts, and it turns out to be faster than the small VPS I use for
DNS. The only thing in the way was the kernel: stock Android is built without most of what Docker
needs, so I rebuilt it. That's [xiaomi_sm6150_kernel](https://github.com/posilash/xiaomi_sm6150_kernel).

Everything runs under [Termux](https://termux.dev) with root, on top of that kernel.

## What runs

- **vaultwarden**, my password vault, on host networking
- **glances**, host metrics
- **llama-cpp**, LLM inference on the phone's GPU. **Work in progress**, see below

A Caddy container and a Portainer edge agent also run here, but I manage those from the main
machine, so they have no compose file in this repo.

## llama-cpp is not finished

I got llama.cpp built against the Adreno GPU through OpenCL and it does run, but the stack is not
up right now. The image isn't loaded on the phone, and there's no build recipe in here yet because
I built it elsewhere and imported the result as a tarball. Treat
[docs/llama-cpp.md](docs/llama-cpp.md) as notes on something half done, not instructions that
work end to end.

## It comes back on its own

The phone reboots like any other machine and everything returns without me touching it:

- Termux:Boot runs `host/boot/start-services`, which takes a wake lock and starts runit
- runit supervises `dockerd` and `sshd`, so they start at boot and get restarted if they die
- the Tailscale app is set to autostart, so the phone rejoins the tailnet by itself

`host/netfix.sh` handles container routing, which Android doesn't get right on its own.

[docs/docker-on-android.md](docs/docker-on-android.md) covers how that chain is put together and
the Android-specific problems it works around.

## Layout

```
vaultwarden/   the vault
llama-cpp/     GPU inference, WIP
glances/       metrics
host/          the runit services, the boot script, and the network fix
docs/
```

`host/` holds copies. The live files are the runit services under the Termux prefix and the boot
script in `~/.termux/boot`; a git hook refreshes the copies on commit so they can't drift.

## Secrets

Real values go in a `.env` that git never sees, with a `.env.example` next to it. The only one
here is the Vaultwarden hostname.

The vault itself (`vaultwarden/vw-data/`), the model files and the image tarball are all
gitignored.
