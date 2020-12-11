## Notes
- Current python code is only compatible with Python2. It is explicitly accompanied by python2 when running.

## Usage
1. Install mitmproxy. Easiest way:`brew install mitmproxy`
1. Make sure you have certificates under `~/.mitmproxy/`
1. Run `mitmproxy`
1. Configure Network on macOS preference 
    <img width="200" alt="Screen Shot 2020-12-11 at 13 32 21" src="https://user-images.githubusercontent.com/1587053/101862326-6c7a3600-3bb5-11eb-91f9-3e31b366bd54.png">
    <img width="200" alt="Screen Shot 2020-12-11 at 13 32 27" src="https://user-images.githubusercontent.com/1587053/101862328-6e43f980-3bb5-11eb-8adc-704e27aa50ce.png">
1. Install a certificate on all available simulators
    ```
    python2 iosCertTrustManager.py ~/path/to/certificate
    ```
1. Open `http://mitm.it/` on iOS simulator to make sure that traffic is passing through mitmproxy
1. Net surfing

## References
- https://github.com/ADVTOOLS/ADVTrustStore/issues/12#issuecomment-564846214
- https://github.com/ipython/ipython/wiki/IPEP-4:-Python-3-Compatibility