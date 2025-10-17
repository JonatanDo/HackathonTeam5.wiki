```
team-05@prod-vm-team-05:~/rag$ curl -u team05:rome-browser-cat-mountain-home -s -H 'Accept-Encoding: identity' \
> "http://localhost/n2yo/track?norad_id=25544&obs_lat=59.33&obs_lng=18.06&obs_alt=0&seconds=60" | jq .
{
  "ok": true,
  "id": "b8402504-4298-47bc-bcc3-b38086a96f89",
  "positions": 60
}
team-05@prod-vm-team-05:~/rag$ curl -u team05:rome-browser-cat-mountain-home -s \
> -H 'Content-Type: application/json' \
> -d '{"query":"hello world"}' \
> http://localhost/chat | sed 's/.*/&\n/'
{"answer":"I cannot verify.","used":[]}
team-05@prod-vm-team-05:~/rag$ curl -u team05:rome-browser-cat-mountain-home -s -H 'Content-Type: application/json' -d '{"query":"hello world"}' http://localhost/chat
{"answer":"I cannot verify.","used":[]}team-05@prod-vm-team-05:~/rag$ curl -u team05:rome-browser-cat-mountain-home -s \
> -H 'Content-Type: application/json' \
> -d '{"query":"Track the ISS from Stockholm for 120 seconds"}' \
> http://localhost/n2yo/nlq | jq .
{
  "ok": true,
  "id": "082d5a00-bda5-411e-9b36-03e87112c825",
  "positions": 120,
  "parsed": {
    "norad_id": 25544,
    "obs_lat": 59.33,
    "obs_lng": 18.06,
    "obs_alt": 0,
    "seconds": 120
  }
}
team-05@prod-vm-team-05:~/rag$ curl -I http://localhost/
HTTP/1.1 401 Unauthorized
Server: Caddy
Www-Authenticate: Basic realm="restricted"
Date: Fri, 17 Oct 2025 22:29:05 GMT

team-05@prod-vm-team-05:~/rag$ curl -u team05:rome-browser-cat-mountain-home -s http://localhost/ | head -n 5
<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <title>RAG Hackathon</title>
team-05@prod-vm-team-05:~/rag$ cat > /tmp/planets.csv <<'CSV'
> planet,has_rings,moons
> Mercury,no,0
> Venus,no,0
> Earth,no,1
> Mars,no,2
> Jupiter,yes,95
> Saturn,yes,146
> Uranus,yes,27
> Neptune,yes,14
> CSV
team-05@prod-vm-team-05:~/rag$ curl -u team05:rome-browser-cat-mountain-home -s \
> -F "file=@/tmp/planets.csv;type=text/csv" \
> http://localhost/upload | jq .
{
  "ok": true,
  "chunks": 1
}
team-05@prod-vm-team-05:~/rag$ curl -s http://localhost:6333/collections | jq .
{
  "result": {
    "collections": [
      {
        "name": "sat_tracks"
      },
      {
        "name": "docs"
      }
    ]
  },
  "status": "ok",
  "time": 0.000005698
}
team-05@prod-vm-team-05:~/rag$ curl -s -X POST http://localhost:6333/collections/docs/points/count \
> -H 'Content-Type: application/json' -d '{"exact":true}' | jq .
{
  "result": {
    "count": 1
  },
  "status": "ok",
  "time": 0.000277181
}

curl -u team05:rome-browser-cat-mountain-home  -s \
-H 'Content-Type: application/json' \
-d '{"query":"Which planets have rings, and how many moons does Saturn have?"}' \
http://localhost/chat | jq .

team-05@prod-vm-team-05:~/rag$ curl -u team05:rome-browser-cat-mountain-home  -s \
> -H 'Content-Type: application/json' \
> -d '{"query":"Which planets have rings, and how many moons does Saturn have?"}' \
> http://localhost/chat | jq .
{
  "answer": "The planets that have rings are Jupiter, Saturn, Uranus, and Neptune. Saturn has 146 moons.",
  "used": [
    {
      "id": "2e596efc-9001-4363-b4f1-dad1311f9ce9",
      "file": "planets.csv"
    }
  ]
}

curl -u team05:rome-browser-cat-mountain-home -s \
-H 'Content-Type: application/json' \
-d '{"query":"Track the ISS from Stockholm for 120 seconds"}' \
http://localhost/n2yo/nlq | jq .

team-05@prod-vm-team-05:~/rag$ curl -u team05:rome-browser-cat-mountain-home -s \
> -H 'Content-Type: application/json' \
> -d '{"query":"Track the ISS from Stockholm for 120 seconds"}' \
> http://localhost/n2yo/nlq | jq .
{
  "ok": true,
  "id": "1ddf701d-7372-43fe-9a5c-b0f51a6ab0e3",
  "positions": 120,
  "parsed": {
    "norad_id": 25544,
    "obs_lat": 59.33,
    "obs_lng": 18.06,
    "obs_alt": 0,
    "seconds": 120
  }
}

```

