# llama.cpp on the Adreno (work in progress)

**This isn't finished.** The compose file is here and it has run, but right now:

- the `llama.cpp:server-adreno` image isn't loaded on the phone
- there's no build recipe in this repo, because I built it elsewhere and imported the result
- the models aren't committed either, they're several GB

So `docker compose up` will not work as things stand. These are notes on where I got to.

## The idea

The Adreno in this SoC does OpenCL, and llama.cpp has an OpenCL backend, so the phone can run a
small model on its GPU instead of on its CPU cores.

## Getting the GPU into the container

Three things have to cross the boundary, all in `compose.yaml`:

- `/dev/kgsl-3d0`, the Adreno driver node
- `/dev/dri`, for DRM
- `/vendor/lib64` read-only, because the OpenCL implementation is a vendor blob in the Android
  system image and there's no package for it

It runs on host networking so other machines on the tailnet can reach the API.

## Current settings

From `compose.yaml`, as it stands:

- full GPU offload
- 1024 token context
- quantised KV cache, keys and values both at `q4_0`
- flash attention on
- `--no-mmap`
- one parallel sequence, web UI disabled

These are where I ended up while experimenting, not a tuned configuration.

## To pick this back up

```bash
sudo docker load -i ~/llama-adreno.tar.gz
# put a .gguf in llama-cpp/models/
cd llama-cpp && sudo docker compose up -d
```

The real todo is writing the build down: a Dockerfile that compiles llama.cpp with the OpenCL
backend against the vendor libs, so the image is reproducible instead of being a tarball I have to
keep safe.

One thing to watch if it stops working: the vendor OpenCL blobs are tied to the Android version,
so an update can move them and the container loses the GPU.
