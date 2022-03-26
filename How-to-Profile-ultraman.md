If you are using macOS, run the following in a terminal in recovery mode to release `SIP`

```bash
csrutil enable --without dtrace
```

e.g)

```bash
cargo install flamegraph
sudo -E CARGO_PROFILE_RELEASE_DEBUG=true cargo flamegraph -o flamegraph-`date +%Y%m%d_%H%M%S`.svg --bin=ultraman -- start -f ./tmp/Procfile
```

![image](https://user-images.githubusercontent.com/11146767/160226151-6e9a459d-696f-427a-8164-350060f47d02.png)
