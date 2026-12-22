# Lijjat Khaman House – kitchen display

- Counter: `https://lkhops.lijjatkhaman.com/#counter`
- Kitchen TV: `https://lkhops.lijjatkhaman.com/#kitchen`

This page holds no passwords. Each device asks once for the shop password, which is checked by the private relay, and remembers it.
The relay address is built into the page: it's not secret, because nothing can connect without the password.

To rebuild with a different relay address, run `PRIVATE_URL="wss://<deployment>.emqxsl.com:8084/mqtt" OUT=dist-gh node build.js` (source is in kitchen-alert/source/).
