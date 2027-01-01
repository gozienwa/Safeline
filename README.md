# Safeline# SafeLine WAF Lab

I deployed SafeLine WAF on Ubuntu to protect a login page served by Apache at `example.local`.

## Architecture

Browser → SafeLine (ports 80/443) → Apache (port 8081) → index.html

SafeLine and Apache run on the same server.

## Setup

1. Installed SafeLine, which also installed Docker.
2. Moved Apache from ports 80/443 to port 8081.
3. Added `example.local` in SafeLine with its SSL certificate.
4. Set the upstream to `http://192.168.132.143:8081`.
5. Restricted Apache so only the server and SafeLine can access it.

## Problems I solved

| Problem | Fix |
|---|---|
| Permission denied creating `/data` | Ran the installer as root |
| Port 80 already in use | Moved Apache to port 8081 |
| 502 Bad Gateway | Made Apache listen on the address SafeLine was using |
| `127.0.0.1` not allowed as upstream | Used the server's IP address |

## Results

I entered `' OR '1'='1' --` as the username, and SafeLine blocked the request.

### Login page
![Login page](Login%20Page.png)

### Blocked request
![Access forbidden](Access%20Forbiden.png)

### Attack log
![Attack log](Attack_Logs.png)
