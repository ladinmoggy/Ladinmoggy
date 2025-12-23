from fastapi import FastAPI
from strategy import analyze_digits

app = FastAPI()
ticks = []

@app.get("/signal")
def signal():
    return analyze_digits(ticks)

@app.post("/tick")
def add_tick(digit: int):
    ticks.append(digit)
    return {"status": "ok"}from collections import Counter

WINDOW = 300

def analyze_digits(ticks):
    if len(ticks) < WINDOW:
        return {"signal": "WAIT"}fastapi
uvicorn

    freq = Counter(ticks[-WINDOW:])
    digit, count = freq.most_common(1)[0]
    probability = round((count / WINDOW) * 100, 2)

    if digit in ticks[-3:]:
        return {"signal": "WAIT"}

    if probability >= 16:
        return {
            "signal": "BUY",
            "digit": digit,
            "probability": probability
        }

    return {"signal": "WAIT"}
