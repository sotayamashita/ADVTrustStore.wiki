## Notes
- Current python code is only compatible with Python2. It is explicitly accompanied by python2 when running.

## Usage
1. Clone repository
   ```bash
   $ git clone git@github.com:sotayamashita/ADVTrustStore.git
   $ cd ADVTrustStore
   ```
1. Install mitmproxy. Easiest way:`brew install mitmproxy`
1. Run `mitmproxy`
1. Make sure you have certificates under `~/.mitmproxy/`
1. Configure Network on macOS preference 
    <p><img width="200" alt="Screen Shot 2020-12-11 at 13 32 21" src="https://user-images.githubusercontent.com/1587053/101862831-6769b680-3bb6-11eb-9d84-d16fbc57def4.png"><img width="200" alt="Screen Shot 2020-12-11 at 13 32 27" src="https://user-images.githubusercontent.com/1587053/101862845-6afd3d80-3bb6-11eb-858d-cf64fceaa31f.png"></p>
1. Install a certificate on all available simulators
    ```
    python2 iosCertTrustManager.py ~/.mitmproxy/mitmproxy-ca-cert.cer
    ```
1. Open `http://mitm.it/` on iOS simulator to make sure that traffic is passing through mitmproxy
1. Net surfing 🏄 

### Reset certificates
```bash
$ xcrun simctl erase all
```

## References
- https://github.com/ADVTOOLS/ADVTrustStore/issues/12#issuecomment-564846214
- https://github.com/ipython/ipython/wiki/IPEP-4:-Python-3-Compatibility