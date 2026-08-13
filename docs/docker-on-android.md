# Docker on Android

Notes on getting this working, mostly so I can do it again if the phone gets wiped.

## The kernel

Stock Android kernels are built without most of the cgroup and namespace options Docker needs.
Moby ships a script that tells you exactly what's missing:

```bash
curl -fsSL https://raw.githubusercontent.com/moby/moby/master/contrib/check-config.sh -o check-config.sh
chmod +x check-config.sh
./check-config.sh /proc/config.gz
```

On a stock kernel you get a wall of red. Enable what it lists, rebuild, flash, run it again until
it's clean. That's what
[xiaomi_sm6150_kernel](https://github.com/posilash/xiaomi_sm6150_kernel) is.

This is the only genuinely hard part, and you only do it once.

## The boot chain

Android has no init I can hook into, so this is Termux's own stack:

1. **Termux:Boot** runs everything in `~/.termux/boot/` when the phone starts. Mine is
   `host/boot/start-services`: it takes a `termux-wake-lock` so Android doesn't suspend everything
   the moment the screen goes off, then sources the Termux profile, which brings up `runsvdir`.
2. **runit** then supervises whatever is linked under `$PREFIX/var/service/`. Here that's
   `dockerd` and `sshd`. Supervised, so they also come back if they crash rather than just at
   boot.

```bash
sv status $PREFIX/var/service/*    # what's up
sv restart dockerd                 # bounce the daemon
```

Tailscale is the Android app rather than the CLI, set to autostart, so the phone rejoins the
tailnet on its own.

## What the dockerd service does

`host/sv/dockerd/run` runs as root and sets the machine up before starting the daemon:

- Mounts a tmpfs at `/sys/fs/cgroup` and the `devices` controller under it, because Android
  doesn't mount a hierarchy where Docker looks for one. This is usually what breaks after an
  Android update.
- Loop-mounts `/data/docker_storage.img` at `/data/docker` and uses that as Docker's root. A disk
  image rather than a plain directory, so overlayfs gets a filesystem that behaves.
- **Clears stale runc and containerd state.** This one cost me time. `$PREFIX/var/run` is
  persistent f2fs, not tmpfs, so container runtime state survives a reboot. Docker then refuses to
  start anything with "container with given ID already exists", because as far as it knows the
  container is already running. Wiping that state at daemon start is safe, since nothing is
  running yet.

## Networking

`host/netfix.sh` fixes container routing. Android's networking assumes a phone with apps, not a
host with a container bridge, so without it containers can talk to each other and nothing else.

It reads the current gateway, adds a default route on `wlan0`, and adds ip rules so lookups fall
through to the main and default tables. The symptom it addresses is containers starting normally
while every outbound connection hangs.

## Gotchas

- Exclude Termux from battery optimisation. If Android kills Termux, runit goes with it and so
  does everything else.
- `sudo` here is root through the Magisk helper, not a normal sudoers setup.
- The storage image is a fixed size. A runaway log fills that instead of the whole phone, which is
  the idea, but you do have to prune occasionally.

## From scratch

1. Flash the kernel, confirm `check-config.sh` comes back clean.
2. Install Termux plus Termux:Boot, give it root and storage permission, install Docker and
   `termux-services`.
3. Create the loopback image for `/data/docker`.
4. Put `host/boot/start-services` in `~/.termux/boot/`, and the service directories from
   `host/sv/` under `$PREFIX/var/service/`.
5. Install the Tailscale app and set it to autostart.
6. Clone this repo, fill in the `.env` files, start the stacks.
