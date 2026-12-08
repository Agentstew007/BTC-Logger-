python
import json, time, csv, os, urllib.request

now = int(time.time())
start = now - now % 300
slug = f"btc-updown-5m-{start}"
url = f"https://gamma-api.polymarket.com/events?slug={slug}"
req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
try:
    data = json.load(urllib.request.urlopen(req, timeout=20))
    prices = data[0]["markets"][0]["outcomePrices"]
    if isinstance(prices, str):
        prices = json.loads(prices)
    row = [now, slug, prices[0], prices[1]]
except Exception as e:
    row = [now, slug, "error", str(e)[:80]]

new = not os.path.exists("log.csv")
with open("log.csv", "a", newline="") as f:
    w = csv.writer(f)
    if new:
        w.writerow(["time", "slug", "up", "down"])
    w.writerow(row)
